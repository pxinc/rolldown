## Cursor Cloud specific instructions

### Overview

Rolldown is a JavaScript/TypeScript bundler written in Rust with a Rollup-compatible API. The core engine is Rust (34 crates under `crates/`), exposed to Node.js via napi-rs. The main npm package is at `packages/rolldown/`.

### Key commands

All development commands are in the `justfile`. Run `just` for the full list. Key ones:

- **Build**: `just build native debug` (compiles Rust + builds JS package)
- **Test**: `just test` (Rust + Node), `just test-rust`, `just test-node`
- **Lint**: `just lint` (Rust + Node + repo), `just lint-rust`, `just lint-node`
- **Format**: `just fmt`
- **Full CI check**: `just roll`
- **Run CLI**: `just run` or `pnpm rolldown`

### Non-obvious caveats

- The Node.js test suite at `packages/rolldown/tests/src/utils.ts` has a path assertion (line 55-60) that expects the repo root directory to be named `rolldown`. In the cloud VM the repo is at `/workspace`, so 3 vitest suites (fixture.test.ts, watch/watch.test.ts, and one more) fail with a path mismatch. This is an environment limitation, not a code bug. The 13 individual test cases within passing suites all succeed.
- The `integration_practical` Rust tests (threejs, rome_ts, threejs10x) require benchmark input data. Run `just setup-bench` (or `node ./scripts/misc/setup-benchmark-input/index.js`) first. These are set up by `just setup` but not by the update script.
- After `pnpm install`, you must run `just build native debug` before running Node.js tests or the CLI, since the native binding `.node` file needs to be compiled from Rust.
- `corepack enable` must be run before `pnpm` commands to ensure the correct pnpm version (9.12.3) is used.
- Git submodule (`rollup/`) is needed for rollup compatibility tests: `git submodule update --init`.
