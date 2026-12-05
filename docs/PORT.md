# Port register: phase 1

Date: 2026-12-04. Status: STAGED; acceptance HOLD pending execution and independent review.

## Provenance and scope

- Source: `KirtusJ/pcp-os@fd42b4f0397e70f0843c48524ac9488fded702f2`.
- Core tree: `09bc970ba6baf623c8448a63de4462923ceb8a8a`. All core crate files, including its six integration test files, are copied unmodified.
- Published vector tree: `1262a395cc719615455084ae944bf0c533e448d9`. The generator is copied unmodified from the host into a separate hosted tool crate. The generator may write fixtures but holds no runtime authority.
- The original notice and Rust primacy policy are copied unmodified. Their original paths and wider-workspace references are historical. The destination does not adopt the upstream repository's entire contents or imply new license grants.
- The new root Cargo workspace retains upstream release overflow checking, panic behavior, package identity/version and original third-party lock versions/checksums. The lock file is a mechanically selected dependency subset of upstream; Cargo must accept it with `--locked` before this is treated as a verified build. New authored files: workspace manifest, reduced lock, tool manifest, documentation, CI, Git attributes and ignore file.
- Source blob IDs and paths are recorded in `upstream-blobs.json`. Git blob identity verifies bytes only, not safety or functionality.

## Interface and authority boundaries

| Boundary | Contract | Phase 1 evidence |
|---|---|---|
| Canonical value / R1 | deterministic parsing and serialization; malformed encodings refused | inherited source and tests |
| Ledger | append and verify hash chain; no claim of durable persistence or external authenticity | inherited vectors and tamper tests |
| Capability / authority | rights attenuation; identity supplied externally, never inferred from model output | inherited source and tests |
| Review machine / ACR guards | deterministic transition/guard checks; evidence provenance remains distinct from correctness | inherited source and tests |
| Task model | bounded task and recursive-work state | inherited source and tests |
| Host, kernel, remote worker | no adapter may widen Rust authority; real admission, identity, locks, persistence, process isolation and attempt-bound remote evidence require separate integration | NOT PORTED |

## Acceptance gate

1. Verify destination blob IDs against the source manifest, and review every authored delta.
2. Build from the reduced lock without dependency changes on pinned Rust 1.97.0.
3. Regenerate guard cases and require tracked vectors unchanged. Compare generated guard-case SHA-256 to the documented upstream baseline (if different, investigate instead of updating the baseline).
4. Run every inherited unit and integration test, including the generated guard-case regression, on Linux/macOS/Windows. Verify a bare-metal library target separately before claiming kernel suitability.
5. Record exact commit, toolchain, commands, output and platform. A green run is scoped to these checks, not independent proof or a complete OS.

Next stages: port the hosted adapter/CLI and package-manager crate with filesystem/identity/locking and cancellation contracts; isolate kernel/EFI behind separately tested interfaces; then review applications and networking, including attempt-bound remote workers. Preserve record compatibility; make name/schema changes separately with migration fixtures. No upstream writes, no live register migration, no merging this draft without review.
