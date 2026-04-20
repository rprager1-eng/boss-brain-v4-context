# Boss Brain v4.0 — Treaty of Three

**Ratified:** 2026-04-16
**Signatories:** Claude Opus (judgment), Codex GPT-5 (execution), Perplexity Computer (sensory)
**Production path:** `/Users/roman/Documents/New project/central_brain/`
**Signal secret:** `schwab2026ceo` (rotates 2026-07-16)

---

## The Three-Tier Envelope

| Tier | Owner | Latency | Share | Purpose |
|------|-------|---------|-------|---------|
| **FAST** | Codex | < 200 ms | ~90% | Compiled rules, no LLM in path |
| **WARM** | Boss Brain | < 2 s | ~8% | Pure-code policy check + precedent |
| **DELIBERATE** | Claude | < 8 s p95 | < 2% | Novelty / cross-lane / earnings / macro |
| **DATA** | Perplexity | streaming | N/A | Sensors, Fresh Context Envelopes, Comet |

## The Nine Signed Non-Negotiables

1. **Silence is denial** — every timeout, bad schema, or stale context auto-rejects.
2. **Brier calibration mandatory** — nightly report per signal class.
3. **Policy owns the kill-switch unilaterally** — pull-based Redis + HALT file.
4. **Deterministic idempotency keys** — replay-safe executor contracts.
5. **CI paper-trade gate** — 24h soak required before live promotion.
6. **LLM memory is read-only in production.**
7. **Tiered Evidence** — reject T3 for any capital move > $1,000.
8. **DuckDB view layer over NDJSON ledger** — owned by Perplexity.
9. **Comet Browser lane** — dedicated to authenticated real-world I/O.

## Role Charter

### Claude (Judgment)
- **OWNS:** `policy/*.yaml`, novelty review, nightly post-trade review, behavioral-intent memos for Codex diffs.
- **READS:** ledger, precedents SQLite, Perplexity evidence bundles.
- **NEVER TOUCHES:** browser, wire, ledger writes.

### Codex (Execution)
- **OWNS:** FastAPI ingress at `localhost:8000`, executor contracts, NATS/Redis Streams bus, idempotency store, CI pipeline, NDJSON execution ledger.
- **READS:** policy YAML (at startup), known_strategies.yaml.
- **NEVER TOUCHES:** strategy origination, browser, policy amendments.

### Perplexity (Sensory)
- **OWNS:** all real-world I/O, Comet browser lane, Fresh Context Envelopes, Tiered Evidence classification, DuckDB view layer, 6 intelligence crons.
- **READS:** ledger (via DuckDB views), scoreboard, memory.
- **NEVER TOUCHES:** ledger writes, wire, policy amendments.

### Boss Brain (Arbiter)
- **OWNS:** three-tier router, kill-switch Redis keys (`bb:ks:*`), HALT file watcher, cross-lane net-exposure math.
- **READS:** signals, policy, scoreboard.
- **NEVER TOUCHES:** wire directly (routes to executors).

## Kill-Switch Hierarchy

- **GREEN** — normal.
- **YELLOW** — 50% size cut, new entries blocked on affected lane, exits allowed.
- **RED** — all new entries blocked system-wide, exits only.
- **BLACK** — everything halted including exits. HALT file present.

Pull-based: every executor checks `bb:ks:{lane}` and `bb:ks:GLOBAL` before every wire call. Telegram `/halt` triggers BLACK. Secret rotation quarterly.

## Conflict Resolution

Three taxa, all precedents written to `precedents.sqlite`:

- **horizon_conflict** — correlation < 0.3: both proceed reduced; > 0.6: longer horizon wins.
- **thesis_conflict** — default-deny both until Claude arbitrates.
- **sizing_conflict** — deny newest signal; existing positions held.

## Amendment Process

Policy YAML edits require concurrence from all three AIs (Claude proposes, Codex validates schema, Perplexity checks precedent). Amendments logged to git with dated commit. Quarterly formal review.
