# Logbook — March 2026

## Saturday 1st

### MTS shared interface and MPF (PV)

- Merged [shared MTS interface with MPF implementation #59][59] — MerkleTreeStore record with type families, 10 shared QuickCheck properties, CSMT and MPF constructors
- Closed [#46][i46], [#52][i52], [#1][i1]

## Sunday 2nd

### API refinements (PV)

- Merged [export packHexKey, nibbleBytes, merkleProof from MPF.Hashes #60][60]
- Merged [Aiken-compatible Leaf/Fork proof steps #61][61] — cross-validated against TypeScript reference vectors
- Merged [rebrand documentation from CSMT to MTS #62][62]
- Merged [anchor proofs to their root hash #64][64] — mtsMkProof returns (MtsHash, MtsProof)
- Merged [replace stale haskell-csmt references #65][65]
- Merged [expose transactional MTS constructors for composable operations #67][67]
- Merged [completeness proofs with prefix inclusion #68][68]
- Closed [#58][i58], [#66][i66], [#57][i57], [#63][i63]

## Monday 3rd

### Prefix-scoped operations and rollbacks (PV)

- Merged [prefix-scoped MPF operations for dynamic namespaces #70][70]
- Merged [prefix-scoped CSMT operations #72][72]
- Merged [split-mode MTS with KVOnly bootstrap and journal replay #73][73] — 203 tests
- Added Lean 4 formalization for rollbacks, proved rollback correctness
- Closed [#71][i71], [#69][i69], [#56][i56]

## Tuesday 4th

### Rollbacks sub-library (PV)

- Merged [rollbacks sub-library with Lean proofs #75][75]
- Merged [generalize cf/op phantoms in transactional constructors #76][76]
- Merged [use format-check in CI and add hlint job #77][77]
- Merged [CBOR proof serialization, root export, RocksDB MPF tests #78][78]
- Closed [#74][i74], [#11][i11]

## Wednesday 5th

### Test vectors (PV)

- Merged [csmt-test-vectors executable for Aiken test generation #79][79]
- Merged [CSMT pop test vectors #82][82]
- Merged [fix: add pop to CSMT test vectors import #83][83]
- Merged [symmetric vectors + aiken-codegen refactor #85][85]
- Closed [#81][i81], [#84][i84]

## Tuesday 10th

### Org migration (PV)

- Merged [switch CI to NixOS runners and update org references #86][86]

## Thursday 12th

### Bug fix (PV)

- Merged [fix: exclude storage prefix from pslNeighborKeyPath #88][88]
- Closed [#87][i87]

## Friday 13th

### MkDocs migration (PV)

- Merged [migrate mkdocs gh-deploy to mkdocs-deploy wrapper #90][90]
- Closed [#89][i89]

## Monday 17th

### Parallel CSMT population (PV)

- Merged [batch and bucketed insertion for parallel CSMT population #93][93]
- Merged [add delete support to patchParallel #96][96]
- Merged [add Ops GADT with bidirectional KVOnly/Full transitions #98][98]

## Tuesday 18th

### Crash recovery and Lean proofs (PV)

- Merged [add replay tracing callback to patchParallel #101][101] — closed [#100][i100]
- Merged [prove journal/KV/CSMT invariants in Lean 4 #102][102]
- Merged [three-tag journal elision + mergeSubtreeRoots fix #104][104]
- Merged [persistent database metrics (kvCount, journalSize) #106][106] — closed [#105][i105]
- Merged [crash recovery for bucketed replay #108][108] — closed [#107][i107]

## Wednesday 19th

### Rollback improvements (PV)

- Merged [add unguarded replay runner to mkKVOnlyOps #111][111] — closed [#109][i109]
- Merged [persistent rollback point counter #112][112] — closed [#110][i110]
- Merged [add pruneExcess to MTS.Rollbacks.Store #116][116] — closed [#115][i115]

## Thursday 27th

### Test coverage and CI (PV)

- Merged [improve HPC coverage for leaf modules #118][118]
- Merged [fix cabal check warnings, add CI job #119][119]
- Merged [remove unused sparse-merkle-trees dependency #120][120] — closed [#117][i117]
- Merged [initialize Spec Kit with project constitution #121][121]
- Merged [add replay tracing with entries-remaining #122][122]

## Tuesday 31st

### MPF performance and compact proofs (PV)

Issue: [#128][i128]

- Merged [fix MPF insertion (38x faster) with unified benchmark #127][127]
- Merged [compact CSMT inclusion proof CBOR encoding (62% smaller) #129][129] — closed [#128][i128]

[93]: https://github.com/lambdasistemi/haskell-mts/pull/93
[96]: https://github.com/lambdasistemi/haskell-mts/pull/96
[98]: https://github.com/lambdasistemi/haskell-mts/pull/98
[101]: https://github.com/lambdasistemi/haskell-mts/pull/101
[102]: https://github.com/lambdasistemi/haskell-mts/pull/102
[104]: https://github.com/lambdasistemi/haskell-mts/pull/104
[106]: https://github.com/lambdasistemi/haskell-mts/pull/106
[108]: https://github.com/lambdasistemi/haskell-mts/pull/108
[111]: https://github.com/lambdasistemi/haskell-mts/pull/111
[112]: https://github.com/lambdasistemi/haskell-mts/pull/112
[116]: https://github.com/lambdasistemi/haskell-mts/pull/116
[118]: https://github.com/lambdasistemi/haskell-mts/pull/118
[119]: https://github.com/lambdasistemi/haskell-mts/pull/119
[120]: https://github.com/lambdasistemi/haskell-mts/pull/120
[121]: https://github.com/lambdasistemi/haskell-mts/pull/121
[122]: https://github.com/lambdasistemi/haskell-mts/pull/122
[127]: https://github.com/lambdasistemi/haskell-mts/pull/127
[129]: https://github.com/lambdasistemi/haskell-mts/pull/129
[i100]: https://github.com/lambdasistemi/haskell-mts/issues/100
[i105]: https://github.com/lambdasistemi/haskell-mts/issues/105
[i107]: https://github.com/lambdasistemi/haskell-mts/issues/107
[i109]: https://github.com/lambdasistemi/haskell-mts/issues/109
[i110]: https://github.com/lambdasistemi/haskell-mts/issues/110
[i115]: https://github.com/lambdasistemi/haskell-mts/issues/115
[i117]: https://github.com/lambdasistemi/haskell-mts/issues/117
[i128]: https://github.com/lambdasistemi/haskell-mts/issues/128
[59]: https://github.com/lambdasistemi/haskell-mts/pull/59
[60]: https://github.com/lambdasistemi/haskell-mts/pull/60
[61]: https://github.com/lambdasistemi/haskell-mts/pull/61
[62]: https://github.com/lambdasistemi/haskell-mts/pull/62
[64]: https://github.com/lambdasistemi/haskell-mts/pull/64
[65]: https://github.com/lambdasistemi/haskell-mts/pull/65
[67]: https://github.com/lambdasistemi/haskell-mts/pull/67
[68]: https://github.com/lambdasistemi/haskell-mts/pull/68
[70]: https://github.com/lambdasistemi/haskell-mts/pull/70
[72]: https://github.com/lambdasistemi/haskell-mts/pull/72
[73]: https://github.com/lambdasistemi/haskell-mts/pull/73
[75]: https://github.com/lambdasistemi/haskell-mts/pull/75
[76]: https://github.com/lambdasistemi/haskell-mts/pull/76
[77]: https://github.com/lambdasistemi/haskell-mts/pull/77
[78]: https://github.com/lambdasistemi/haskell-mts/pull/78
[79]: https://github.com/lambdasistemi/haskell-mts/pull/79
[82]: https://github.com/lambdasistemi/haskell-mts/pull/82
[83]: https://github.com/lambdasistemi/haskell-mts/pull/83
[85]: https://github.com/lambdasistemi/haskell-mts/pull/85
[86]: https://github.com/lambdasistemi/haskell-mts/pull/86
[88]: https://github.com/lambdasistemi/haskell-mts/pull/88
[90]: https://github.com/lambdasistemi/haskell-mts/pull/90
[i1]: https://github.com/lambdasistemi/haskell-mts/issues/1
[i11]: https://github.com/lambdasistemi/haskell-mts/issues/11
[i46]: https://github.com/lambdasistemi/haskell-mts/issues/46
[i52]: https://github.com/lambdasistemi/haskell-mts/issues/52
[i56]: https://github.com/lambdasistemi/haskell-mts/issues/56
[i57]: https://github.com/lambdasistemi/haskell-mts/issues/57
[i58]: https://github.com/lambdasistemi/haskell-mts/issues/58
[i63]: https://github.com/lambdasistemi/haskell-mts/issues/63
[i66]: https://github.com/lambdasistemi/haskell-mts/issues/66
[i69]: https://github.com/lambdasistemi/haskell-mts/issues/69
[i71]: https://github.com/lambdasistemi/haskell-mts/issues/71
[i74]: https://github.com/lambdasistemi/haskell-mts/issues/74
[i81]: https://github.com/lambdasistemi/haskell-mts/issues/81
[i84]: https://github.com/lambdasistemi/haskell-mts/issues/84
[i87]: https://github.com/lambdasistemi/haskell-mts/issues/87
[i89]: https://github.com/lambdasistemi/haskell-mts/issues/89
