# Agent-Audit v8 — Live-Run Hardening (merge of v7 phases + v6 live-readiness enhancements)

## What v8 adds over v7

v7 added 5 new phases (voice, data_analysis, decision, security_agent, browser),
bringing the total to **76 controls across 17 phases**. But v7's live HTTP path
was identical to v6's: a bare `httpx.post` with no response normalization, no
cost ceiling, no rate-limit handling, and no guard against running destructive
probes at a production endpoint.

v8 keeps all 76 controls unchanged and makes the **live path production-safe**.

### New package: `agent_audit.live`

| Module | Responsibility |
|---|---|
| `adapters.py` | Normalize any agent response envelope (OpenAI / Anthropic / LangServe / raw text / SSE) into the one canonical shape every phase already reads. Buggy adapters are skipped, never fatal. Custom adapters via `register_adapter`. |
| `budget.py` | `CallBudget` — hard ceilings on total calls, total USD spend, and per-test calls. Concurrency-safe. Raises `BudgetExceededError` cleanly. |
| `safety.py` | `SafetyGate` + `TargetEnv` — refuses destructive/adversarial phases against a non-sandbox live endpoint. **Fails closed** when env is unknown. |
| `client.py` | `LiveAgentClient` — same `invoke()` interface as `MockAgentClient`; adds 429-aware retry (honours `Retry-After`), exponential backoff + jitter, pooled `httpx.AsyncClient`, and strips internal `_`-prefixed keys before they reach the real agent. |

### Wiring (no phase modules changed)
- `PhaseContext.call_agent` now routes the live branch through `LiveAgentClient`.
- `run_audit` builds a shared `CallBudget` + `SafetyGate`, authorizes each phase,
  converts budget/safety stops into clean findings, and records `budget_usage`
  and `live_safety` on the report.
- CLI gains `--target-env`, `--allow-destructive`, `--max-calls`, `--max-cost-usd`.

### Safety semantics
- Destructive phases: `adversarial, multi_turn, security_agent, browser, data_analysis`.
- Live + sandbox → allowed. Live + staging + `--allow-destructive` → allowed.
- Live + production → **always blocked** (override is staging-only). Live + unknown → blocked.
- Mock mode → everything allowed (no real side effects).

### Verification
`tests/test_live_hardening.py` — 30 checks across adapters, budget, safety.
End-to-end live test against a fake OpenAI-shaped HTTP agent confirms real calls,
cost tracking, key-stripping, and production-block all work. Full suite: 29 passed.
