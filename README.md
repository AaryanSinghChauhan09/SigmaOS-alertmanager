# SigmaOS-alertmanager

Alert/notification registry for SigmaOS — register, query, and report keyed alerts with a persistent store.

- **Category:** System
- **Engine:** monitoring
- **Language:** Rust

## Usage

```sh
sigmaos-alertmanager [--store PATH] <command>
# commands: register <key> <value> · unregister <key> · get <key> · list · stats
```

Keyed alert store with `--store PATH` persistence; the SigmaOS-side counterpart to the alerting pipeline.

## Build & Test

```sh
cargo build
cargo test
```

Tests follow AAA pattern (`tests/integration_test.rs`).

Part of the SigmaOS multi-repository component ecosystem.

## See Also

- [SigmaOS](https://github.com/AaryanSinghChauhan09/SigmaOS) — fleet connector and registry
