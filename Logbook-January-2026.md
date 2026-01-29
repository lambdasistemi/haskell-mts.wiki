## Friday 9th

### Transactions support (PV)

Issue: [#7](https://github.com/paolino/haskell-csmt/issues/7)

Christmas time made me realize that `csmt` interface doesn't support clients to plug in operations inside the transactions.

Looking at cardano-utxo-csmt we need that in at least 2 cases
- changes comes in batches (one block -> multiple txs -> multiple changes for each tx)
- inverse operations tail queue has to be updated atomically with the csmt

The haskell library doesn't support that so I implemented a small library over it with 2 goals
- expose a monad (DSL) to track transaction building in memory
- have a way to index different rocksdb column-families when using the DSL inside the transaction

## Monday 12th

### Transactions support (PV)

PRs: [#8](https://github.com/paolino/haskell-csmt/pull/8)

- Updated tests
- Moved the rocksdb-transaction lib in a separate sub-package
- stop supporting arx format and mode to AppImage (arx doesn't build anymore :shrug: )

## Tuesday 13th

### RocksDB Cursor support (PV)

Issue: [#7](https://github.com/paolino/haskell-csmt/issues/7)

PRs: [#9](https://github.com/paolino/haskell-csmt/pull/9)

- Added support for cursor operations
    - The DSL now supports cursors that can be opened inside a transaction and used to iterate over the tables contents
    - The cursor DSL operations are mostly reflecting the rocksdb but as with the transaction DSL they are implementable by other KV backends https://github.com/paolino/haskell-csmt/blob/0d5ea88b347b74b5cebcaf2b33703104bee9dd58/src/rocksdb-transactions/Database/KV/Cursor.hs#L50
    - The transaction DSL now supports cursor operations https://github.com/paolino/haskell-csmt/blob/0d5ea88b347b74b5cebcaf2b33703104bee9dd58/src/rocksdb-transactions/Database/KV/Transaction.hs#L105 . The trick is that the cursor DSL can lift the transaction DSL operations while itself being a transaction operation.
    - Added an E2E test for cursor operations inside transactions https://github.com/paolino/haskell-csmt/blob/0d5ea88b347b74b5cebcaf2b33703104bee9dd58/test/CSMT/Backend/RocksDB/TransactionSpec.hs#L102

## Thursday 15th

### RocksDB Cursor support (PV)

Issue: [#7](https://github.com/paolino/haskell-csmt/issues/7)

- Fixed a bug in the cursor implementation where the `seek` operation was not using the column type

## Monday 19th

### KV-Transactions (PV)

Issue: [#7](https://github.com/paolino/haskell-csmt/issues/7)

- Added support for iterating outside transactions
- Added synchronized runner for transactions. This should help with concurrent usage of the same DB instance across multiple threads.
- Added reset instruction to transaction DSL

## Saturday 24th

### Extract kv-transactions and code quality (PV)

- Merged PR [refactor: use external rocksdb-kv-transactions package #12][12]
    - Extracted kv-transactions to a separate repository [rocksdb-kv-transactions](https://github.com/paolino/rocksdb-kv-transactions)
    - Removed internal `kv-transactions` and `rocksdb-kv-transactions` sub-libraries
    - Updated imports: `mkCols` → `fromPairList`
- Merged PR [Improve code quality: documentation and naming #13][13]
    - Added Haddock documentation comments to all CSMT library modules
    - Fixed typos: `stepSibiling` → `stepSibling`, `sibiling` → `sibling`
    - Renamed functions for clarity: `opposite` → `oppositeDirection`, `mkCompose` → `buildComposeTree`, `mkInclusionProof` → `buildInclusionProof`
    - Expanded README and mkdocs with concepts page and library API guide
    - Improved justfile with dynamic file discovery using `find`
- Merged PR [Fix repository URLs from csmt to haskell-csmt #14][14]
    - Fixed GitHub Pages, badge links, and release URLs to use correct repository name

## Wednesday 28th

### Proof format improvements (PV)

- Opened Issue [Simplify inclusion proof format #16][16]
    - Plan to simplify the proof format for better client consumption
    - Related to cardano-utxo-csmt#60
- Closed Issue [Support transactions and column families in rocksdb #7][7]
    - Completed via external rocksdb-kv-transactions package

## Wednesday 29th

### Hackage readiness milestone (PV)

- Created milestone [v0.3.5][m0.3.5] targeting Hackage readiness
- Opened tracking issues:
  - [#21][i21] - `cabal check` must pass
  - [#22][i22] - Complete Haddock documentation
  - [#23][i23] - Complete package metadata
  - [#24][i24] - Version bounds on all dependencies

[7]: https://github.com/paolino/haskell-csmt/issues/7
[12]: https://github.com/paolino/haskell-csmt/pull/12
[13]: https://github.com/paolino/haskell-csmt/pull/13
[14]: https://github.com/paolino/haskell-csmt/pull/14
[16]: https://github.com/paolino/haskell-csmt/issues/16
[m0.3.5]: https://github.com/paolino/haskell-csmt/milestone/4
[i21]: https://github.com/paolino/haskell-csmt/issues/21
[i22]: https://github.com/paolino/haskell-csmt/issues/22
[i23]: https://github.com/paolino/haskell-csmt/issues/23
[i24]: https://github.com/paolino/haskell-csmt/issues/24