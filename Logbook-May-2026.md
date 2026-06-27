# Logbook — May 2026

> **Week of May 4** — Light maintenance week after the dense April WASM sprint. CI
> updated to use localhost PR preview checks. The library is stable; next step is
> wiring `mpf-test-lib` to cross-compile to WASM so downstream test harnesses can run
> in the browser.

## Tuesday 5th

### CI (PV)

- Merged [Use localhost PR preview checks #159][159]

> **Week of May 25** — Opened the `mpf-test-lib` WASM cross-compilation PR: by
> building on the pure `mpf-write` path the test library gains WASM compatibility
> without C FFI. This sets up the consumer integration work expected to land in June.

## Sunday 31st

### MPF test-lib WASM (PV)

- Opened [feat(mpf-test-lib): build on pure mpf-write so it cross-compiles to wasm #160][160]

[159]: https://github.com/lambdasistemi/haskell-mts/pull/159
[160]: https://github.com/lambdasistemi/haskell-mts/pull/160
