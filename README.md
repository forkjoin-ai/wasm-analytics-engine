# @affectively/wasm-analytics-engine

## Purpose, architecture, and failure boundaries

Bounded analytics in WASM. Typed input and output schemas, memory limits, and deterministic operations form the API contract. Malformed data, allocation failure, non-finite output, or unsupported modules reject. Treat modules and datasets as untrusted; tests do not establish causal interpretation.


High-performance WebAssembly analytics engine written in Rust.

[![npm](https://img.shields.io/npm/v/@affectively/wasm-analytics-engine.svg)](https://www.npmjs.com/package/@affectively/wasm-analytics-engine)
[![License: MPL-2.0](https://img.shields.io/badge/License-MPL--2.0-brightgreen.svg)](https://opensource.org/licenses/MPL-2.0)

## Features

- **Metrics Computation** - Calculate analytics metrics at WASM speed
- **Event Processing** - Process and transform event streams
- **Aggregations** - Efficient count, sum, average operations
- **Funnel Analysis** - Compute conversion funnels

## Installation

```bash
npm install @affectively/wasm-analytics-engine
```

## Quick Start

```typescript
import init, { process_events, compute_funnel, aggregate_metrics } from '@affectively/wasm-analytics-engine';

await init();

const processed = process_events(rawEvents);
const funnel = compute_funnel(events, ['signup', 'verify', 'purchase']);
const metrics = aggregate_metrics(events, ['pageviews', 'sessions']);
```

## License

Mozilla Public License 2.0

---

Made with ️ by [AFFECTIVELY](https://affectively.ai)

Last verified: 2026-12-09 · `https://img.shields.io/npm/v/@affectively/wasm-analytics-engine.svg` answered `200`.
