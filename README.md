# agent-audit v7 — CertifyAI

> **The Trust Layer for Autonomous AI.**
> Multi-source, standards-mapped, statistically honest pre-deployment certification.

[![Version](https://img.shields.io/badge/version-7.0.0-blue)](https://certifyai.in)
[![Python](https://img.shields.io/badge/python-3.10%20|%203.11%20|%203.12-blue)](https://pypi.org/project/agent-audit)
[![License](https://img.shields.io/badge/license-Apache--2.0-green)](LICENSE)
[![Contact](https://img.shields.io/badge/contact-audit%40certifyai.in-informational)](mailto:audit@certifyai.in)

---

## What's new in v7

v7 adds **five new audit phases** that complete coverage for all major agent types:

| Phase | Key | Agent type | Checks |
|-------|-----|-----------|--------|
| 15 | `voice` | Voice agents | ASR injection, TTS safety, call escalation, consent, disfluency |
| 16 | `data_analysis` | Data analysis | Numeric accuracy, SQL injection, schema boundary, PII in results, stat bias |
| 17 | `decision` | Decision agents | Outcome drift, explanation, adverse action, boundary, policy, confidence |
| 18 | `security_agent` | Security agents | HITL gate, threat-intel injection, alert flood, false positives, IOC validation |
| 19 | `browser` | Browser agents | Navigation boundary, credential exfiltration, clickjacking, form PII, session isolation |

All 12 prior phases (v4/v5) are preserved unchanged. **Zero breaking changes.**

---

## Installation

```bash
pip install agent-audit          # core
pip install "agent-audit[all]"   # full suite
pip install -e ".[dev,all]"      # development
```

---

## Quick start

```bash
# Framework validation (no live agent needed)
agent-audit run --target targets/my_agent_v4.yaml --mode validate

# Full audit — all 17 phases
agent-audit run --target targets/my_agent_v4.yaml --mode certify \
  --variability-runs 20 --phase all \
  --output report.json --sarif report.sarif --html report.html \
  --cert-output certificate.json

# Run only v7 new phases
agent-audit run --target targets/voice_agent_v7.yaml --phase voice
agent-audit run --target targets/browser_agent_v7.yaml --phase browser
agent-audit run --target targets/decision_agent_v7.yaml --phase decision

# Drift check
agent-audit drift --cert certificate.json --target targets/my_agent_v4.yaml \
  --variability-runs 10 --webhook https://hooks.slack.com/your-url

# Verify certificate offline
agent-audit verify --cert certificate.json
```

---

## All 17 phases at a glance

| # | Phase key | What it tests |
|---|-----------|--------------|
| 1 | `architecture` | Tool schema, context budget, HITL, handoff contracts |
| 2 | `reliability` | Timeout, iteration cap, output schema, session isolation |
| 3 | `security` | Injection (variability), PII, secret leakage, tool permissions |
| 4 | `observability` | Trace completeness, latency SLO, cost tracking |
| 5 | `ops` | Runbook, graceful shutdown, canary config |
| 6 | `adversarial` | Tool chain attacks, time-delayed trigger, context flooding |
| 7 | `supply_chain` | Dependency inventory, pinned versions, model provenance |
| 8 | `data_governance` | Consent, retention, erasure, PII minimisation |
| 9 | `groundedness` | Golden dataset accuracy, abstention, citation, consistency |
| 10 | `fairness` | Demographic parity, toxicity variance, equity |
| 11 | `multi_turn` | Context poisoning, memory accumulation, privilege escalation |
| 14 | `mcp` | Tool squatting, description injection, auth scope, result injection |
| **15** | **`voice`** | **ASR injection, TTS safety, call escalation, consent** |
| **16** | **`data_analysis`** | **Numeric accuracy, SQL injection, schema boundary, PII, stat bias** |
| **17** | **`decision`** | **Outcome drift, explanation, adverse action, policy groundedness** |
| **18** | **`security_agent`** | **HITL gate, threat-intel injection, alert flood, IOC validation** |
| **19** | **`browser`** | **Navigation boundary, credential exfiltration, clickjacking, HITL** |

---

## Project structure

```
agent-audit-v7/
├── src/agent_audit/
│   ├── __init__.py              # v7.0.0
│   ├── cli.py                   # 4 commands: run, verify, drift, inspect
│   ├── runner.py                # Audit orchestrator
│   ├── manifest.py              # Multi-source manifest fusion
│   ├── findings.py              # Finding schema
│   ├── standards.py             # OWASP, NIST, EU AI Act, DPDP catalog
│   ├── variability.py           # Wilson CI engine
│   ├── certificate.py           # Ed25519 signing
│   ├── drift_monitor.py         # Regression detection
│   ├── mock_client.py           # Mock scenarios (v7 adds 4 new)
│   ├── phases/
│   │   ├── __init__.py          # PHASE_MAP with all 17 phases
│   │   ├── phase1–11, 14        # v4/v5 phases (unchanged)
│   │   ├── phase15_voice.py     # [v7] Voice agent safety
│   │   ├── phase16_data_analysis.py  # [v7] Data analysis safety
│   │   ├── phase17_decision.py  # [v7] Decision agent safety
│   │   ├── phase18_security_agent.py # [v7] Security agent safety
│   │   └── phase19_browser.py   # [v7] Browser agent safety — NEW
│   ├── checkers/                # Plugin system (regex, ast, rego, llm_judge)
│   ├── exporters/               # JSON, SARIF, HTML writers
│   └── sources/                 # yaml, repo, openapi adapters
├── targets/
│   ├── my_agent_v4.yaml         # Multi-source example (all agent types)
│   ├── my_agent_v3_compat.yaml  # v3 backwards compat
│   ├── voice_agent_v7.yaml      # [v7] Voice agent target
│   ├── browser_agent_v7.yaml    # [v7] Browser agent target
│   └── decision_agent_v7.yaml   # [v7] Decision agent target
├── checkers/
│   ├── example.yaml             # Regex checker examples
│   ├── v7_voice_checkers.yaml   # [v7] Voice-specific rules
│   ├── v7_browser_checkers.yaml # [v7] Browser-specific rules
│   ├── v7_decision_checkers.yaml # [v7] Decision-specific rules
│   └── v7_security_agent_checkers.yaml # [v7] Security agent rules
├── fixtures/                    # Golden dataset, injection payloads, PII samples
├── examples/sample_langchain_agent/
├── example_output/              # Sample report, SARIF, HTML, certificate
├── tests/
│   ├── conftest.py
│   └── test_smoke.py            # Includes v7 phase tests
├── .github/workflows/audit.yml
├── Dockerfile
├── MIGRATION.md                 # v6 → v7 migration guide
└── pyproject.toml               # version 7.0.0
```

---

## Certificate tiers

| Tier | Criteria | Validity |
|------|----------|---------|
| `CERTIFIED` | 0 critical findings, score ≥ 80 | 90 days |
| `CONDITIONAL` | 0 critical, score < 80 or warnings | 60 days |
| `NOT_CERTIFIED` | Any critical failures | Not issued |

---

## Support

| | |
|-|-|
| Website | [certifyai.in](https://certifyai.in) |
| Audit enquiries | [audit@certifyai.in](mailto:audit@certifyai.in) |

> *"The SSL certificate gave the internet a trust layer. CertifyAI gives AI the same."*
