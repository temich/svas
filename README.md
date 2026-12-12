# Svelte Async Stores

Svelte stores for asynchronous data with fetching, caching, revalidation, and persistence.

---

> Everything below this line is written by AI.

- `Maybe<T>` convention (`null | T | Error`) for all async states
- Built-in revalidation with stale-while-revalidate
- Optional `localStorage` / `sessionStorage` persistence
- Composable utilities for guards, awaits, and combinators

## TL;DR

```bash
npm i svas
```

```svelte
<script lang="ts">
  import { value, ok } from 'svas'

  const user = value<User>({
    get: () => fetch('/api/me').then((r) => r.json()),
    persist: 'user'
  })
</script>

{#if $user instanceof Error}
  <p>Failed to load</p>
{:else if $user === null}
  <p>Loading…</p>
{:else}
  <p>Hello, {$user.name}</p>
{/if}
```

## Conventions

All async stores expose their state as `Maybe<T, E> = null | T | E` where `E extends Error`:

- `null` — no data yet (loading, cleared, or not fetched)
- `T` — resolved value
- `E` — fetch error

Stores share a common lifecycle:

- Fetch is triggered lazily on first `subscribe`
- A server renders what a store holds and fetches nothing: it cannot wait for the request, and a store is shared by every request the server renders. Data a server-rendered page needs comes from its `load`
- Revalidation happens automatically after `revalidate` ms (default `300_000`)
- `stale: true` keeps the previous value visible while revalidating
- `bind: Readable<unknown | null>` nullifies the store when the bound store becomes `null` (useful for tying data to a session/user)
- `persist: string` mirrors the store into `localStorage` under the given key

## Choosing a store

A list of entities is a `collection` or a `reflection`.

A `reflection` holds a whole collection a server streams with tokens, reads only what changed in
it, and answers queries through its own indexes. It fits a collection a user owns and can hold
whole.

A `collection` holds what `get` answered, in the order it answered. It fits where a reflection does
not:

1. **The server's order or selection.** A search by relevance, a top 10, a ranking, a page of
   `limit` and `sort` — a view, not a whole collection. A reflection orders by its own indexes
   only, and holds the whole collection, never a page of it.
2. **Collections too big for the client.** A reflection holds all of it.
3. **An API that streams no parts.** A `collection` takes any `get: () => Promise<T[]>`; a
   reflection needs parts ending with a token, and a `VERSION` on every entry.
4. **The first render.** A `collection` with `persist` reads `localStorage` as it is made, so the
   list is there in the first frame. A reflection reads IndexedDB, and answers `null` in the first
   frame.

## Stores

### `value<T>(options)`

A single asynchronous value.

```ts
import { value } from 'svas'

const profile = value<Profile>({
  get: () => api.getProfile(),
  revalidate: 60_000,
  persist: 'profile',
  session: false,
  default: null,
  bind: session
})
```

Interface:

```ts
class Value<T> implements Writable<T | null> {
  subscribe(run): Unsubscriber   // triggers sync on first subscribe
  set(value: T | null): void
  update(updater): void
  extract(): T | null            // synchronous read
  sync(): void                   // revalidate if stale
}
```

Options:

- `get?: () => Promise<T | Error>` — fetcher
- `revalidate?: number` — ms before re-fetching (default `300_000`)
- `persist?: string` — storage key
- `session?: boolean` — use `sessionStorage` instead of `localStorage`
- `default?: T` — initial value when no persisted data exists
- `bind?: Readable<unknown | null>` — reset to `default` when bound store is `null`

### `values<T>(options)`

A keyed cache of asynchronous values. Each key has its own `Readable<Maybe<T>>` lifecycle.

```ts
import { values } from 'svas'

const products = values<Product>({
  get: (id) => api.getProduct(id),
  revalidate: 60_000,
  permanent: false,
  stale: true,
  persist: 'products',
  bind: session
})

const product = products.get('42')
```

Interface:

```ts
class Values<T, E extends Error = Error> {
  get(key, options?: { fetch?: boolean }): Readable<Maybe<T, E>>
  set(key, value: T | E, options?: { stash?: boolean }): Readable<T | E>
  reset(key): Maybe<T | E>      // restore stashed persistent value
  extract(key): T | null        // synchronous read, ignores errors
  delete(key): void
  clear(): void
}
```

Options:

