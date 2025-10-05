# CPI in Solana (Monorepo)

This repo contains:
- `programs/double`: a Solana program that initializes a 4-byte counter to 1, then doubles it on subsequent invocations.
- `programs/cpi`: a Solana program that performs a CPI into the `double` program.
- `client`: Bun + LiteSVM tests that load the compiled `.so` artifacts and validate behavior locally.

## Layout
- programs/
  - double/
    - src/lib.rs
    - Cargo.toml
  - cpi/
    - src/lib.rs
    - Cargo.toml
- client/
  - cpi.test.ts
  - double.test.ts
  - package.json
- Cargo.toml (workspace)
- target/deploy/
  - double.so
  - cpi.so

## Prerequisites
- Bun v1+ (`bun --version`)
- Node not required (Bun handles runtime + test runner)
- You can either:
  - Build `.so` locally with Solana CLI, OR
  - Drop prebuilt `.so` files into `target/deploy/` (as checked in this repo).

## Build (optional)
If you want to build locally:
- Install Solana CLI 1.18.x and ensure Solana toolchain `cargo build-sbf` or `cargo build-bpf` is available on PATH.
- From repo root:
```bash
cargo build-sbf || cargo build-bpf
```
Artifacts are placed in `target/deploy/double.so` and `target/deploy/cpi.so`.

## Run tests
The tests load the programs from `../target/deploy`.
```bash
cd client
bun install
bun test
```

## Notes
- `.gitignore` excludes `client/node_modules`, `client/*.so`, `**/target/`, `.DS_Store`.
- CPI `invoke` follows the repo’s current implementation.