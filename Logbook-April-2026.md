# Logbook — April 2026

## Thursday 2nd

### CI (PV)

- Merged [Update GitHub Actions to Node.js 24 #132][132]

## Thursday 3rd

### Plutus Data encoding (PV)

Issue: [#130][i130]

- Merged [Plutus Data encoding for CSMT inclusion proofs #133][133] — closed [#130][i130]

### Lean crash recovery model (PV)

Issue: [#114][i114]

- Merged [Lean model of bucketed replay and crash recovery #134][134] — closed [#114][i114]

### Exclusion proofs (PV)

Issue: [#2][i2]

- Merged [exclusion proofs for CSMT #135][135] — closed [#2][i2]

## Tuesday 7th

### Proof format breaking change (PV)

- Merged [feat!: remove proofRootHash from InclusionProof #138][138] — verifier now computes its own root from the proof
- Merged [fix: maintain journalSizeKey counter in mkKVOnlyOps #139][139]

## Tuesday 21st

### csmt-verify sublibrary + WASM (PV)

- Merged [feat: csmt-verify sublibrary + WASM build #141][141] — pure Haskell, no C FFI; builds as WASM via GHC WASM backend; browser demo published in docs

## Wednesday 22nd

### csmt-core extraction + WASM write paths (PV)

- Merged [refactor: extract csmt-core, deduplicate csmt and csmt-verify #143][143]
- Opened [Port CSMT write path to WASM with browser storage demo #145][145]
- Opened [feat: port MPF write path to WASM with browser demo #147][147]

## Thursday 23rd

### WASM write paths + MPF exclusion proofs (PV)

- Merged [Port CSMT write path to WASM with browser storage demo #145][145]
- Merged [feat: port MPF write path to WASM with browser demo #147][147]
- Merged [feat: add MPF exclusion proofs with Aiken parity #150][150]
- Merged [docs: refresh MPF post-merge guides #151][151]
- Merged [feat: export wasm flake artifacts and demo apps #152][152]

## Wednesday 30th

### Completeness proofs (PV)

- Merged [feat: csmt-verify exposes CompletenessProof codec + verifier #154][154]
- Merged [feat: csmt-verify completeness proofs cover absent prefixes #156][156]
- Merged [fix: verifyCompletenessProof accepts absolute-key leaves under non-empty prefix #158][158]

[132]: https://github.com/lambdasistemi/haskell-mts/pull/132
[133]: https://github.com/lambdasistemi/haskell-mts/pull/133
[134]: https://github.com/lambdasistemi/haskell-mts/pull/134
[135]: https://github.com/lambdasistemi/haskell-mts/pull/135
[138]: https://github.com/lambdasistemi/haskell-mts/pull/138
[139]: https://github.com/lambdasistemi/haskell-mts/pull/139
[141]: https://github.com/lambdasistemi/haskell-mts/pull/141
[143]: https://github.com/lambdasistemi/haskell-mts/pull/143
[145]: https://github.com/lambdasistemi/haskell-mts/pull/145
[147]: https://github.com/lambdasistemi/haskell-mts/pull/147
[150]: https://github.com/lambdasistemi/haskell-mts/pull/150
[151]: https://github.com/lambdasistemi/haskell-mts/pull/151
[152]: https://github.com/lambdasistemi/haskell-mts/pull/152
[154]: https://github.com/lambdasistemi/haskell-mts/pull/154
[156]: https://github.com/lambdasistemi/haskell-mts/pull/156
[158]: https://github.com/lambdasistemi/haskell-mts/pull/158
[i114]: https://github.com/lambdasistemi/haskell-mts/issues/114
[i2]: https://github.com/lambdasistemi/haskell-mts/issues/2
[i130]: https://github.com/lambdasistemi/haskell-mts/issues/130
