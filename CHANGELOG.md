# [4.4.0](https://github.com/temich/svas/compare/v4.3.0...v4.4.0) (2026-12-12)


### Features

* **reflection:** many entries are written as one ([175ddf5](https://github.com/temich/svas/commit/175ddf5f537246d071ecfbc891da92cfa56dd5df))


### Performance Improvements

* **reflection:** many events at once read a query once ([6dc30dd](https://github.com/temich/svas/commit/6dc30ddab77abb5fcc645c793887cf1e71c8421f))

# [4.3.0](https://github.com/temich/svas/compare/v4.2.1...v4.3.0) (2026-12-09)


### Features

* **reflection:** a steady push sends what is written while writing goes on ([8ad420d](https://github.com/temich/svas/commit/8ad420d6a5b74288f13b5bbeeca6df101bafcad1))

## [4.2.1](https://github.com/temich/svas/compare/v4.2.0...v4.2.1) (2026-12-08)


### Bug Fixes

* **reflection:** a deletion of an entry made on the device goes to the server once the entry was sent ([2004d01](https://github.com/temich/svas/commit/2004d016d33105c6263afdb2051b9b7f737c9d26))

# [4.2.0](https://github.com/temich/svas/compare/v4.1.0...v4.2.0) (2026-12-06)


### Bug Fixes

* **reflection:** an entry made again after it was deleted outlives the server's deletion ([a54f773](https://github.com/temich/svas/commit/a54f773d9336455f93e72f097a47898769086d48))


### Features

* **reflection:** hold a change the server cannot take, so it holds back nothing else ([457135d](https://github.com/temich/svas/commit/457135d82028ffa095a318f0ea9ceed185218fd0))

# [4.1.0](https://github.com/temich/svas/compare/v4.0.2...v4.1.0) (2026-10-26)


### Features

* **reflection:** a copy written on the device, pushed while sync is on ([d1053f0](https://github.com/temich/svas/commit/d1053f0517ab44192d965c60ea137e3c188d65dd))
* **reflection:** status of the exchange ([bb5bdf6](https://github.com/temich/svas/commit/bb5bdf62efbed7acb2617d5d2b1b9ca7bc72a479))

## [4.0.2](https://github.com/temich/svas/compare/v4.0.1...v4.0.2) (2026-10-21)


### Bug Fixes

* a stale read changes no store as it reads ([a665881](https://github.com/temich/svas/commit/a6658817e005adf8359784449c5fc1894e7d2b64))

## [4.0.1](https://github.com/temich/svas/compare/v4.0.0...v4.0.1) (2026-10-19)


### Bug Fixes

* a server renders what a store holds and fetches nothing ([167d983](https://github.com/temich/svas/commit/167d98361836a02a1bd4c08be9d21988202df2fb))
* **reflection:** a server renders what the copy holds and requests no entry ([c726ed9](https://github.com/temich/svas/commit/c726ed9d0efe7c3f788cca403b71ce4df01fb863))

# [4.0.0](https://github.com/temich/svas/compare/v3.3.0...v4.0.0) (2026-10-15)


* feat!: `Async` shows nothing on an error, unless the app says what ([177e820](https://github.com/temich/svas/commit/177e8208665507599315b00981ba993749792f2f))


### BREAKING CHANGES

* `Async` renders nothing while the store holds an error and
no `error` snippet is given.

Co-Authored-By: Claude Opus 5.5 <noreply@anthropic.com>

# [3.3.0](https://github.com/temich/svas/compare/v3.2.0...v3.3.0) (2026-10-11)


### Features

* **reflection:** a change is applied as a part, and what was removed is remembered ([9b63053](https://github.com/temich/svas/commit/9b6305344d173ed1d4047a5a397b60273f81f7a3))

# [3.2.0](https://github.com/temich/svas/compare/v3.1.1...v3.2.0) (2026-10-10)


### Features

* **reflection:** a stream says a read was the last ([5dc5679](https://github.com/temich/svas/commit/5dc5679469141a28b23316cecf4553afade601d2))
* **reflection:** an entry is taken out, the copy reset, and a scope named ([34a8d82](https://github.com/temich/svas/commit/34a8d82518ef09d3e6a93e3c31d062026790d632))

## [3.1.1](https://github.com/temich/svas/compare/v3.1.0...v3.1.1) (2026-10-10)


### Bug Fixes

* **reflection:** a query answers the error of the read that was to make the copy whole ([56f0deb](https://github.com/temich/svas/commit/56f0deb9b2bed342903aa0c5d3b99fe11a4e6d0c))

# [3.1.0](https://github.com/temich/svas/compare/v3.0.0...v3.1.0) (2026-09-27)


### Bug Fixes

* leave the copy to a read that started before the collection was said to be empty ([d89d82d](https://github.com/temich/svas/commit/d89d82d7e43748f5f2220adfad293e2981d05413))


### Features

* add reflection, a collection kept in IndexedDB and read from a token ([7972e2c](https://github.com/temich/svas/commit/7972e2cacd048b95ca26d87a30f8b5ed461a191c))
* let a reflection take the state a write answered, without reading it ([132345f](https://github.com/temich/svas/commit/132345fc5e7eb38610a5d2711b0c7ef9af84df89))
* say a collection is empty by a call made on registration ([8d69e83](https://github.com/temich/svas/commit/8d69e8349b739bfad01b9927a79fe18a1a94cd08))

# [3.0.0](https://github.com/temich/svas/compare/v2.0.1...v3.0.0) (2026-09-18)


* feat!: `Async` shows nothing while loading, unless the app says what ([238068f](https://github.com/temich/svas/commit/238068f7ded720f5da4e975be02d1739ab5455b5))


### BREAKING CHANGES

* `Async` renders nothing while the store has no value and no `waiting`
snippet is given. @lucide/svelte is no longer a peer dependency.

Co-Authored-By: Claude Opus 5 <noreply@anthropic.com>

## [2.0.1](https://github.com/temich/svas/compare/v2.0.0...v2.0.1) (2026-09-05)


### Bug Fixes

* **package:** the svelte peer range says which major it is ([e17b1be](https://github.com/temich/svas/commit/e17b1be415b1257fe9e1ae712677b13cd96459e6))

# [2.0.0](https://github.com/temich/svas/compare/v1.7.1...v2.0.0) (2026-09-05)


* feat!: `sync` compares the system properties by their new names ([bc47bde](https://github.com/temich/svas/commit/bc47bdeb9a4401423cb118134306a5a5e6f0b9bf))


### BREAKING CHANGES

* an item passed to `sync` carries `VERSION` and `DELETED`
rather than `_version` and `_deleted`.

Co-Authored-By: Claude Opus 5 <noreply@anthropic.com>

## [1.7.1](https://github.com/temich/svas/compare/v1.7.0...v1.7.1) (2026-04-14)


### Bug Fixes

* **collection:** prevent concurrent intitial requests ([b8524cb](https://github.com/temich/svas/commit/b8524cb3a3f3c68c5c53d787137c06440d852465))

# [1.7.0](https://github.com/temich/svas/compare/v1.6.0...v1.7.0) (2026-04-09)


### Features

* **sync:** add `delete` option ([850157a](https://github.com/temich/svas/commit/850157afdac94feb8a150b11fa596870bf5356c7))

# [1.6.0](https://github.com/temich/svas/compare/v1.5.1...v1.6.0) (2026-03-23)


### Features

* add `get` to `value` ([2b97202](https://github.com/temich/svas/commit/2b9720296bbf0b2ccfab23f3372915993261b15c))

## [1.5.1](https://github.com/temich/svas/compare/v1.5.0...v1.5.1) (2026-03-13)


### Bug Fixes

* **collection:** set values on set ([7f32cdd](https://github.com/temich/svas/commit/7f32cdd5f844852973e3b86162442e103dcdc0cb))

# [1.5.0](https://github.com/temich/svas/compare/v1.4.0...v1.5.0) (2026-02-11)


### Features

* remove `class` prop ([ba6b17b](https://github.com/temich/svas/commit/ba6b17bbfb365b3ca7e691a68a680ae67f68952b))

# [1.4.0](https://github.com/temich/svas/compare/v1.3.0...v1.4.0) (2026-01-30)


### Features

* add reload button on error ([23dd2cf](https://github.com/temich/svas/commit/23dd2cfb485c21b98256cc0fd3fddc94dbb2b5b4))
* export `once` ([4ef66cf](https://github.com/temich/svas/commit/4ef66cf8686223bf67bcaa29b8a486227b8faee2))

# [1.3.0](https://github.com/temich/svas/compare/v1.2.1...v1.3.0) (2026-01-10)


### Features

* handle invalid storage values ([5538eb9](https://github.com/temich/svas/commit/5538eb9f6a892763fa459916178e1d4b45f0e079))

## [1.2.1](https://github.com/temich/svas/compare/v1.2.0...v1.2.1) (2026-01-09)


### Bug Fixes

* **combined:** fix reactivity ([729da48](https://github.com/temich/svas/commit/729da48b97aaf293388bb1a06de26726cbc0d44e))

# [1.2.0](https://github.com/temich/svas/compare/v1.1.0...v1.2.0) (2025-12-29)


### Features

* remove wrapping `<div>` from `<Async />` ([cdeffa7](https://github.com/temich/svas/commit/cdeffa7c32d2083f25351269bc82e9a604322cbc))

# [1.1.0](https://github.com/temich/svas/compare/v1.0.0...v1.1.0) (2025-12-26)


### Features

* swap sync arguments ([722aa85](https://github.com/temich/svas/commit/722aa855e3adc729a3882f58516a6e989d0e6b0f))

# 1.0.0 (2025-12-09)


### Bug Fixes

* **collection:** set error value on refresh ([67c7316](https://github.com/temich/svas/commit/67c7316d36d429e48f318e414e236472d6381781))
* fix import ([a616e13](https://github.com/temich/svas/commit/a616e13030773b01d3d22437a5c373602dd51d4c))
* **value:** apply `map` on update ([776b16e](https://github.com/temich/svas/commit/776b16edbea1c87f7008eda0aa026e642c7710fd))
* **value:** update `map` types ([0763446](https://github.com/temich/svas/commit/076344670c1c6d99d8995d98054f77dde9ff6638))
* **value:** use `default` when clearing bound ([b5e36ee](https://github.com/temich/svas/commit/b5e36eeceb90d2e8e3f00fcfedcfef4c3837aead))


### Features

* add `collection.fetch` ([b8e7b64](https://github.com/temich/svas/commit/b8e7b64e4ab030cbcc009b1cd99bdc4c8dc3c5c3))
* add implementation ([65d593b](https://github.com/temich/svas/commit/65d593bf460e118348880659bac8238ede809f0a))
* **collection:** add `update` options ([c5d775f](https://github.com/temich/svas/commit/c5d775f39047a822f53ecbc301f82cd2835ee907))
