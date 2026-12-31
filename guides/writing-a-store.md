---
title: Writing a store
---

# Writing a store

`MemoryStore` keeps its keys in one process. When several processes serve the
same clients, they need to share the keys, so you write a class that implements
`Store` on a database they can all reach. This page has a complete one for
Postgres and one for Redis. Copy the one you need, together with
`responseCodec`, which turns an entry into text and back.

If you write one for another database, these rules keep the handler from running
twice for one key:

- `claim` checks for an entry and writes the new one in a single atomic step.
  When two requests claim a key at once, exactly one gets `"claimed"`. The
  other gets the entry that is held.
- `claim` treats an expired entry as absent and takes the key. If it returns
  the expired entry instead, the ledger asks once more and then refuses the
  request as `in-flight`, so the client gets a 409 until something deletes the
  entry.
- Each claim carries a random `owner`, and `complete` and `release` get the
  same value. `complete` writes only while the key holds a claim with that
  `owner` that has not expired. `release` deletes only a claim with that
  `owner`. Both return whether they changed anything.

## Turning entries into text

Both stores save an entry as JSON. The body of a `StoredResponse` is a
`Uint8Array`, which `JSON.stringify` would turn into an object of numbered
bytes, so this codec saves it as base64:

```ts
// response-codec.ts
import type { Codec } from "mycocepurus-smithii";
import type { StoredResponse } from "mycocepurus-smithii/http";

export const responseCodec: Codec<StoredResponse> = {
	encode(entry) {
		if (entry.state === "in-flight") return JSON.stringify(entry);
		const body = Buffer.from(entry.value.body).toString("base64");
		return JSON.stringify({ ...entry, value: { ...entry.value, body } });
	},
	decode(wire) {
		const entry = JSON.parse(wire);
		if (entry.state === "complete") {
			entry.value.body = new Uint8Array(Buffer.from(entry.value.body, "base64"));
		}
		return entry;
	},
};
```

If your ledger stores plain JSON values, `encode` is `JSON.stringify(entry)`
and `decode` is `JSON.parse(wire)`.

## Postgres

Create the table once:

```text
CREATE TABLE idempotency_keys (
	key text PRIMARY KEY,
	owner text, -- null once the entry is complete
	entry text NOT NULL,
	expires_at timestamptz NOT NULL
);
CREATE INDEX ON idempotency_keys (expires_at);
```

