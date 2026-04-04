# napi-ffi

Maintained fork of the node-ffi-napi ecosystem for Node.js N-API FFI bindings.

## Getting Started

```sh
npm install @napi-ffi/ffi-napi @napi-ffi/ref-napi
```

Call a native function:

```js
const ffi = require('@napi-ffi/ffi-napi');
const ref = require('@napi-ffi/ref-napi');

const libm = ffi.Library('libm', {
  ceil: [ 'double', [ 'double' ] ]
});

console.log(libm.ceil(1.5)); // 2
```

## Migrating from `ffi-napi` / `node-ffi-napi`

Add the `@napi-ffi/` scope to your package names:

| Old | New |
|-----|-----|
| `ffi-napi` | `@napi-ffi/ffi-napi` |
| `ref-napi` | `@napi-ffi/ref-napi` |
| `ref-array-di` | `@napi-ffi/ref-array-di` |
| `ref-struct-di` | `@napi-ffi/ref-struct-di` |
| `ref-union-di` | `@napi-ffi/ref-union-di` |
| `weak-napi` | `@napi-ffi/weak-napi` |

No API changes, drop-in replacements.

## Packages

| Package | CI | npm | Issues |
|---------|-----|-----|--------|
| [@napi-ffi/ffi-napi](https://github.com/napi-ffi/node-ffi-napi) | [![CI](https://github.com/napi-ffi/node-ffi-napi/actions/workflows/ci.yml/badge.svg)](https://github.com/napi-ffi/node-ffi-napi/actions/workflows/ci.yml) | [![npm](https://img.shields.io/npm/v/@napi-ffi/ffi-napi.svg)](https://npmjs.org/package/@napi-ffi/ffi-napi) | [![Issues](https://img.shields.io/github/issues/napi-ffi/node-ffi-napi.svg)](https://github.com/napi-ffi/node-ffi-napi/issues) |
| [@napi-ffi/ref-napi](https://github.com/napi-ffi/ref-napi) | [![CI](https://github.com/napi-ffi/ref-napi/actions/workflows/ci.yml/badge.svg)](https://github.com/napi-ffi/ref-napi/actions/workflows/ci.yml) | [![npm](https://img.shields.io/npm/v/@napi-ffi/ref-napi.svg)](https://npmjs.org/package/@napi-ffi/ref-napi) | [![Issues](https://img.shields.io/github/issues/napi-ffi/ref-napi.svg)](https://github.com/napi-ffi/ref-napi/issues) |
| [@napi-ffi/ref-array-di](https://github.com/napi-ffi/ref-array-di) | [![CI](https://github.com/napi-ffi/ref-array-di/actions/workflows/ci.yml/badge.svg)](https://github.com/napi-ffi/ref-array-di/actions/workflows/ci.yml) | [![npm](https://img.shields.io/npm/v/@napi-ffi/ref-array-di.svg)](https://npmjs.org/package/@napi-ffi/ref-array-di) | [![Issues](https://img.shields.io/github/issues/napi-ffi/ref-array-di.svg)](https://github.com/napi-ffi/ref-array-di/issues) |
| [@napi-ffi/ref-struct-di](https://github.com/napi-ffi/ref-struct-di) | [![CI](https://github.com/napi-ffi/ref-struct-di/actions/workflows/ci.yml/badge.svg)](https://github.com/napi-ffi/ref-struct-di/actions/workflows/ci.yml) | [![npm](https://img.shields.io/npm/v/@napi-ffi/ref-struct-di.svg)](https://npmjs.org/package/@napi-ffi/ref-struct-di) | [![Issues](https://img.shields.io/github/issues/napi-ffi/ref-struct-di.svg)](https://github.com/napi-ffi/ref-struct-di/issues) |
| [@napi-ffi/ref-union-di](https://github.com/napi-ffi/ref-union-di) | [![CI](https://github.com/napi-ffi/ref-union-di/actions/workflows/ci.yml/badge.svg)](https://github.com/napi-ffi/ref-union-di/actions/workflows/ci.yml) | [![npm](https://img.shields.io/npm/v/@napi-ffi/ref-union-di.svg)](https://npmjs.org/package/@napi-ffi/ref-union-di) | [![Issues](https://img.shields.io/github/issues/napi-ffi/ref-union-di.svg)](https://github.com/napi-ffi/ref-union-di/issues) |
| [@napi-ffi/weak-napi](https://github.com/napi-ffi/weak-napi) | [![CI](https://github.com/napi-ffi/weak-napi/actions/workflows/ci.yml/badge.svg)](https://github.com/napi-ffi/weak-napi/actions/workflows/ci.yml) | [![npm](https://img.shields.io/npm/v/@napi-ffi/weak-napi.svg)](https://npmjs.org/package/@napi-ffi/weak-napi) | [![Issues](https://img.shields.io/github/issues/napi-ffi/weak-napi.svg)](https://github.com/napi-ffi/weak-napi/issues) |
| [@napi-ffi/setimmediate-napi](https://github.com/napi-ffi/setimmediate-napi) | [![CI](https://github.com/napi-ffi/setimmediate-napi/actions/workflows/ci.yml/badge.svg)](https://github.com/napi-ffi/setimmediate-napi/actions/workflows/ci.yml) | [![npm](https://img.shields.io/npm/v/@napi-ffi/setimmediate-napi.svg)](https://npmjs.org/package/@napi-ffi/setimmediate-napi) | [![Issues](https://img.shields.io/github/issues/napi-ffi/setimmediate-napi.svg)](https://github.com/napi-ffi/setimmediate-napi/issues) |
| [@napi-ffi/get-uv-event-loop-napi-h](https://github.com/napi-ffi/get-uv-event-loop-napi-h) | [![CI](https://github.com/napi-ffi/get-uv-event-loop-napi-h/actions/workflows/ci.yml/badge.svg)](https://github.com/napi-ffi/get-uv-event-loop-napi-h/actions/workflows/ci.yml) | [![npm](https://img.shields.io/npm/v/@napi-ffi/get-uv-event-loop-napi-h.svg)](https://npmjs.org/package/@napi-ffi/get-uv-event-loop-napi-h) | [![Issues](https://img.shields.io/github/issues/napi-ffi/get-uv-event-loop-napi-h.svg)](https://github.com/napi-ffi/get-uv-event-loop-napi-h/issues) |
| [@napi-ffi/get-symbol-from-current-process-h](https://github.com/napi-ffi/get-symbol-from-current-process-h) | [![CI](https://github.com/napi-ffi/get-symbol-from-current-process-h/actions/workflows/ci.yml/badge.svg)](https://github.com/napi-ffi/get-symbol-from-current-process-h/actions/workflows/ci.yml) | [![npm](https://img.shields.io/npm/v/@napi-ffi/get-symbol-from-current-process-h.svg)](https://npmjs.org/package/@napi-ffi/get-symbol-from-current-process-h) | [![Issues](https://img.shields.io/github/issues/napi-ffi/get-symbol-from-current-process-h.svg)](https://github.com/napi-ffi/get-symbol-from-current-process-h/issues) |

## Testing

All packages are tested across multiple platforms and Node.js versions:

- **Operating Systems**: Ubuntu, macOS (x64 & AArch), Windows (x86_64, MinGW/MSYS2)
- **Node.js Versions**: 20.x, 22.x, 24.x

## About

This organization maintains and modernizes the node-ffi-napi ecosystem while preserving the original APIs and maintaining compatibility. All packages are published under the `@napi-ffi` scope on npm.

Originally authored by [Anna Henningsen](https://github.com/addaleax) and contributors from the [node-ffi-napi](https://github.com/node-ffi-napi) project.