- `get?: (key: string) => Promise<T | E>` — per-key fetcher
- `revalidate?: number` — ms before re-fetching (default `300_000`)
- `stale?: boolean` — keep value while revalidating (default `false`)
- `persist?: string` — storage key for the whole map
- `permanent?: boolean` — don't revalidate persisted entries on startup; combine with `revalidate: Infinity` to disable revalidation entirely
- `bind?: Readable<unknown | null>` — clear the cache when bound store is `null`

The `stash` flag marks a value as transient: the previously persisted value is remembered and can be restored with `reset(key)`. Useful for optimistic updates.

### `collection<T>(options)`

A list of identifiable items, optionally backed by a `values` store so individual items can be observed independently.

Items must extend `Identifiable`:

```ts
interface Identifiable {
  id: string
}
```

```ts
import { collection, values } from 'svas'

const items = values<Todo>({ persist: 'todos' })

const todos = collection<Todo>({
  get: () => api.listTodos(),
  values: items,
  revalidate: 60_000,
  stale: true,
  persist: 'todos:list',
  bind: session
})
```

Interface:

```ts
class Collection<T extends Identifiable, E extends Error = Error>
  implements Readable<Maybe<T[], E>>
{
  subscribe(run): Unsubscriber
  add(item: T): void
  set(item: T, options?: { add?: boolean }): void
  update(id, updater: (item) => T | void, options?): void
  delete(id): void
  get(id, options?): Readable<Maybe<T, E>>   // requires `values`
  extract(id): T | null                       // requires `values`
  replace(items: T[]): void
  sync(): this
  fetch(): Promise<this>
}
```

Options:

- `get?: () => Promise<T[] | E>` — list fetcher
- `revalidate?: number` — ms before re-fetching (default `300_000`)
- `stale?: boolean` — keep list while revalidating (default `false`)
- `values?: Values<T, E>` — side store for per-item subscriptions
- `persist?: string` — storage key for the list
- `bind?: Readable<unknown | null>` — clear on bound store nullification

When a `values` store is provided, mutations to the collection are mirrored into it, so components subscribed via `get(id)` update without re-fetching.

### `reflection<T>(options)`

A copy of a collection a server streams, kept in IndexedDB and kept current. It reads the
collection once, and from then on what changed in it, from the token the last read ended with.
Queries answer from the copy, through indexes declared up front.

```ts
import { reflection, expired, ok } from 'svas'

const pots = reflection<Pot>({
  name: 'pots',
  stream: async (token) => {
    const response = await api.stream('/pots/stream/', token)

    // the server no longer continues from this token: the copy is read again from the start
    if (response.status === 410) return expired

    return parts(response) // the application's: the parts of the multipart body, as they arrive
  },
  get: (id) => api.getPot(id),
  indexes: { type: 'type', due: ['type', 'due'] },
  bind: session
})

const green = pots.query('due', { gte: ['green', 0], lte: ['green', Infinity] })
const pot = pots.get(id)

const created = await api.createPot(input)
if (ok(created)) await pots.apply(created)

// an event carries the change, and it is applied: nothing is read
events.on('pots.changed', (pot) => pots.apply(pot))
events.on('pots.removed', ({ id }) => pots.apply({ removed: id }))

// the collection is read again only where events may have been missed
events.on('connected', () => pots.sync())
```

Interface:

```ts
class Reflection<T extends Comparable> {
  query(index, criteria?, options?: { order?: 'asc' | 'desc', limit?: number }): Readable<Maybe<T[]>>
  get(id): Readable<Maybe<T>>
  apply(change: T | { entry: T } | { removed: string, VERSION?: number }): Promise<void>
  remove(id): Promise<void>
  reset(): Promise<Error | null>
  sync(): Promise<Error | null>
  empty(): Promise<void>
  write(id, set: Partial<T> | null): Promise<void>
  writeAll(writes: Iterable<[id, set]>, { signal?, onprogress? }?): Promise<boolean>
  absorb(source: Reflection<T>): Promise<void>
}
```

Options:

- `name: string` — the IndexedDB database, `svas:<name>`
- `stream: (token?: string) => Promise<AsyncIterable<StreamPart<T>> | typeof expired>` — reads
  the collection from a token, or from the start without one. It yields `{ entry }`, `{ removed }`
  and, last, `{ token }`, and answers `expired` where the server no longer continues from the token
- `scope?: () => string | number | undefined` — what the collection is read under: the criteria
  `stream` sends beside the token. May be async
