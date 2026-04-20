# Boss Brain v4.0 — Phase 1 Scaffolding

Phase 1 implements the typed signal contract, FastAPI ingress, deterministic idempotency, append-only NDJSON ledger, paper executor, and kill-switch plumbing described in the unified architecture treaty.

## Included files

- `schemas/signals.py` — signal, envelope, verdict, and ledger models
- `schemas/killswitch.py` — typed kill-switch state
- `ingress/app.py` — FastAPI ingress, auth, idempotency, kill-switch, health, metrics
- `router/tier_router.py` — FAST/WARM/DELIBERATE routing logic
- `executors/base.py` and `executors/paper.py` — executor contract and paper executor
- `ledger/ndjson.py` — append-only daily-rotated NDJSON ledger
- `killswitch/watcher.py` — HALT watcher and action gating helper
- `tests/test_ingress.py` — async ingress coverage
- `scripts/bootstrap.sh` — local bootstrap helper

## Architecture reference

Treaty source: `../boss_brain_unified/00_UNIFIED_ARCHITECTURE.md`

Core sections used here:
- Section 5 — nine non-negotiables
- Section 9 — 20 cron inventory
- Section 11 — signal schema
- Section 12 — Phase 1 rollout criteria

## Quick start

```bash
cd /home/user/workspace/boss_brain_v4
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
uvicorn ingress.app:app --host 0.0.0.0 --port 8000
```

## Environment variables

- `BB_SIGNAL_SECRET` — POST auth secret. Default: `schwab2026ceo`
- `BB_REDIS_URL` — Redis connection URL. Default: `redis://localhost:6379/0`
- `BB_LEDGER_PATH` — ledger base file. Default: `/Users/roman/Documents/New project/central_brain/ledger/events.ndjson`
- `BB_HALT_FILE` — HALT sentinel path. Default: `/Users/roman/Documents/New project/central_brain/HALT`
- `BB_GIT_SHA` — health endpoint build identifier. Default: `dev`
- `BB_KNOWN_STRATEGIES_FILE` — YAML file for strategy catalog. Default: `router/known_strategies.yaml`
- `BB_PRICE_OVERRIDES` — comma-separated instrument prices for notional checks, for example `SPY=520,BTC-USD=68000`
- `BB_MAX_CROSS_LANE_EXPOSURE_USD` — DELIBERATE threshold for aggregate exposure. Default: `25000`

## Endpoints

- `POST /central-brain/{lane}/propose`
- `POST /central-brain/{lane}/verdict`
- `GET /healthz`
- `GET /metrics`

Both POST endpoints require `X-BB-Signal-Secret`.

## Tests

```bash
cd /home/user/workspace/boss_brain_v4
pytest -q
```

## DELIBERATE tier — Claude Opus judgment executor

The DELIBERATE tier is the third and slowest tier in the Treaty of Three:

| Tier | Reviewer | p95 latency | Traffic share |
|------|----------|-------------|---------------|
| FAST | Codex rules | <200 ms | ~90% |
| WARM | Boss Brain heuristics | <2 s | ~8% |
| **DELIBERATE** | **Claude Opus** | **<8 s** | **~2%** |

### Files

- `executors/deliberate.py` — `DeliberateExecutor` class
- `executors/llm_clients.py` — `LLMClient` Protocol, `FakeLLMClient`, `ClaudeOpusClient` stub
- `tests/test_deliberate_executor.py` — 11 pytest tests

### Wiring the executor

```python
from executors.deliberate import DeliberateExecutor
from executors.llm_clients import ClaudeOpusClient   # or FakeLLMClient for tests
from ledger.ndjson import NDJSONLedger
from router.tier_router import TierRouter

ledger = NDJSONLedger()
executor = DeliberateExecutor(
    ledger=ledger,
    llm_client=ClaudeOpusClient(),  # reads ANTHROPIC_API_KEY from env
    timeout_s=8.0,                  # Treaty p95 budget
)
router = TierRouter(deliberate_executor=executor)
```

### Timeout semantics

