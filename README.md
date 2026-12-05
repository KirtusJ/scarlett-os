# Scarlett OS

**Development staging | Phase 1: Rust integrity core**

Scarlett OS is the successor development repository for PCP OS. Rust remains the reference implementation for integrity, authority and security-relevant behavior.

The initial port imports the original `pcpos-core` library, its tests and reference vectors, and the hosted fixture generator from [PCP OS at `fd42b4f0397e`](https://github.com/KirtusJ/pcp-os/tree/fd42b4f0397e70f0843c48524ac9488fded702f2). Crate names, record identifiers and behavior are deliberately retained during this evidence-preserving migration. The package version is inherited from upstream, not a Scarlett OS release number.

The core is `no_std`, uses allocation, forbids unsafe code in its own source, and relies on SHA-256 through `sha2`. It contains the record model, hash-chained ledger, capability model, authority policy, review guards, state machines and task model. It does not itself authenticate identities, enforce host process isolation, provide durable storage, or boot hardware.

## Reproduce the validation gate

Use Rust 1.97.0 (the pinned upstream host CI toolchain), Cargo and Git, from the repository root.

```sh
cargo +1.97.0 build --locked --release --workspace
cargo +1.97.0 run --locked --release --bin pcpos-vectors -- vectors
git diff --exit-code -- vectors
cargo +1.97.0 test --locked --release --workspace
```

The generator writes a local ignored `vectors/guard_cases.jsonl`. A difference in any tracked vector is a failed gate, not a reason to update the baseline. The generated guard cases are same-implementation regression checks; their agreement alone does not establish correctness or independent verification. See [port register](docs/PORT.md) and [source provenance](docs/upstream-blobs.json).

## Scope boundary

The hosted executor/CLI/MCP bridge, package manager, kernel/EFI boot, networking, GUI, model runtime, Store and applications remain outside this import. No binary or build artifact is shipped. No claim of release readiness, bootability, or validated security is made.

Copyright © 2026 Kirtus Justus. Proprietary; all rights reserved. Third-party components retain their own licenses. The original upstream [notice](NOTICE.md) is preserved; references in it to unported files are historical.
