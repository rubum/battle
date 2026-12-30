<h1 align="center">
  <img src="assets/battle-icon.png" alt="Battle — Aegis Prism Logo" width="40" height="40" align="absmiddle" />&nbsp;&nbsp;Battle
</h1>

**Battle** is an AI-native, memory-safe systems programming language that unites the two defining ideas of late-2026 agent-first language design:

- **End-to-end formal verification** from [Anthropic's Rattle](https://github.com/anthropics/rattle) (`requires`/`ensures` contracts, formally specified MIR, machine-checked proof obligations, and a path to verified native machine code).
- **Sub-second agent feedback loops & pragmatic ergonomics** from [Anomaly/OpenCode's Blood](https://github.com/anomalyco/blood) (lifetime-free ownership inference, explicit `needs`/`fails`/`provide` effect boundaries, structured concurrency, property-based shrinking, finite model checking, and incremental checking).

> **Status:** Early Design / Pre-Phase 0 (`spec-v0.1`). Not yet ready for production use.

---

## Why Battle?

Rattle proves correctness down to executable bytes, but heavy dependent proofs stall rapid iteration and complicate everyday I/O software. Blood delivers ~0.2-second incremental checks and clean effect boundaries, but its ownership model and unaudited runtime still lack mathematical proofs down to emitted code.

**Battle turns effect boundaries into proof boundaries** and replaces all-or-nothing compilation with three progressive verification tiers backed by one content-addressed incremental compiler:

| Axis | Rattle | Blood | Battle |
| :--- | :--- | :--- | :--- |
| **Core Bet** | Mathematical certainty down to x86-64 bytes | Sub-second agent feedback & batteries-included stdlib | Fast iterative authoring with **progressive, machine-checked proofs** |
| **Memory Model** | Rust-like systems model + formal MIR | Ownership without explicit `'a` lifetimes | **Lifetime-free inferred ownership** lowered to formal MIR |
| **Side Effects** | Low-level Linux process model | Explicit `needs` / `fails` / `provide` capabilities | **Capability-typed effects** isolating pure provable cores from I/O shells |
| **Verification** | Mandatory `requires`/`ensures` + AnTT | Property shrinking + finite model checking (`verify`) | **3-tier lattice**: `check` → `test --verify` → `prove` |
| **Feedback Loop** | Slow full proof compilation | ~0.2s incremental check + affected-only tests | **Decoupled check vs. prove** with cached `.bcert` proof certificates |
| **Target Backends** | Self-hosted verified x86-64 backend | LLVM (native + Wasm) | **Dual backend**: Rust/LLVM dev & app shell + verified native kernel emitter |

---

## Language Preview

```rust
module buffer;

// Pure, formally provable kernel — zero `needs` effects permitted.
#[verified]
fn safe_slice(buf: &[u8], start: usize, len: usize) -> &[u8]
    requires start <= buf.len() && len <= buf.len() - start
    ensures  result.len() == len
{
    &buf[start..start + len]
}

// Effectful service shell — lifetime-free views, explicit capabilities.
fn read_magic(path: Str) -> u32
    needs Fs, Clock
    fails IoError, TooShort
    ensures result != 0
{
    let data = Fs::read(path)?;
    if data.len() < 4 { fail TooShort; }
    let head = safe_slice(&data, 0, 4);
    decode_u32_be(head)
}

test "read_magic rejects short file" {
    provide Fs = MemFs::with("a.bin", [0x01, 0x02]);
    assert_fails read_magic("a.bin") == TooShort;
}
```

---

## Progressive Verification Tiers

| Tier | Command | Latency Goal | What It Checks |
| :--- | :--- | :--- | :--- |
| **Tier 0** | `battle check` | `<200ms` (warm) | Syntax, types, lifetime-free ownership, `needs`/`fails` effect rows |
| **Tier 1** | `battle test --affected` / `battle verify` | Seconds | Unit tests with `provide` mocks, property shrinking, exhaustive `verify` model checks |
| **Tier 2** | `battle prove --strict` | Incremental (cached) | Discharges `requires`/`ensures`/`invariant`/`decreases` and emits `.bcert` proof certificates |

Every command supports `--format=json` emitting deterministic [`battle.diag/v1`](docs/diagnostics-protocol.md) diagnostics engineered for AI coding agents.

---

## Documentation

| Document | Description |
| :--- | :--- |
| [`docs/spec-v0.1.md`](docs/spec-v0.1.md) | Canonical language grammar, ownership provenance, effect rows, and contracts |
| [`docs/architecture.md`](docs/architecture.md) | Compiler pipeline, incremental query engine, formal MIR, and dual-backend design |
| [`docs/diagnostics-protocol.md`](docs/diagnostics-protocol.md) | Structured `battle.diag/v1` JSON protocol for AI coding agents |
| [`docs/proof-certificates.md`](docs/proof-certificates.md) | Content-addressed `.bcert` certificate format and bounds-check elision rules |
| [`docs/decisions/0001-design-synthesis.md`](docs/decisions/0001-design-synthesis.md) | ADR capturing the synthesis of Rattle and Blood |
| [`ROADMAP.md`](ROADMAP.md) | Phased delivery roadmap from Phase 0 (spec + vertical slice) to Phase 4 (verified native emitter) |
| [`AGENTS.md`](AGENTS.md) | Instructions and invariants for autonomous coding agents working in this repository |
| [`CONTRIBUTING.md`](CONTRIBUTING.md) | Contribution guidelines, compiler hygiene, and soundness testing standards |

---

## Reference Examples

- [`examples/safe_buffer.btl`](examples/safe_buffer.btl) — Pure `#[verified]` slice parser with contract preconditions, loop invariant, and termination measure.
- [`examples/circuit_breaker.btl`](examples/circuit_breaker.btl) — Finite state machine verified with an exhaustive `verify` model-check block.
- [`examples/kv_service.btl`](examples/kv_service.btl) — Effectful service with `needs`/`fails` boundaries and deterministic `provide` mock tests.

---

## License

Apache License 2.0 — see [`LICENSE`](LICENSE).
