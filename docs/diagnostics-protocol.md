# Agent Diagnostics Protocol (`battle.diag/v1`)

Human-readable compiler prose wastes LLM context windows and forces agents to regex-parse error messages. Every Battle CLI command (`check`, `test`, `verify`, `prove`) supports `--format=json`, emitting deterministic, self-contained JSON conforming to **`battle.diag/v1`**.

---

## 1. Envelope Schema

```json
{
  "schema": "battle.diag/v1",
  "tier": "check | test | verify | prove",
  "status": "passed | warn | failed",
  "diagnostics": [
    {
      "severity": "error | warning | info",
      "code": "E_CONTRACT_PRECONDITION",
      "message": "Call to `safe_slice` may violate precondition `len <= buf.len() - start`.",
      "span": {
        "file": "examples/safe_buffer.btl",
        "line": 42,
        "col": 21,
        "len": 28
      },
      "function": "read_magic",
      "callee": "safe_slice",
      "obligation": "len <= buf.len() - start",
      "counterexample": {
        "buf.len": 3,
        "start": 0,
        "len": 4
      },
      "trace": [],
      "context_slice": [
        "examples/safe_buffer.btl:4-11",
        "examples/safe_buffer.btl:34-44"
      ],
      "suggested_actions": [
        {
          "kind": "add_guard",
          "description": "Ensure `data.len() >= 4` before slicing.",
          "snippet": "if data.len() < 4 { fail TooShort; }"
        }
      ]
    }
  ],
  "stats": {
    "elapsed_ms": 18,
    "cache_hits": 14,
    "cache_misses": 1,
    "obligations_proven": 6,
    "obligations_failed": 1
  }
}
```

---

## 2. Field Contracts

| Field | Required | Purpose |
| :--- | :---: | :--- |
| `schema` | Yes | Fixed string `"battle.diag/v1"` for strict consumer versioning. |
| `tier` | Yes | Compiler tier that emitted the report (`check`, `test`, `verify`, `prove`). |
| `code` | Yes | Stable machine code (`E_OWN_*`, `E_EFFECT_*`, `E_CONTRACT_*`, `E_VERIFY_*`). |
| `span` | Yes | Primary byte-accurate source location. |
| `obligation` | Tier 2 | Normalized contract predicate that failed to discharge. |
| `counterexample` | When available | Concrete variable assignment falsifying the contract or property test. |
| `trace` | Tier 1 `verify` | Minimal sequence of state transitions leading to an invariant violation. |
| `context_slice` | Yes | Minimal list of `file:start-end` ranges an agent needs to read to fix the issue. |
| `suggested_actions` | Optional | Structured repair candidates (`add_guard`, `add_needs`, `add_provide`, `strengthen_invariant`). |

---

## 3. Agent Repair Loop

1. Run `battle check --format=json` after edits (`<200ms` warm).
2. Read *only* the line ranges listed in `context_slice`.
3. Apply the minimal patch resolving `E_*` codes.
4. Run `battle test --affected --format=json` and `battle verify --format=json`.
5. Run `battle prove --strict --format=json` before finalizing `#[verified]` modules.