The executor wraps the LLM call in `asyncio.wait_for(timeout=timeout_s)`.
If the LLM does not respond within `timeout_s` (default 8 s), the call is
cancelled and the executor returns:

```json
{
  "decision": "DENY",
  "reasoning": "DELIBERATE_TIMEOUT: LLM did not respond within 8.0s. Silence is denial per Treaty Non-Negotiable #7.",
  "veto_rules_invoked": ["DELIBERATE_TIMEOUT_NN7"]
}
```

This implements Treaty Non-Negotiable #7: **silence is denial**. A timeout
is never treated as an implicit approval.

The timeout is configurable via the `BB_DELIBERATE_TIMEOUT_S` environment
variable or the `timeout_s` constructor argument.

### LLM client injection pattern

`DeliberateExecutor` accepts any object that satisfies the `LLMClient`
Protocol defined in `executors/llm_clients.py`:

```python
class LLMClient(Protocol):
    async def complete(
        self,
        signal: Signal,
        envelope: FreshContextEnvelope,
        policy_context: dict[str, Any],
    ) -> LLMResponse: ...
```

Three implementations are provided:

| Class | Purpose |
|-------|---------|
| `FakeLLMClient(preset="allow"|"deny"|"defer"|"timeout")` | Deterministic test double — no network calls |
| `ClaudeOpusClient` | Phase-1 stub — raises `NotImplementedError` until Phase 2 wires the Anthropic SDK |
| *(your own)* | Any class with `async def complete(...)` satisfies the Protocol |

To use a fake in tests:

```python
executor = DeliberateExecutor(
    ledger=ledger,
    llm_client=FakeLLMClient(preset="allow"),
)
```

### Treaty constraints enforced

| Constraint | Where | Behaviour |
|------------|-------|----------|
| NN #3: T3 evidence + risk_budget > $1000 | Veto preflight in `judge()` | DENY before LLM is called |
| NN #7: Silence is denial | `asyncio.wait_for` timeout | DENY with `DELIBERATE_TIMEOUT_NN7` |
| Schema violation in LLM response | `_parse_llm_response()` | Defaults to DENY |
| LLM unreachable / error | Exception handler in `judge()` | DENY with `LLM_CLIENT_ERROR` |

### Ledger audit trail

Every `judge()` call writes a `DELIBERATE_VERDICT` entry to the append-only
NDJSON ledger. The payload includes:

- `decision`, `reasoning`, `evidence_tier_required`, `capital_cap`
- `veto_rules_invoked` — list of rule IDs that fired
- `latency_ms` — wall-clock time for the full judge() cycle
- `verdict_source` — `llm_verdict` | `veto_preflight` | `timeout` | `llm_error`
- `signal` and `envelope` summaries for reconstruction
- `claude_model_version` — set to `"stub-phase1"` until Phase 2

### Router integration

When a signal crosses a DELIBERATE trigger, `TierRouter._route_deliberate()`
is called. It returns one of:

| Router tier returned | Meaning |
|---------------------|----------|
| `DELIBERATE_ALLOW` | LLM approved the signal |
| `DELIBERATE_DENY` | LLM denied the signal |
| `DELIBERATE_DEFER` | LLM deferred (send to human review queue) |
| `ALERT_ONLY` | No executor configured — held for human review (safe default) |

### Phase 2 TODO (for Roman)

- Wire `ClaudeOpusClient.complete()` to the Anthropic SDK (see docstring in
  `executors/llm_clients.py` for full instructions)
- Set `ANTHROPIC_API_KEY` in the production environment
- Update `claude_model_version` field in ledger entries from `"stub-phase1"` to
  the real model string once the API is live
- Monitor `deliberate_llm_latency_ms` Prometheus histogram for p95 drift
- Implement precedent citation lookup (conflict_resolution.yaml `citation_required_in_verdict`)
- Add DuckDB view layer for ledger querying

---

## Phase status

