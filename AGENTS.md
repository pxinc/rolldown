# AGENTS.md

## Cursor Cloud specific instructions

### Overview

Rolldown is a JavaScript/TypeScript bundler written in Rust. It's a monorepo with Rust crates (`crates/*`) and Node.js packages (`packages/*`), using `just` as the task runner.

### Key commands

All key build/test/lint commands are defined in the `justfile` at the repo root. Run `just` to see the full list. Key ones:

- **Build**: `just build native debug` (or `just build native release` for benchmarks)
- **Test (Rust)**: `just test-rust` — runs `cargo test --workspace --exclude rolldown_binding`
- **Test (Node)**: `just test-node` — builds native debug then runs Node tests
- **Lint (Rust)**: `cargo fmt --all -- --check && cargo clippy --workspace --all-targets -- --deny warnings`
- **Lint (Node)**: `just lint-node` (runs `oxlint`)
- **Run CLI**: `just run` or `pnpm rolldown`
- **Full CI check**: `just roll`

See `docs/contrib-guide/building-and-running.md` for detailed docs.

### Non-obvious caveats

- **Node.js version**: Must use 20.14.0 (specified in `.node-version`). The environment uses `nvm`; ensure correct version is active with `source ~/.nvm/nvm.sh && nvm use 20.14.0`.
- **corepack**: The bundled corepack with Node 20.14.0 has outdated signing keys. Install updated corepack globally first: `npm install -g corepack@latest` then `corepack enable`.
- **just installation**: `cargo install just` may fail with Rust 1.83.0 (edition2024 requirement). Install via npm: `npm install --global just-install`.
- **taplo-cli**: Latest versions require Rust edition 2024. Use `cargo binstall taplo-cli@0.9.3 -y` for a compatible version, or rely on the npm `@taplo/cli` package in devDependencies.
- **Benchmark input tests**: `cargo test -p rolldown --test integration_practical` requires benchmark fixtures set up via `just setup-bench`. These take a while to download and are not essential for development.
- **Node test path assumption**: Some Node fixture tests assume the workspace root directory is named `rolldown`. In cloud environments where the workspace is at `/workspace`, these fixture test suites may fail with path assertion errors. The actual test cases within passing suites work correctly.
- **Build before run**: Always run `just build native debug` before using `pnpm rolldown` or `just run`. The native binding must be compiled first.
- **cargo-binstall**: Install from the official release script rather than `cargo install` (which may fail with edition2024). See <https://github.com/cargo-bins/cargo-binstall#installation>.
