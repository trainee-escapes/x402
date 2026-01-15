# x402 API reference

This document describes the main exports provided by `x402` and recommended usage patterns.

> Note: Names below are written as “public API placeholders” to document intent. If an export name differs in your codebase, adjust the headings to match the actual export names.

## Core exports

### `createClient(options)`
Creates an x402 client instance.

**Common options**
- `endpoint` (string): base URL or service endpoint
- `timeoutMs` (number): request timeout
- `headers` (record): additional headers

**Example**
```ts
import { createClient } from "x402";

const client = createClient({
  endpoint: "http://localhost:3000",
  timeoutMs: 10_000,
});
