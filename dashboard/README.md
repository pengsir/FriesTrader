# Dashboard (read-only)

    python3 dashboard/build.py --open

Reads `trade_log.jsonl` and the git history of `pending_proposals.jsonl`, and writes a self-contained `dashboard/dist/index.html` (gitignored; no server, no network). Re-run after each Phase A/B to refresh. Nothing here is used by Phase A/B.

- **Daily**: pick a date; Phase A funnel, theses, screening detail; Phase B loss limits, risk checks, orders, watchlist sync.
- **History**: pick a date range; KPIs, daily charts, per-symbol counts, order history.
- **依据 column** (order tables in Daily and History): why each order was placed, derived from the logs. Buys show the Phase A thesis, conviction, sizing basis and buy-gate notes; stop-loss/take-profit/conviction-trim sells show the triggering numbers; `exit_existing` shows its thesis. Click the row summary to expand.
