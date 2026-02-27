## Monday 2nd

### Hackage readiness (PV)

- Merged [docs: add Haddock documentation to all exports #26](https://github.com/paolino/haskell-csmt/pull/26)
- Merged [chore: add version bounds to all dependencies #29](https://github.com/paolino/haskell-csmt/pull/29)
- Merged [fix: relax QuickCheck bounds for Cardano compatibility #30](https://github.com/paolino/haskell-csmt/pull/30)
- Merged [fix: add autogen-modules for Paths_csmt #31](https://github.com/paolino/haskell-csmt/pull/31)
- Merged [chore: complete package metadata #32](https://github.com/paolino/haskell-csmt/pull/32)

### TypeScript library (PV)

- Merged [feat: TypeScript library for CSMT proof verification #25](https://github.com/paolino/haskell-csmt/pull/25)

### CI and release pipeline (PV)

Issues: [#27](https://github.com/paolino/haskell-csmt/issues/27), [#34](https://github.com/paolino/haskell-csmt/issues/34)

- Merged [ci: add workflow concurrency control per branch #28](https://github.com/paolino/haskell-csmt/pull/28)
- Merged [feat: add release pipeline #35](https://github.com/paolino/haskell-csmt/pull/35)
- Merged [fix: keep 0.x versioning in release-please #37](https://github.com/paolino/haskell-csmt/pull/37)
- Merged [fix: add workflow_dispatch to release #39](https://github.com/paolino/haskell-csmt/pull/39)
- Merged [fix: read version from manifest #41](https://github.com/paolino/haskell-csmt/pull/41)
- Merged [fix: handle bundler outputs in release #43](https://github.com/paolino/haskell-csmt/pull/43)
- Merged [fix: correct artifact copy commands for bundler outputs #45](https://github.com/paolino/haskell-csmt/pull/45)
- Released [v0.3.1](https://github.com/paolino/haskell-csmt/pull/42) and [v0.3.2](https://github.com/paolino/haskell-csmt/pull/44)
- Closed [#27](https://github.com/paolino/haskell-csmt/issues/27), [#34](https://github.com/paolino/haskell-csmt/issues/34)

### Documentation (PV)

- Merged [docs: add asciinema demo scripts and recording instructions #33](https://github.com/paolino/haskell-csmt/pull/33)

### Open work (PV)

- Opened [#46](https://github.com/paolino/haskell-csmt/issues/46) — harmonize insertion with TreePath abstraction
- Opened [#49](https://github.com/paolino/haskell-csmt/issues/49) — add batch and streaming insertion
- Opened [refactor: generalize path extraction with unified TreePath type #47](https://github.com/paolino/haskell-csmt/pull/47)
- Opened [feat: add MPF (Merkle Patricia Forest) support #48](https://github.com/paolino/haskell-csmt/pull/48)
- Opened [feat(csmt): add batch and streaming insertion #50](https://github.com/paolino/haskell-csmt/pull/50)

## Tuesday 17th

### Secondary indexing (PV)

Issue: [#52](https://github.com/paolino/haskell-csmt/issues/52)

- Merged [feat: add treePrefix to FromKV for secondary indexing #51](https://github.com/paolino/haskell-csmt/pull/51) — `treePrefix :: v -> Key` field in `FromKV`, insertion uses prefixed tree key, deletion queries KV first to compute it
- Opened [#52](https://github.com/paolino/haskell-csmt/issues/52) — prefix inclusion proof: connect completeness proof to tree root

## Tuesday 24th

### Snapshot API adaptation (PV)

- Merged [fix: adapt to rocksdb-kv-transactions snapshot API #54](https://github.com/paolino/haskell-csmt/pull/54) — updated to new snapshot-backed transaction interface

## Thursday 26th

### CI fixes (PV)

- Merged [fix: sanitize nix store paths in asciinema cast files #55](https://github.com/paolino/haskell-csmt/pull/55)
