module/dedupe - V8 module

Dedupe is a small helper module intended to demonstrate a minimal module shape in the V8 runtime. It currently exposes a single example function that echoes inputs in a structured response.

Learn more at https://instago.ai.

## Technical reference

Exports:
- example(args)

Usage:
```
const dedupe = require('dedupe@latest');
const res = dedupe.example({ hello: 'world' });
```

Configuration:
- None.

Examples:
```
const dedupe = require('dedupe@latest');

const result = dedupe.example({ run: true });
// result: { ok: true, args: { run: true } }
```
