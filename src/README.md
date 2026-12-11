# Src

Directory: src, and nothing outside this directory, and nothing outside this directory.

<!-- readme:internal: an internal directory of wasm-analytics-engine; it has no installable or deployable entry of its own -->

## Purpose

This directory is part of the application route structure.

## Limitations

- **An internal part of `wasm-analytics-engine`.** It ships no surface of its own; the project's page owns the contract.
- **Nothing here is reachable from outside** — no host, command, or published import is served from this directory.
- **It moves with its parent**, and the parent's limits apply.

## License

MPL-2.0 — see [`LICENSE`](../../LICENSE).

Last verified: 2026-12-09 · page reviewed; no live host claimed by this page.