The store uses [`pg`](https://node-postgres.com/):

```ts
// postgres-store.ts
import type { Claim, Codec, Completion, Entry, Store } from "mycocepurus-smithii";
import type { Pool } from "pg";

export class PostgresStore<T> implements Store<T> {
	readonly #pool: Pool;
	readonly #codec: Codec<T>;

	constructor(pool: Pool, codec: Codec<T>) {
		this.#pool = pool;
		this.#codec = codec;
	}

	async claim(key: string, entry: Claim): Promise<"claimed" | Entry<T>> {
		const wire = await this.#codec.encode(entry);
		for (let attempt = 0; attempt < 3; attempt += 1) {
			const taken = await this.#pool.query(
				`INSERT INTO idempotency_keys AS held (key, owner, entry, expires_at)
				VALUES ($1, $2, $3, now() + $4 * interval '1 millisecond')
				ON CONFLICT (key) DO UPDATE
				SET owner = excluded.owner, entry = excluded.entry, expires_at = excluded.expires_at
				WHERE held.expires_at <= now()`,
				[key, entry.owner, wire, entry.leaseFor],
			);
			if (taken.rowCount === 1) return "claimed";

			const held = await this.#pool.query<{ entry: string }>(
				"SELECT entry FROM idempotency_keys WHERE key = $1 AND expires_at > now()",
				[key],
			);
			const row = held.rows[0];
			if (row !== undefined) return this.#codec.decode(row.entry);
			// The entry was released or expired between the two queries: try again.
		}
		throw new Error("idempotency key changed hands on every attempt to claim it");
	}

	async complete(key: string, entry: Completion<T>, owner: string): Promise<boolean> {
		const done = await this.#pool.query(
			`UPDATE idempotency_keys
			SET owner = NULL, entry = $3, expires_at = now() + $4 * interval '1 millisecond'
			WHERE key = $1 AND owner = $2 AND expires_at > now()`,
			[key, owner, await this.#codec.encode(entry), entry.retainFor],
		);
		return done.rowCount === 1;
	}

	async release(key: string, owner: string): Promise<boolean> {
		const gone = await this.#pool.query(
			"DELETE FROM idempotency_keys WHERE key = $1 AND owner = $2",
			[key, owner],
		);
		return gone.rowCount === 1;
	}

	async forget(key: string): Promise<void> {
		await this.#pool.query("DELETE FROM idempotency_keys WHERE key = $1", [key]);
	}
}
```

In `claim`, the row count of the `INSERT` tells you who has the key:

- 1 means this request has it. The key was new, or its row had expired and was
  overwritten.
- 0 means another entry is live. The `SELECT` reads it. If that finds nothing,
  the entry was released or expired after the `INSERT`, so the loop claims
  again. After three tries `claim` throws, `Ledger.run` rethrows the error, and
  the handler has not run.

`ON CONFLICT DO NOTHING` is not enough here. An expired row still conflicts, so
the key could not be claimed again until the row was deleted.

Expiry uses the database's clock, so a process whose own clock is wrong cannot
take over a live claim. Run the queries on the primary, because a replica can be
behind. Do not run them in a transaction that stays open while the handler
works: other requests with the same key would wait for it to end instead of
getting a 409.

Expired rows stay in the table until their key is used again. Delete them on a
schedule to get the space back:

```text
DELETE FROM idempotency_keys WHERE expires_at <= now();
```

## Redis

This needs Redis 7.0 or later and uses [`redis`](https://github.com/redis/node-redis):

```ts
// redis-store.ts
import type { Claim, Codec, Completion, Entry, Store } from "mycocepurus-smithii";
import type { RedisClientType, RedisClusterType } from "redis";

// Both scripts act only on a claim that `owner` still holds.
const COMPLETE = `
local wire = redis.call("GET", KEYS[1])
if not wire then return 0 end
local held = cjson.decode(wire)
if held.state ~= "in-flight" or held.owner ~= ARGV[1] then return 0 end
redis.call("SET", KEYS[1], ARGV[2], "PX", ARGV[3])
return 1`;

const RELEASE = `
local wire = redis.call("GET", KEYS[1])
if not wire then return 0 end
local held = cjson.decode(wire)
if held.state ~= "in-flight" or held.owner ~= ARGV[1] then return 0 end
return redis.call("DEL", KEYS[1])`;

export class RedisStore<T> implements Store<T> {
	readonly #client: RedisClientType | RedisClusterType;
	readonly #codec: Codec<T>;

	constructor(client: RedisClientType | RedisClusterType, codec: Codec<T>) {
		this.#client = client;
		this.#codec = codec;
	}

	async claim(key: string, entry: Claim): Promise<"claimed" | Entry<T>> {
		const held = await this.#client.set(key, await this.#codec.encode(entry), {
			condition: "NX",
			GET: true,
			expiration: { type: "PX", value: Math.ceil(entry.leaseFor) },
		});
		return held === null ? "claimed" : this.#codec.decode(held);
	}

	async complete(key: string, entry: Completion<T>, owner: string): Promise<boolean> {
		const wire = await this.#codec.encode(entry);
		const done = await this.#client.eval(COMPLETE, {
			keys: [key],
			arguments: [owner, wire, String(Math.ceil(entry.retainFor))],
		});
		return done === 1;
	}

	async release(key: string, owner: string): Promise<boolean> {
		const gone = await this.#client.eval(RELEASE, { keys: [key], arguments: [owner] });
		return gone === 1;
	}

	async forget(key: string): Promise<void> {
		await this.#client.del(key);
	}
}
```

`claim` sends `SET key value NX GET PX leaseFor`. If the key is free, Redis
writes the claim and replies with null. If it is held, Redis writes nothing and
replies with the entry. Redis removes an expired key itself, so the next claim
finds it free.

Before 7.0, Redis rejects `NX` together with `GET`. Send `SET key value NX PX
leaseFor` instead, and `GET key` when it replies with null. The entry can expire
between the two commands. If `GET` finds nothing, start again with the `SET`,
and throw after a few tries as the Postgres store does.

The scripts read `state` and `owner` from the saved entry, so the codec has to
write JSON with those two fields at the top level, as the one above does.

Set `maxmemory-policy` to `noeviction`. Under a policy such as `allkeys-lru`, a
full Redis deletes keys that have not expired, and a retry of a deleted key runs
the handler again.

### Redis Cluster and failover

`RedisStore` works with `createCluster` too, because each command uses one key.

Redis confirms a write before it reaches the replica. If the primary dies in
that moment, the replica that takes over does not have the claim, and a retry
runs the handler again while the first may still be working. A claim that had
reached the replica was still held after the failover.

`min-replicas-to-write 1` makes this less likely: a primary with no working
replica refuses the claim, so `Ledger.run` throws and the handler does not run.
It does not remove the risk, because a replica counts as working while it is up
to `min-replicas-max-lag` seconds behind. If running twice would do real damage,
also make the handler safe to repeat, for example with a unique constraint in
your database.

## Using it

Pass the store to the ledger in place of `MemoryStore`:

```ts
// ledger.ts
import { Ledger, storeAnything } from "mycocepurus-smithii";
import { Pool } from "pg";
import { PostgresStore } from "./postgres-store.js";
import { responseCodec } from "./response-codec.js";

const pool = new Pool({ connectionString: process.env.DATABASE_URL });
pool.on("error", (error) => console.error(error)); // without this, a lost idle connection ends the process

export const ledger = new Ledger({
	store: new PostgresStore(pool, responseCodec),
	retainFor: 24 * 60 * 60 * 1000,
	leaseFor: 30_000,
	maxKeyLength: 255,
	shouldStore: storeAnything,
});
```

For Redis, connect the client first:

```ts
// redis-ledger.ts
import { Ledger, storeAnything } from "mycocepurus-smithii";
import { createClient } from "redis";
import { RedisStore } from "./redis-store.js";
import { responseCodec } from "./response-codec.js";

const client = createClient({ url: process.env.REDIS_URL });
client.on("error", (error) => console.error(error));
await client.connect();

export const ledger = new Ledger({
	store: new RedisStore(client, responseCodec),
	retainFor: 24 * 60 * 60 * 1000,
	leaseFor: 30_000,
	maxKeyLength: 255,
	shouldStore: storeAnything,
});
```

Both stores were run against a single server: Postgres 18.7 with `pg` 8.23, and
Redis 8.12 with `redis` 6.4. The Redis store was also run on a cluster of three
primaries and three replicas. Failover in Postgres is untested.
