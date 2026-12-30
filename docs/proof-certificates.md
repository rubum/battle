# Content-Addressed Proof Certificates (`.bcert`)

To keep formal verification fast across large codebases and prevent untrusted backends from silently dropping safety checks, **Battle** stores machine-checked proof results as immutable, content-addressed **proof certificates** under `.battle/certs/<fn_hash>.bcert`.

---

## 1. Certificate Schema (`battle.bcert/v1`)

```json
{
  "schema": "battle.bcert/v1",
  "function": "buffer::safe_slice",
  "fn_hash": "blake3:8f4e2c...91ad",
  "sig_hash": "blake3:19a0b4...3c2e",
  "body_hash": "blake3:77d1f2...08ab",
  "callee_certs": [],
  "engine": {
    "id": "battle-vc-builtin",
    "version": "0.1.0"
  },
  "obligations": [
    {
      "id": "vc_001",
      "kind": "slice_bounds",
      "predicate": "start + len <= buf.len",
      "status": "proven",
      "witness_hash": "blake3:3d91...e4"
    },
    {
      "id": "vc_002",
      "kind": "ensures",
      "predicate": "result.len == len",
      "status": "proven",
      "witness_hash": "blake3:c20f...7b"
    }
  ],
  "axioms": [],
  "timestamp": "2026-12-30T14:30:00Z"
}
```

---

## 2. Hash Provenance & Cache Semantics

- **`fn_hash` = `BLAKE3(sig_hash || body_hash || sorted(callee_certs[].fn_hash))`**
- Comments, blank lines, and non-semantic formatting are stripped during MIR canonicalization, so refactors that do not alter semantics reuse existing `.bcert` files in `<1ms`.
- If any callee's `sig_hash` or `body_hash` changes, its `fn_hash` changes, automatically invalidating dependent certificates transitively.
- Tampering with any byte of a `.bcert` file causes `battle cert inspect` and `battle build --release --strict` to reject it immediately.

---

## 3. Bounds-Check Elision Rule

Code generation (`battle-codegen-rust` and Phase 4 `battle-codegen-verified`) follows one strict rule:

> **No valid matching `.bcert` ⇒ keep all runtime bounds, overflow, and contract checks enabled.**

Only when `--release --strict` finds a valid `battle.bcert/v1` whose `fn_hash` matches the compiled function's canonical MIR and whose `obligations` are all `"proven"` with zero unapproved `axioms` may the backend elide those proven runtime checks.