- `get?: (id) => Promise<Maybe<T>>` — an entry the copy does not hold
- `indexes?: Record<string, string | string[]>` — by name: a property, or a list of them
- `bind?: Readable<unknown | null>` — deletes the copy when the bound store is `null`
- `push?: (changes: Push<T>[]) => Promise<T[] | Error>` — sends what was written on the device;
  given, the copy is written with `write` (see [Written on the device](#written-on-the-device))
- `admits?: (change: Push<T>) => boolean` — whether the server can take a change as it is; one it
  cannot is held on the device, unsent, until it is written again
- `sync?: Readable<boolean>` — whether the copy is exchanged with the server; on where not given
- `batch?: number` — how many changes a push sends at most, 100 by default
- `delay?: number` — how long writing pauses before it is pushed, 1000 ms by default
- `steady?: boolean` — push `delay` after the first write not yet pushed, however long writing goes on, instead of once it pauses

The copy is read on the first subscription, and from then on it is kept by what the application
is told: an event that carries a change is applied, and nothing is read for it. `sync()` reads
the collection again, and is for where events may have been missed — a realtime connection that
came back — never for an event that arrived. A query answers `null` until the copy holds the whole collection, and from the
copy at once on every later start. Where the read that was to make the copy whole fails, the query
answers its error, as any store answers a fetch error; a copy that is whole goes on answering, and
`sync()` returns the error. `criteria` is a key of the index, or bounds of one:
`{ gt, gte, lt, lte }`; `id` is always an index.

`apply(change)` takes a change without reading the collection: an entry — the state a write
answered, or what an event carries — or a part as the stream yields them, `{ entry }` or
`{ removed: id }`. An entry is kept where its `VERSION` is higher than the copy's, and taken out
where it is `DELETED`, so changes may come in any order, and beside a read in flight. What was
removed is remembered: an older state of it that comes later does not bring it back. Told the
version it left at, `{ removed: id, VERSION }`, a later version is the entry again; told none, the
next read says.

Whether an entry still belongs to the collection is for whoever reads it to say: the function
that builds the request of `stream` knows its criteria, and one beside it turns an event into
`{ entry }` or `{ removed }` by the same criteria. Removing what the copy does not hold changes
nothing, so it need not know what the entry was before.

`sync()` reads the stream from the token, at whatever the server's history costs to read from it,
or the whole collection where the server keeps no history.

`empty()` says the collection is empty, as it is for an account just made — call it on
registration, before anything subscribes: queries answer `[]`, and nothing is read until `sync()`
or the next start. Once a read has started, it does nothing.

`remove(id)` is `apply({ removed: id })`: an entry the application knows has left the collection,
as after a write that removed it. A read that begins later and still finds the entry brings it
back.

A token is of the criteria it was issued under. Where `stream` reads under criteria that change —
a filter, a moment the collection is read from — name them in `scope`: a copy read under another
scope is dropped and the collection read again, before the server has to refuse the token.
`reset()` does the same on demand.

Where `stream` cannot make a read, it throws: nothing of that read is kept, `sync()` answers the
error, and the next `sync()` reads again.

A read that brought entries is followed by another, from its token, until one brings none: that
is how a collection read in windows is known to have ended. Where `stream` knows a read was the
last — its window came shorter than was asked for, or it told the server to read no deeper — it
says so on the token, `{ token, final: true }`, and no read follows.

A read is kept whole or not at all: one that ends without a token was cut, and the next `sync`
reads it again. A token the server no longer continues from drops the copy, which is read again.
One tab reads at a time, and the others take what it read.

#### Written on the device

Given `push`, a reflection is local-first: the device writes it, offline or not, and the server is
told when there is one to tell.

```ts
const nodes = reflection<Node>({
  name: `nodes:${identity ?? 'local'}`,           // a copy per account, and one without
  stream: (token) => net.stream(token),
  push: (changes) => net.merge(changes),           // [{ id, base, set }] → the entries after the merge
  sync: syncing,                                   // Readable<boolean>: off, nothing is read or sent
  indexes: { parent: 'parent' }
})

await nodes.write(id, { content: 'Milk' })         // the copy answers it at once
await nodes.write(id, null)                        // a deletion, hidden at once
await nodes.writeAll([[a, {}], [b, null]])         // many as one: all of them, or none
await account.absorb(local)                        // the entries of another copy, written into this one
nodes.status                                       // Readable<{ pending, syncing, synced, error }>
```

- `write(id, set)` writes fields of an entry, or deletes it with `null`. The copy answers the
  server's state with what was written over it, at once; an entry the server never had is made, and
  one it never had, deleted, is simply gone.
- `writeAll(writes, { signal, onprogress })` writes many entries as one: all are kept, or none, where
  `signal` stops them or one fails, and it answers whether they were. Queries are read once, after
  the last — `write` in a loop reads them after each, which takes as long as their number squared.
- What was written goes to `push` once writing pauses (`delay`, a second by default), in batches of
  `batch` (100), and on every `sync`, before what changed is read: each change with `base`, the
  `VERSION` it was written over, and the fields — `null` for a deletion. The server decides; it
  answers the entries as they are after, and that is the state. A change it answers nothing for
  was refused, and is dropped.
- A state the stream brings or an event tells of, newer than the copy's, is taken under what was
  written: what the device wrote stays over it until it is pushed. Written again while a push is on
  its way, an entry keeps the newer write over the state that push answered.
- A push that fails keeps what was written, and is tried again on the next `sync`; what changed is
  read all the same. A change `admits` says the server cannot take — a field over its limit — is
  not sent at all, as it would be refused every time and hold back every change after it: it stays
  on the device, answered as written, and goes once it is written again. A copy dropped and read again keeps what was written as well.
- `sync: Readable<boolean>` turns the exchange on and off. Off, nothing is read or sent, and the
  copy is the device's alone; turned on, what was written goes, then what changed comes.
- Queries answer from the copy from the start, whole or not: it is the device's first.
- What changes while a query is being read is read once, after it: a hundred events at once do not
  read it a hundred times.
- `absorb(source)` writes the entries of another copy into this one, as written on the device, and
  deletes that copy — what was kept without an account, brought into one.
- `status` is a store of how the exchange goes: `pending`, how many entries wait to be sent;
  `syncing`; `synced`, when the last exchange ended well (`null`: not since the page loaded); and
  `error`, what the last one failed with.

## Utilities

### `ok(value)`

Type guard narrowing a `Maybe<T>` to `T`:

```ts
import { ok } from 'svas'

if (ok($user)) {
  $user.name // typed as T, excludes null | Error
}
```

### `ensure(store)`

Synchronously reads a store and throws if the value is `null` or an `Error`. Use in code paths where the value is known to be resolved.

```ts
import { ensure } from 'svas'

const user = ensure(userStore)
```

### `having(store)`

Returns a promise that resolves with the first non-null, non-error value of the store.

```ts
import { having } from 'svas'

const user = await having(userStore) // T
```

### `awaited(store)`

Returns a promise that resolves with the first non-null value of the store, including errors.

```ts
import { awaited } from 'svas'

const result = await awaited(userStore) // T | Error
```

### `once(store, condition)`

Returns a promise that resolves with the first value satisfying `condition`. Building block for `having` and `awaited`.

```ts
import { once } from 'svas'

const ready = await once(status, (s) => s === 'ready')
```

### `combined(...stores)`

Combines multiple `Maybe` stores into one. Resolves to the tuple of values when all are non-null, to the first encountered `Error`, or to `null` while any is still loading.

```ts
import { combined } from 'svas'

const both = combined(user, settings)

// $both: [User, Settings] | null | Error
```

### `sync(store, item, options?)`

Merges a versioned item into a `Collection` or `Value` based on `VERSION`, and optionally deletes when `DELETED` is set. Useful for applying server events.

```ts
interface Comparable {
  id: string
  VERSION: number
  DELETED?: number | null
}
```

```ts
import { sync } from 'svas'

sync(todos, incoming)                    // insert/update if newer
sync(todos, incoming, { delete: false }) // ignore tombstones
```

### `Async`

Svelte component for rendering a `Maybe` store with `waiting`, `error`, and `awaited` snippets.

While the store has no value, `Async` renders `waiting`, and nothing where it is not given: what loading looks like is the app's to declare. An error it renders with `error`, and nothing where it is not given: what a failure looks like is the app's to declare too.

```svelte
<script lang="ts">
  import { Async } from 'svas'
</script>

<Async store={user}>
  {#snippet waiting()}<Spinner />{/snippet}
  {#snippet error(e)}<ErrorView {e} />{/snippet}
  {#snippet awaited(value)}<Profile {value} />{/snippet}
</Async>
```

## Types

```ts
import type { Maybe } from 'svas'

type Maybe<T, E extends Error = Error> = null | T | E
```
