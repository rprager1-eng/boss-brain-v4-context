# Boss Brain Council — Ground-Truth Context

**Purpose:** Every Council session (Morning 5 AM ET, Evening 7 PM ET) — Claude, Codex, and Perplexity MUST read this file BEFORE producing their proposals. This is the authoritative snapshot of what exists, what's live, what's paper, what's blocked. Cold-start proposals that contradict this file will be rejected by the synthesis agent.

**Maintained by:** Perplexity Computer (auto-updated each Sunday by Weekly Review cron).
**Last updated:** 2026-04-20 — public mirror added, kalshi_weather_nyc human-ratified, telemetry plan approved.

---

## 0. Ground-Truth Mirror (READ THIS)

The canonical Boss Brain v4 code repo (`rprager1-eng/boss-brain-v4`) is **private**. The Council cron harness has no GitHub auth and cannot read it. A dedicated **public mirror** exists for Council context only:

- Repo: [rprager1-eng/boss-brain-v4-context](https://github.com/rprager1-eng/boss-brain-v4-context)
- Fetch pattern: `https://raw.githubusercontent.com/rprager1-eng/boss-brain-v4-context/main/{path}`
- Files mirrored: `README.md`, `TREATY.md`, `council/CONTEXT.md` (this file), `council/pending_approvals.md`
- NO secrets, NO trade data, NO capital flow, NO signal ledger
- Human-approved 2026-04-20 via Telegram msg 859 ratification ("i approve all, execute")
- Sync: updated whenever any of the 4 mirrored files changes on `main` of the private repo

Council subagents MUST fetch from this mirror, never the private repo. If the mirror URL returns non-200, escalate rather than fabricate context.

---

## 1. Operator

Roman Prager, MD internal medicine, Hackensack NJ. Runs an autonomous trading empire dubbed "CEO Trading Hub" on top of Boss Brain v4.0. Advanced technical user: comfortable with Python, Redis, FastAPI, cron, YAML policy files. Uses a Mac (imac.local, macOS 26.4.1). Prefers brief Telegram dispatches over long prose. No emoji. Cites inline. Hates wrappers — wants to see real commands.

---

## 2. Architecture (Treaty of Three, ratified 2026-04-16)

Three-tier execution envelope:

| Tier | Owner | SLA | Share of flow | Wire |
|---|---|---|---|---|
| FAST | Codex GPT-5 | <200ms | ~90% | Compiled rules, NATS/Redis Streams, no LLM |
| WARM | Boss Brain | <2s | ~8% | Pure-code policy check |
| DELIBERATE | Claude Opus | <8s p95 | <2% | LLM judgment on novelty/cross-lane/earnings-gap/macro-proximity |
| DATA | Perplexity | continuous | — | Sensors, Fresh Context Envelopes, Comet browser |

**Nine signed non-negotiables** (enforced by policy/_meta.yaml):
1. Human-in-the-loop for policy changes
2. Idempotency on every signal (X-BB-Idempotency-Key)
3. T3 evidence required for decisions moving >$1000
4. Append-only NDJSON ledger, fsync, daily rotation
5. 24h paper-trade CI soak before any new auto-execute class
6. Kill-switch hierarchy GREEN/YELLOW/RED/BLACK, Redis-backed
7. Silence-is-denial: timeout = DENY
8. Secrets never in code or git; rotated quarterly (next: schwab2026ceo rotates 2026-07-16)
9. Every auto-execute class must pass Brier ≤0.20 on n≥50 before promotion

---

## 3. Lanes

| Lane | Redis KS key | Status | Exec surface |
|---|---|---|---|
| schwab | bb:ks:schwab | GREEN | Covered Call Flywheel |
| public_brokerage | bb:ks:public_brokerage | GREEN | Stock + penny (paper) |
| robinhood_btc | bb:ks:robinhood_btc | GREEN | Moon Engine DCA, BTC Scalper |
| prediction_markets | bb:ks:prediction_markets | GREEN | Kalshi (live), Polymarket (advisory) |
| GLOBAL | bb:ks:GLOBAL | GREEN | Any lane YELLOW+ trips GLOBAL YELLOW |

HALT file path: `/Users/roman/Documents/New project/central_brain/HALT` — presence triggers BLACK kill-switch across all lanes, hard stop.

---

## 4. Signal classes & calibration state (as of 2026-04-17 09:55 UTC)

| Class | n | Brier | Gate | Status | Auto-execute? |
|---|---|---|---|---|---|
| kalshi_weather_nyc | 200 | 0.1885 | PASS | **LIVE** as of 09:55 UTC | YES, capped $200/contract, $1000/day, 3 concurrent |
| polymarket_nba_live | 150 | 0.2110 | need ≥50 more samples AND Brier ≤0.20 | Advisory | NO |
| x_sentiment_crypto | 150 | 0.2918 | needs restructure or drop | Advisory | NO |
| penny_predator | 0 | — | need 200 paper trades | Scanner scaffolding shipping Fri 4/17 | NO (paper only) |

Auto-demote triggers (enforced by calibration/live_tracker.py):
- Rolling 30-day Brier > 0.24
- 5 consecutive misses
- Weekday-bucket accuracy drift >35%

---

## 5. Bots & crons

### Trading bots (status)
- **Moon Engine v5.2** — BTC DCA on Robinhood. Continuous. Last fill tracked in ledger.
- **Schwab CC Flywheel** — covered call rolling at 21 DTE. Monitors ITM alerts.
- **BTC Scalper** — momentum scalps on short squeezes. Fired overnight on $283M liquidations 4/16→4/17.
- **Volatility Harvester** — iron condors / butterflies. Open positions tracked in ledger.
- **Overnight Money Machine** — BTC Grid Bot + Kalshi Weather Bot + Polymarket NBA late-game alerts. Runs 11 PM - 7 AM ET.
- **Kalshi 15M scalper** — 15-minute window plays. Tracked in ledger.
- **HedgeViper** — advisory risk monitor, sends action items.
- **Penny Predator** — paper-only scanner, shipping Fri 4/17 for weekend soak.

### Scheduled crons (6 total)
| Time (ET) | Days | Task |
|---|---|---|
| 5:00 AM | Daily | Council Morning |
| 7:30 AM | Mon-Fri | Morning Briefing |
| 12:30 PM | Mon-Fri | Midday Lane Health |
| 5:30 PM | Mon-Fri | Evening Report |
| 7:00 PM | Daily | Council Evening |
| Sun 8:00 PM | Weekly | Brier + Policy Review |

---

## 6. Macro calendar rules

Blackout windows (Fed speak ±10min, FOMC/CPI/NFP ±15min) auto-deny signals. Next FOMC: 4/28-29 (holding 98.9% per CME FedWatch).

Fed speakers known for today (2026-04-17 ET): Daly 8:30, Miran 10:35, Barkin 11:15, Waller 14:00.

Today's blackouts: 10:25-10:45, 11:05-11:25, 13:50-14:10 ET.

---

## 7. Market context (snapshot at Fri 2026-04-17 06:00 AM ET)

- **BTC**: ~$74,481 (+0.29%); short squeeze fired overnight on $283M liquidations
- **S&P 500 + Nasdaq**: record closes Thu 4/16. Nasdaq 11-day winning streak (first since 2019)
- **VIX**: low, risk-on regime
- **Philly Fed**: 26.7 (beat); **Industrial Production**: -0.5% (miss) — stagflation signal
- **46-day negative BTC funding thesis**: confirmed by overnight squeeze
- **Dove double on calendar**: Miran + Waller speaking today

---

## 8. Open questions / pending Council agenda

1. Should polymarket_nba_live get more sampling budget during NBA playoffs, or drop and redirect to better classes?
2. x_sentiment_crypto Brier is 0.2918 — kill the class, or restructure features?
3. BTC squeeze at $75K — chase, fade, or hold Moon Engine DCA discipline?
4. When does Penny Predator paper soak graduate to live? (gate: 200 samples, Brier ≤0.20, 24h CI soak)
5. DELIBERATE tier plumbing now exists (shipping Fri 4/17) — what's the first signal class to route through it?
6. Claude API key: stub for now, when do we wire the real Opus call?

---

## 9. Rules for proposals

Every proposal from any of the three AIs must:
- Cite which part of this CONTEXT.md it builds on or contradicts
- State the affected lane(s) and tier(s)
- Identify which of the nine non-negotiables it touches
- Estimate the sample-size cost (new probability predictions needed before decision)
- Quantify capital risk as a dollar amount, not a percentage
- Include a rollback plan (how do we undo this if it's wrong in 48 hours?)

Proposals that skip any of the above are auto-rejected by the synthesis agent.

---

## 10. Out-of-scope (don't propose these — hard nos from Roman)

- Meme-coin momentum bots (not my edge)
- Options on earnings gaps without T3 evidence
- Adding a second broker for redundancy (deferred to Phase 3)
- Any leverage above 1x on the BTC lane
- Auto-sending emails to external parties (Telegram only for outbound communications)
