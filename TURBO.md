# Turbo upgrade (fork of RattleSolana/rattlec)

Upstream: https://github.com/RattleSolana/rattlec @ `109dccc01e11351735b1d96b33fba8f4c6960118`, Apache-2.0. All upstream credit and license retained.

## What changed
1. **Release profile** (`Cargo.toml`): `opt-level=3`, fat LTO, `codegen-units=1`, `strip="symbols"`. The workspace previously had no `[profile.release]`.
2. **Parallel `rattlec fmt --check`** (`compiler/src/main.rs`): read-only check mode fans out across CPU cores with `std::thread::scope`, reporting unformatted files in original order. Write mode is unchanged and stays sequential. Error messages and exit codes are unchanged.

## Measured (VM: 4 cores, 7.8 GiB RAM; median of 5 runs)
| Workload | Before | After |
|---|---|---|
| `fmt --check` on 2,000 copies of `examples/bonding_curve.rt` | 2.193 s / 2.084 s (two sessions) | 1.205 s / 1.017 s (**~1.9x**) |
| Compile all 10 `examples/*.rt` (200 compiles, process-per-file) | 24.34 ms/compile | 24.24 ms/compile (no measurable change — process spawn dominates) |
| Release binary size | 2,397,536 bytes | 1,754,952 bytes (**-27%**) |
| Release build time | 30.9 s | 49.2 s (fat LTO cost, paid once) |

## Correctness
- All 10 example programs compile to **byte-identical `.so` output** (SHA-256 compared before/after, 10/10).
- Test suite: **75 passed / 0 failed** before and after (`cargo test --release --locked`).
- Compiler, optimizer, codegen, ELF writer and verification logic are untouched; no proof or output semantics changed.

## Reproduce
```sh
cargo build --release --locked
cargo test --release --locked
for f in examples/*.rt; do ./target/release/rattlec build "$f" -o "/tmp/$(basename $f .rt).so"; done
./target/release/rattlec fmt --check examples/*.rt
```

## CI

GitHub Actions is enabled on this fork (2026-12-21). CI runs on every push to `main`.