Implemented for Phase 1:
- Schema validation at ingress
- 24-hour Redis idempotency key check
- HALT file hard stop
- Redis kill-switch read path
- Append-only rotated ledger with fsync
- Paper executor for CI soak
- Prometheus metrics and async tests
- **DELIBERATE executor scaffold** (typed, tested, ready for Phase-2 LLM plug-in)

Not yet included in this scaffold:
- NATS JetStream bus
- DuckDB view layer
- Claude Opus API wire-up (Phase 2 — see DELIBERATE section above)
- Live broker executors

---

## Penny Predator — sub-$5 paper-trade scanner

### Overview

Penny Predator is a scan-only, paper-trade bot that hunts sub-$5 equities with
healthy volume and mid-range momentum.  Its primary purpose is to accumulate
samples in the `penny_predator` Brier class toward the **200-sample calibration
approval gate**.

All trades are paper-only.  No live broker calls are made.  Roman decides when
(and if) to flip to live execution after the class clears calibration.

### Scan rules

| Filter | Condition |
|---|---|
| Price | `< $5.00` |
| 10-day avg volume | `> 500,000 shares` |
| % change today | `between -10% and +20%` — avoids already-exploded names |
| RSI(14) | `between 30 and 60` — not overbought, not oversold |

### Paper-trade mechanics

| Parameter | Value |
|---|---|
| Notional per position | $100 |
| Stop-loss | -8% below entry |
| Take-profit | +15% above entry |
| Max hold | 5 trading days |
| Signal class (Brier) | `penny_predator` |
| Prediction question | P(price > entry at T+5 trading days) |

Each scan hit:
1. Opens a `PaperExecutor` position (logged to NDJSON ledger)
2. Inserts a row in `data/penny_positions.sqlite` for resolution tracking
3. Logs a `ProvenanceScoreboard` prediction with `brier_class=penny_predator`
4. When the trade closes (stop/target/timeout), resolves the prediction and
   Brier score is computed automatically

### Path to the 200-sample gate

```
Target:  200 resolved trades with brier_mean < 0.20
Current: 0 resolved  (class created, accumulation phase started)

At 10 hits/scan x 2 scans/day x 5 trading days/week = ~100 samples/week
Expected approval: ~2 weeks of weekend + weekday scanning
```

Check progress at any time:

```bash
make report           # full weekly Brier report across all classes
# or query directly:
sqlite3 calibration/scoreboard.sqlite \
  "SELECT COUNT(*), AVG(brier_score) FROM predictions \
   WHERE brier_class='penny_predator' AND resolved_at IS NOT NULL;"
```

### Invoking the runner

```bash
# One-shot scan on the default seeded universe
make penny-scan

# Equivalent manual invocation
python bots/penny_predator_runner.py

# Custom universe or paths
python bots/penny_predator_runner.py \
  --universe path/to/my_universe.csv \
  --scoreboard path/to/scoreboard.sqlite
```

The runner is **idempotent**: re-running on the same calendar day for the same
ticker is a no-op (positions are keyed by `SHA-256(penny_predator:{ticker}:{date})`).

### Universe CSV format

`data/penny_universe.csv` is the default universe.  Required columns:

```
ticker, price, avg_volume_10d, pct_change_today, rsi_14
```

Extra columns (e.g. `notes`) are ignored.  Replace this file with live data
from any market-data provider before promoting to a real schedule.

### Suggested cron schedule (do NOT activate until Roman approves)

```cron
# Every 30 min during market hours Mon-Fri, Eastern time
# Adjust TZ offset for your server
15,45 13-20 * * 1-5 cd /path/to/boss_brain_v4 && python bots/penny_predator_runner.py >> /tmp/penny_predator.log 2>&1
```

This maps to approximately 9:45 AM - 4:15 PM ET (UTC-4 during EDT).

### Files added

```
bots/penny_predator.py          — PennyPredatorScanner class
bots/penny_predator_runner.py   — One-shot CLI entrypoint
data/penny_universe.csv         — 50-ticker seeded universe (fake data)
data/penny_positions.sqlite     — Created at first run; tracks open positions
tests/test_penny_predator.py    — 39 pytest tests (8 test classes)
```
