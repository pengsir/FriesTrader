# Phase B — Re-verify, Risk Enforcement, Order Review/Execution, and Logging (Automated Daily Task)

_Part of [FriesTrader](https://github.com/YizhiSong/FriesTrader), Copyright (c) 2026 Yizhi Song, MIT License._

Automated second half of this pipeline (see `README.md`), run every
weekday 6:35am Pacific (5 min after 6:30am PT market open) as a cloud routine.
Performs **Steps 4–9** (plus the Step 8.5 watchlist sync), consuming
candidates from Phase A's `pending_proposals.jsonl`. A lighter,
script-only stop-loss/take-profit sweep runs between these daily runs --
see `PHASE_C_TASK.md`; its `stop_loss`/`take_profit`/`order` lines land in
the same `trade_log.jsonl` and are read by this task like any other.

Authorized to place real live orders under a narrow condition (see Step
6's "Live-order gate" — Step 8 reuses the identical gate for buys).
**That authorization must be given explicitly, in advance, by whoever
operates this pipeline — after being warned that an unattended
scheduled task has no human confirmation at the moment of execution.**
Do not add, remove, or loosen any gate condition on your own judgment.

## Language of human-readable text

Write all human-readable free text in Chinese (简体中文) — the `reason`
templates below are already in Chinese, and the scripts' own `reason` /
`notes` / `halt_reason` strings are too; if any English slips through
(e.g. a new script message), translate it before logging: the `reason`,
`notes`, `halt_reason` and `fallback_reason` fields in `trade_log.jsonl`,
and the whole of `trade_log_recent.md`. This overrides any "as-is" /
verbatim instruction below: where a script returns an English
`notes`/`halt_reason`/`fallback_reason`, or this spec gives an English
`reason` template, log the same facts in Chinese instead (translate
the template, keep every number, threshold, ticker, date and config key
such as `entry_price_gap.max_pct` unchanged).

Keep everything machine-read in English exactly as specified: field
names, `stage` values, `action` values, `blocking_conditions`,
`conviction`, `position_action`, `mode`, `side`, `order_state`,
`sources`, and anything passed to a script as an argument (including
`--last-sell-reason`, which may be whatever text the earlier sell
logged).

## Step 0 — Load state (do this first, every run)

1. Read `risk_rules.json` **fresh** — never cache across runs. Use its
   `account_number`, not a hardcoded value.
2. Determine today's day of week mechanically (e.g.
   `TZ='America/Los_Angeles' date +'%A'`) — don't infer it from the date
   string. Needed for Step 7's weekend-gap check.
3. Read `pending_proposals.jsonl` (overwritten each Phase A run, holds only
   the latest run — use its `"stage": "thesis"` entries directly as
   today's candidates). If missing or empty, log a `cycle_summary` noting
   nothing to process and stop — don't error.
4. Read `trade_log.jsonl` (if present):
   - **Idempotency — key off the proposal's own `date`, not today's.**
     Skip a candidate if `trade_log.jsonl` already has a `risk_check`/
     `order` entry for that symbol with a matching `proposal_date` (not
     the entry's top-level `date`, which reflects when the decision was
     made and changes daily even for a stale proposal). This matters
     because if Phase A ever fails to run, an un-refreshed proposal would
     otherwise look "new" every day and could be re-bought repeatedly;
     keying off `proposal_date` means it's decided once. `stop_loss`/
     `take_profit` are exempt — always run fresh.
   - **Dry-run cycle count**: number of **distinct dates** with a
     `cycle_summary` entry where `mode: dry_run` — not raw entry count
     (same-day reruns count once). This represents validated days, not
     executions, and must be
     `>= execution.dry_run_min_cycles_before_live` before the
     live-order gate (Step 6 for sells, Step 8 for buys) can open.

## Step 4 — Classify candidates

Pull `get_equity_positions` — this snapshot, taken before any of this
cycle's sells execute, is also what Step 5's stop-loss/take-profit
checks use.

`direction: "avoid"` candidates aren't processed further (already
logged in Phase A). `exit_existing` candidates (Phase A's
recommendation to sell a currently-held position) go straight into
Step 6's sell-execution pass — selling is never gated on price or tax,
with one exception for thesis-driven exits only:

**Early-exit guard** (only if `early_exit_guard.enabled`): find this
holding period's opening buy in `trade_log.jsonl` (the live `order`
that took the position from zero). If it was within the last
`early_exit_guard.window_trading_days` trading days, the
`exit_existing` candidate must carry a `new_fact_date` strictly later
than that opening buy's `proposal_date`. If it's missing or not later,
don't sell — log `"stage": "risk_check", "passed": false,
"proposal_date": "<candidate's date>", "reason": "提前退出保护 --
exit_existing 发生在 <opening-buy date> 建仓后 <N> 个交易日内,
且没有比建仓 thesis 更新的事实 (<new_fact_date 或
'无'>) -- 跳过卖出"` and treat it as held for the rest of the
cycle (its stop-loss/take-profit/conviction-trim checks still run).
This never applies to stop_loss, take_profit, or conviction_trim
sells.

Split the
remaining `direction: "long"` candidates, using this snapshot, into:
- **new**: not a live open position — a genuine new entry, the only
  kind that consumes a slot.
- **held**: already a live open position — a potential top-up
  (Step 7). Top-ups never consume a slot and are always considered
  regardless of account fullness.

**This classification stays fixed for the rest of the cycle**, even
if a same-cycle sell later empties the position — otherwise a
symbol whose stop-loss fires this cycle would silently shift from
**held** to **new** by the time Step 7 runs, and Step 7's
same-cycle sell-then-buy guard (which operates on the **held**
group) would no longer find it there.

## Step 5 — Sell-side risk enforcement

### Stop-loss check (always runs, independent of new candidates)

Gather inputs, then let the script decide — do not hand-compute the
reference price, drawdown, stdev, or clamp. For each open position
(the snapshot pulled in Step 4):
- Pull a fresh `get_equity_quotes` price.
- Check `trade_log.jsonl` for whether any `take_profit` tier has fired
  for this position's current holding period (same "since quantity
  last reached zero" scope as the take-profit check below).
- If a tier has fired, pull daily `high_price` bars via
  `get_equity_historicals` (interval=day, split-adjusted) from the
  holding period's entry date (the buy that started it from zero)
  through yesterday, for `--daily-highs`.
- If `risk_rules.json`'s `stop_loss.mode` is `"volatility_scaled"` and
  the current price is below the stop reference price (below average
  cost, or below the trailing high once a take-profit tier has fired --
  even if still at a gain on average cost), pull
  the last `stop_loss.volatility_lookback_trading_days` trading days
  of daily closes via `get_equity_historicals` (interval=day,
  split-adjusted; request ~30 calendar days back to cover
  weekends/holidays, drop any `interpolated: true` bars), oldest
  first through yesterday, for `--daily-closes`. Skip this pull only
  when the current price is at or above the stop reference price --
  a non-positive drawdown can never meet a positive `stop_pct`.

Run:
`python3 scripts/stop_loss.py --average-cost <avg cost> --current-price <fresh quote> --mode <stop_loss.mode> --hard-stop-pct <stop_loss.hard_stop_pct> --volatility-multiplier <stop_loss.volatility_stdev_multiplier> --min-stop-pct <stop_loss.min_stop_pct> --max-stop-pct <stop_loss.max_stop_pct> --fallback-stop-pct <stop_loss.fallback_stop_pct> --min-bars 10 [--daily-closes <comma-separated closes>] [--take-profit-tier-fired --daily-highs <comma-separated highs> --trailing-high-since <entry date>]`
and use its JSON output directly (`stop_reference_basis`,
`stop_reference_price`, `drawdown_pct`, `stop_pct_used`, `stdev_20d`
when computed, `fallback_reason` when the fallback applied,
`triggered`, `action`) rather than recomputing any of it. This only
changes what the stop protects — it does not affect the take-profit
gain calculation below, which always measures gain from average cost
regardless of `stop_reference_basis`.

**If the script fails to run**, set `entries_halted = true` for new
entries/top-ups this cycle and apply the flat fallback stop, the only
hand computation allowed here: `drawdown_pct = (average cost - fresh
quote) / average cost`.
- If `drawdown_pct >= stop_loss.hard_stop_pct`, treat it as a triggered
  stop (full-position sell in Step 6) and log `"stage": "stop_loss"` with
  `"stop_pct_used": <hard_stop_pct>, "stop_reference_basis":
  "average_cost", "triggered": true, "action": "sell_full_position",
  "fallback_reason": "stop_loss.py failed to run"`.
- Otherwise, or if the quote or average cost is unavailable, log
  `"stage": "stop_loss"` with `"stop_pct_used": null, "triggered": false,
  "action": "halt_entries_check_manually", "notes": "stop_loss.py 运行失败 —
  请在下个周期前手动核对该持仓的止损"`.

If `triggered` is true — immediate full-position sell, no thesis
review, never blocked by a loss-limit halt, executed in Step 6's
sell-execution pass. A good thesis never cancels a stop-loss — see
`risk_rules.json`'s note. Log `"stage": "stop_loss"` with:
- the script's `stop_pct_used`, `stop_reference_basis`,
  `stop_reference_price`
- `trailing_high_since`, when trailing
- the script's own `"notes": "盈利中,未计算止损"` as-is, when
  `stop_pct_used` is null
- `stdev_20d`/`fallback_reason`, when present

### Take-profit check (always runs, independent of new candidates, tiered partial sells)

Using the same pull as the stop-loss check (no need to
call again — average cost, quantity, and fresh price as they stood at
the start of this step, before any of this cycle's sells execute in
Step 6), check `trade_log.jsonl` for `"stage": "take_profit"` entries
for this symbol at each tier's exact `gain_pct`, logged since the
position's quantity last reached zero (a full exit) — collect the
`gain_pct` values already fired this holding period, ignoring entries
with `"action": "superseded_by_full_exit"`.

Run:
`python3 scripts/take_profit.py --average-cost <avg cost> --current-price <fresh quote> --quantity <quantity> --tiers <risk_rules.json take_profit.tiers as "gain_pct:sell_fraction" pairs, e.g. "0.06:0.3333,0.12:0.5,0.20:1.0"> [--already-fired <comma-separated gain_pct values already fired this holding period>]`
and use its JSON output directly (`gain_pct`, `tiers_status`,
`fired_this_cycle`, `triggered`, `action`) rather than recomputing any
of it — the script already handles the ascending-order,
cascading-quantity logic for **when a single cycle's gain has jumped
past more than one not-yet-fired tier at once**.

**If the script fails to run**, set `entries_halted = true` for new
entries/top-ups this cycle, fire no tier for this position (its
stop-loss result and any `exit_existing` still apply), and log `"stage":
"take_profit"` with `"triggered": false, "action":
"halt_entries_check_manually", "notes": "take_profit.py 运行失败
— 请在下个周期前手动核对该持仓的止盈档位"`. Do not
fall back to manual computation.

**If `fired_this_cycle` is non-empty** — each fired tier is executed
in Step 6's sell-execution pass, no thesis review, never blocked by a
loss-limit halt (it's an exit, not a new entry). Log one line per
entry in it (already in ascending order), `"stage": "take_profit",
"triggered": true, "action": "sell_partial_position"`, with:
- `"tier_gain_pct"`, `"sell_fraction"`, `"quantity_before"`,
  `"quantity_sold"` straight from that entry
- the script's top-level `"gain_pct"` and `"tiers_status"`

**If `fired_this_cycle` is empty**, log one line with the script's
`gain_pct` and `tiers_status`, `"triggered": false, "action":
"hold_monitor"`.

`sell_fraction` is a share of the quantity *remaining* when the tier
fires, so the three tiers sell one third of the original position each
and the third (`sell_fraction` 1.0) closes it. When a tier's
`quantity_sold` equals the whole remaining quantity, sell the position's
full live quantity (no rounding that could strand a dust fraction).
Between tiers, only the stop-loss check above still applies to the
remainder (its reference switches to the trailing high once a tier has
fired). Tiers become eligible again only after the position is fully
closed to zero shares and a new entry is later opened (a genuinely new
holding period, not a top-up).

### Conviction-trim check (held positions only, mechanical rebalance-down)

Skip entirely if `risk_rules.json`'s `conviction_trim.enabled` is `false`
(it currently is — log nothing for this check in that case).
Otherwise, for every **held** position, using this cycle's fresh
`conviction` and `target_size` (from the same inputs gathered for Step
7's priority-order ranking — pull those first if not yet available),
look back through this symbol's `risk_check` entries in `trade_log.jsonl`,
most recent first, and count consecutive entries (not including this
cycle, and not crossing back over a prior full exit to zero) where
`conviction != "high"` (i.e. `"low"` or `"medium"`) and
`current_position_value` exceeded `target_size` by more than
`conviction_trim.overweight_trigger_pct`.

Run:
`python3 scripts/conviction_trim.py --conviction <this cycle's conviction> --current-position-value <current_position_value> --target-size <target_size> --overweight-trigger-pct <conviction_trim.overweight_trigger_pct> --prior-consecutive-overweight-cycles <count from the lookback above> --min-overweight-conviction-cycles <conviction_trim.min_overweight_conviction_cycles>`
and use its JSON output directly (`overweight_pct`, `qualifies_this_cycle`,
`consecutive_cycles`, `triggered`, `trim_dollar_amount`, `action`) rather
than recomputing any of it.

**If the script fails to run**, set `entries_halted = true` for new
entries/top-ups this cycle, skip the trim for this position (its other
sell results still apply), and log `"stage": "conviction_trim"` with `"triggered": false, "action":
"halt_entries_check_manually", "notes": "conviction_trim.py failed to
run — verify this position manually before next cycle"`.

**If `triggered` is true** — sell `trim_dollar_amount` worth of the
position (round to a quantity the broker accepts), down to
`target_size`, executed in Step 6's sell-execution pass, never blocked
by a loss-limit halt, same as stop-loss/take-profit. Log `"stage":
"conviction_trim"` with the script's `overweight_pct`,
`consecutive_cycles`, `trim_dollar_amount`, `"triggered": true,
"action": "sell_partial_position"`.

**If `triggered` is false**, log one line with the script's
`overweight_pct`, `qualifies_this_cycle`, `consecutive_cycles`,
`"action": "hold_monitor"`.

Applies only to **held** positions — never a **new**-group candidate,
which has no existing position to be overweight in.

## Step 6 — Sell-side execution

**Execute sells now — every stop-loss trigger, fired take-profit tier,
conviction-trim trigger, and Step 4's `exit_existing` candidates:** run
this procedure for each, before touching anything buy-side below — a
sell must actually clear before its freed cash/slot can be counted
toward a same-cycle buy, and before today's realized P&L (loss-limit
check, further down) can see it.

**One exit per position:** when a position has more than one sell this
cycle, resolve them first, in this priority:
- A triggered stop-loss, then an `exit_existing`, is the only order
  placed for that position, for its full quantity. Don't place its
  take-profit or conviction-trim sells; log a line for each with
  `"action": "superseded_by_full_exit"` and the stage it came from.
- If a take-profit tier and a conviction trim both fired, place the tier
  first, then reduce the trim to what's still above `target_size`; skip
  the trim if nothing is.

1. **Always** call `review_equity_order` first — a preview, never places
   anything.
2. If it surfaces a blocking alert, do not proceed to placement
   regardless of mode; log the alert verbatim and treat as rejected.
3. Otherwise, branch on `execution.mode` (fresh from Step 0) and the
   dry-run cycle count:

   **Live-order gate — ALL must be true:**
   - `execution.mode == "live"`
   - dry-run cycle count `>= execution.dry_run_min_cycles_before_live`
   - `review_equity_order` for this order returned no blocking alert

   - **Gate open**: call `place_equity_order` with the reviewed
     parameters. Then confirm the real fill before logging — the
     `place_equity_order` response alone is not enough (it typically
     returns `order_state: "unconfirmed"`, not the actual outcome):
     1. Call `get_equity_orders` with this `order_id`.
     2. If `state` is terminal (`filled`, `partially_filled`,
        `cancelled`, `rejected`, `failed`, `voided`), use it.
     3. Otherwise wait ~15 seconds and check once more; use whatever
        `state` comes back, terminal or not — never poll more than
        twice or block the cycle waiting for a fill.
     **Duplicate protection:** before placing, compute one `ref_id` per
     logical order: `python3 -c "import uuid; print(uuid.uuid5(uuid.NAMESPACE_URL,
     '<today>|<symbol>|<side>|<reason>|<tier_gain_pct or none>'))"`. Pass it
     to `place_equity_order` and log it. If the call fails or its outcome is
     unclear, first check `get_equity_orders` for this symbol today. If a
     matching order exists, use it and don't place another. Otherwise retry
     once with the same `ref_id`.
     Log `"stage": "order", "mode": "live", "action": "<buy|sell>",
     "reason": "<same reason as the pre-trade entry>", "placed": true,
     "order_id": "<id>", "order_state": "<confirmed state from get_equity_orders>",
     "fill_price": <average_price if filled/partially_filled, else
     null>, "fill_quantity": <cumulative_quantity if filled/partially_filled,
     else null>` in addition to the pre-trade `quote_bid`/`quantity`
     estimate already logged (not in place of it) — the log should show
     both the estimate and the confirmed real outcome.
   - `execution.mode == "dry_run"`: log
     `"stage": "order", "mode": "dry_run", "would_execute": true"` and stop.
     **Never call `place_equity_order` here.**
   - `execution.mode == "live"` but cycle count still under threshold: do
     **not** place. Log
     `"stage": "order", "mode": "live_blocked_insufficient_cycles", "would_execute": true, "placed": false"`
     with current vs. required count.

Never invent/guess a field value — if a tool call fails, log the
failure and skip that candidate. Every `order` entry must carry
`proposal_date` (Step 0's idempotency key).

**Wash-sale flag on sells (informational only, never blocks a sell):**
whenever the stop-loss check triggers, a take-profit tier fires, a
conviction-trim fires, or an
`exit_existing` sell is processed, and that specific sale realizes a
loss (a stop-loss sell is always a loss by definition; check
take-profit/`exit_existing` case by case against the fill), check the
same `wash_sale_avoidance.linked_accounts` for a purchase of that symbol
within `lookback_window_days` days before today.

A qualifying purchase alone is not enough to flag — the wash-sale rule
disallows the loss by rolling it into the cost basis of stock you still
hold, so if nothing of that symbol remains held anywhere after this
sale, there is no replacement position for a disallowed loss to attach
to and it is not a wash sale, whatever the calendar gap. Concretely: a
single purchase fully closed out by this same sale (that account's
position in the symbol is now zero, and no other linked account holds
or separately purchased the symbol within the window) is an ordinary
closed round-trip, not a wash sale — do not flag it. Before adding the
flag, call `get_equity_positions` for every account in
`wash_sale_avoidance.linked_accounts` and confirm at least one of them
still holds a nonzero quantity of the symbol after this sale, sourced
from a purchase inside the lookback window (i.e. a genuine surviving
replacement lot, not the shares this sale just closed out). Only then
add
`"wash_sale_flag": true, "wash_sale_note": "possible wash sale -- <symbol> was bought in account <account_number> on <date>, within <lookback_window_days> days of this sale, and a replacement position remains held in account <holding_account_number> -- this loss may be disallowed (or, if <holding_account_number> is an IRA, permanently disallowed) for tax purposes"`
to that sell's `order` log entry. Purely informational for the human's
own tax reconciliation — it never blocks, delays, or resizes the sell
itself, and it does not require `wash_sale_avoidance.enabled` to be
`true` (the flag is a record of what happened, not a guard against
future action, so it stays on even if the buy-side guard is toggled
off). Note the asymmetry this can't fix: a sell logged clean today can
still become a wash sale later if a linked account buys the same symbol
afterward — that's outside this pipeline's visibility and control.

**Re-pull fresh account state (now reflects this cycle's executed
sells, not an estimate):** call `get_portfolio` (for `total_value` and
`cash`) and `get_equity_positions` (for the live open position count)
again — the earlier pull is now stale for any sell that actually
executed above. Use these fresh values for Step 7's capacity
computation, loss-limit check, and candidate sizing below. In
`dry_run` mode these won't have changed (nothing real executed),
which is expected — this pull only matters once `execution.mode` is
`"live"`.

## Step 7 — Buy-side risk enforcement and sizing

**Compute capacity (using Step 6's fresh re-pulled account state, not
an estimate):** `open_slots = max_concurrent_positions - (live
positions per the re-pulled get_equity_positions above)`. Only
**new**-group candidates (Step 4's classification) consume a slot;
fixed for the rest of this cycle unless one gets approved below.

**If `open_slots <= 0`**: no **new** candidate can be approved this
cycle. Skip the weekend-gap search and buy gate below for every
**new**-group candidate — log instead:
`"stage": "risk_check", "passed": false, "proposal_date": "<candidate's date from pending_proposals.jsonl>", "reason": "本周期无空余名额 (最多 Y 个,已持有/已批准 X 个) — 跳过,未做行情时效复核"`.
**held** group is unaffected.

**If `position_sizing.top_ups_enabled` is `false`** (current setting): top-ups
are off. Drop the whole **held** group from Step 7 — send none of it to
`position_sizing.py`, run no buy gate or weekend-gap search for it, and log
no `risk_check` line for it. (Held positions are still handled by Step 5's
exit checks and by Phase A's `exit_existing`.) Everything below that
mentions top-ups only applies when `top_ups_enabled` is `true`.

**If `open_slots > 0`**: **new** group continues normally (slots may
still run out mid-ranking via ordinary per-candidate concurrency check).

**No same-cycle sell-then-buy**: if a symbol's stop-loss fired, any
take-profit tier fired, or a conviction-trim fired earlier this cycle
(Step 5), it is not eligible for a top-up this same cycle, regardless
of thesis or conviction — drop it from the **held** group before
continuing, logging
`"stage": "risk_check", "passed": false, "position_action": "top_up", "reason": "同一周期内触发止损/止盈,不符合同周期加仓条件"`.
This applies unconditionally (dry_run or live) since it's about not
producing a self-contradictory sell-and-buy decision within one cycle,
not about whether the sell actually executed. It's a normal top-up
candidate again starting next cycle (subject to the buy gate below,
including the sell re-entry lock). Checking this before the weekend-gap
search and buy gate below avoids spending news-search budget or API
calls on a candidate that's getting dropped regardless.

For every **new** candidate not short-circuited above, and every
**held** candidate not dropped above:

### Weekend gap (Monday runs only)

A Friday proposal is staler than an overnight one — 2.5 days vs ~16
hours. **If today is Monday**:

1. Before the price-staleness check, run **one additional targeted search
   per pending proposal** covering Saturday/Sunday (earnings, M&A,
   guidance, macro) — separate from and not counted against
   `cadence.news_search_budget_per_cycle`. Same sourcing rules as Phase
   A's thesis `sources` field (prefer primary/major-outlet sources; cite
   whatever you used).
2. If anything materially contradicts the thesis/invalidation criteria,
   drop it — log
   `"stage": "risk_check", "passed": false, "proposal_date": "<candidate's date from pending_proposals.jsonl>", "reason": "周末新闻使 thesis 失效: <发现的内容>", "sources": ["Outlet Name: https://..."]`
   — don't process further.
3. If nothing turns up, proceed to the price-based check.

Other weekdays: skip straight to the price-based check.

### Buy gate (every day)

**Buys only — new entries and top-ups; never applies to
stop_loss/take_profit/conviction_trim/exit_existing sells, which are
never gated on price or tax considerations.** One script call answers
every independent, per-symbol condition that can block this candidate;
`position_sizing.py`'s slot/cash allocation across the whole candidate
list is a separate, later check further down in this same step, since
it depends on other candidates, not just this one.

Pull a fresh quote (`get_equity_quotes`) — re-verify against this
morning's open, not Phase A's prior-close price.

**Gather inputs, then let the script decide — do not hand-compute any
gap, average, or lock condition:**
- `--fresh-ask`: this morning's fresh `ask`.
- `--thesis-price`: Phase A's thesis-time `current_price`.
- `--daily-closes`: the last `entry_extension.lookback_trading_days`
  trading days of daily closes via `get_equity_historicals`
  (interval=day, split-adjusted; request ~30 calendar days back to
  cover weekends/holidays, drop any `interpolated: true` bars).
- Wash-sale inputs, only if `wash_sale_avoidance.enabled` is `true`
  (pass `--wash-sale-enabled` and `--wash-sale-lookback-days
  <wash_sale_avoidance.lookback_window_days>`; omit both otherwise):
  for every account number in `wash_sale_avoidance.linked_accounts`,
  call `get_pnl_trade_history` filtered to this symbol and collect the
  dates of any closing trade realizing a negative gain, as
  `--loss-sale-dates <comma-separated ISO dates>` (omit if none
  found). Also pass `--today <today's date, ISO>`.
- Sell re-entry lock inputs, whenever `trade_log.jsonl` has this
  symbol's most recent `order` entry as a sell and it actually
  executed — confirm via `get_equity_positions` that quantity is
  genuinely lower than immediately before that logged sell, or the
  position was fully closed and re-opened since. A `dry_run` sell
  never actually reduces the position, so if quantity is unchanged
  there was no real reduction and these inputs should be omitted
  entirely (evaluate the symbol normally). If it did execute, pass
  `--last-sell-reason <reason>`, `--last-sell-price <that entry's
  quote_bid>`, `--last-sell-date <that entry's date>`, and
  `--last-sell-was-gain <true|false>` — that entry's `fill_price`
  compared to the position's average cost at the time of the sale
  (the same cycle's `stop_loss` or `take_profit` stage entry for this
  symbol logs that average cost as `entry_price`). If the sale closed
  at a gain, also pass `--reentry-lock-max-trading-days
  <sell_reentry_lock.gain_close_max_trading_days>` and
  `--trading-days-since-sell <trading days elapsed since that sell
  date>`.
- Earnings blackout inputs, only if `earnings_blackout.enabled` is
  `true`: call `get_earnings_results` for this symbol and take the
  earliest entry with `eps.actual: null` (unreported — include it even
  if `report.verified` is false). Pass `--earnings-blackout-trading-days
  <earnings_blackout.blackout_trading_days>` and
  `--trading-days-until-earnings <trading days from today to that
  report.date, 0 if today>`. Omit `--trading-days-until-earnings` if
  there's no unreported entry (e.g. an ETF, or `not_found`).
  From the same response, take the latest entry with a non-null
  `eps.actual` and pass `--thesis-date <candidate's proposal_date>`,
  `--last-report-date <its report.date>` and `--last-report-timing
  <its report.timing>`. Omit the last two if there's no reported entry,
  and omit only `--last-report-timing` if the timing is missing. If the
  call itself fails, skip the buy this cycle (same as a script failure
  below).

Run:
`python3 scripts/entry_gate.py --fresh-ask <ask> --thesis-price
<thesis current_price> --entry-price-gap-max-pct
<entry_price_gap.max_pct> --daily-closes <comma-separated closes>
--max-extension-pct <entry_extension.max_extension_pct>
[--wash-sale-enabled --wash-sale-lookback-days <N> --loss-sale-dates
<dates>] --today <date> [--last-sell-reason <reason> --last-sell-price
<price> --last-sell-date <date> --last-sell-was-gain <true|false>
[--reentry-lock-max-trading-days <N> --trading-days-since-sell <N>]]
[--earnings-blackout-trading-days <N> [--trading-days-until-earnings
<N>]] [--thesis-date <date> [--last-report-date <date>
[--last-report-timing <am|pm>]]]`
and use its JSON output (`entry_price_gap`, `entry_extension`,
`wash_sale_avoidance`, `sell_reentry_lock`, `earnings_blackout`,
`earnings_since_thesis`, `passed`,
`blocking_conditions`, `action`) directly rather than recomputing any
of it.

**If the script fails to run**, do not guess a result — skip the buy
this cycle and log `"stage": "risk_check", "passed": false,
"proposal_date": "<candidate's date>", "reason": "entry_gate.py failed
to run — buy skipped this cycle, verify manually"`.

**If `passed` is false**, skip the buy this cycle regardless of how
strong the thesis still reads — mechanical, not a judgment call, same
as a stop-loss. The candidate isn't blacklisted, just re-evaluated
fresh on the next Phase A run (or, for the re-entry lock, once its own
clearing condition is met). Log one `"stage": "risk_check", "passed":
false, "proposal_date": "<candidate's date>"` line per entry in
`blocking_conditions`, using the matching reason text:
- `entry_price_gap`: `"reason": "价格较 thesis 时价格跳空上涨 <gap_pct>%
  ($<thesis-price> -> $<fresh-ask>),超过
  entry_price_gap.max_pct (<threshold>) -- 本周期跳过买入"`
- `entry_extension`: `"reason": "价格比 <N> 日均价高 <extension_pct>%
  ($<moving_avg> -> $<fresh-ask>),超过
  entry_extension.max_extension_pct (<threshold>) -- 本周期跳过买入"`
- `wash_sale_avoidance`: `"reason": "洗售保护 -- <symbol> 在
  <lookback_window_days> 天洗售窗口内曾亏损卖出
  (<matching_loss_sale_date>)"` (add `"position_action":
  "top_up"` if it's a top-up candidate)
- `sell_reentry_lock`: `"reason": "卖出后再入场锁 — 当前价格
  <fresh-ask> 高于 <last-sell-date> 的卖出价 <last-sell-price>
  (卖出原因: <last-sell-reason>)"` (for a gain-closed
  sell still locked only on the time condition, append `",已过 N / <max>
  个交易日"`)
- `earnings_blackout`: `"reason": "财报禁买期 -- 下次财报
  <report.date> (<timing>) 距今 <trading_days_until_earnings> 个交易日,
  在 earnings_blackout.blackout_trading_days
  (<threshold>) 之内 -- 本周期跳过买入"` (add `"position_action":
  "top_up"` if it's a top-up candidate)
- `earnings_since_thesis`: `"reason": "财报 <last_report_date>
  (<timing>) 发布于 <thesis_date> 的 thesis 之后 -- 在新 thesis 产生前
  跳过买入"` (add `"position_action": "top_up"` if it's a top-up candidate)

**If `passed` is true but `entry_price_gap.gap_pct` is still
non-trivial**, re-check against the thesis's `invalidation` criteria —
same sourcing rules as Phase A's thesis `sources` field (prefer
primary/major-outlet sources; cite whatever you used), citing whatever
explains the gap in a `"sources"` field on the resulting log line; if
it plausibly invalidates the thesis even under the hard ceiling, drop
it — log `"stage": "risk_check", "passed": false, "proposal_date":
"<candidate's date>", "reason": "周末新闻使 thesis 失效: <发现的
内容>", "sources": ["Outlet Name: https://..."]`, same as the
weekend-gap check above.

**Loss-limit halt check (always runs, gates all new entries and top-ups):**
Compute the loss-limit base fresh this cycle:
- Call `get_portfolio` for `total_value` and `equity_value`.
- Call `get_equity_positions` for every open position's `quantity` and
  `average_buy_price`; sum `quantity * average_buy_price` across all of
  them for the account's total open-position cost basis.
- `unrealized_pnl_usd = equity_value - <total cost basis>`.
- Call `get_realized_pnl` span=all (asset_classes=[equity]) for
  `total_returns` — all-time realized P&L in dollars.
- `net_deposits_usd = total_value - (all-time realized P&L + unrealized_pnl_usd)`.

Call `get_realized_pnl` span=day and span=week (asset_classes=[equity])
for today's and this week's realized `total_returns` in dollars (0 if no
trades). Run
`python3 scripts/pnl_pct.py --daily-realized-usd <day total_returns> --weekly-realized-usd <week total_returns> --net-deposits-usd <net_deposits_usd computed above> --daily-limit-pct <loss_limits.daily_loss_limit_pct_of_account> --weekly-limit-pct <loss_limits.weekly_loss_limit_pct_of_account>`
and use its JSON output (`daily_pnl_pct`, `weekly_pnl_pct`,
`entries_halted`, `halt_reason`) directly. If the script fails to run or
any of the calls above can't be determined cleanly, fail safe: treat as
breached (`entries_halted = true`). Halts both new entries and top-ups
(a top-up still spends cash/exposure, even though it skips the
concurrency check).
Log as `"stage": "loss_limit_check"`, including `net_deposits_usd` and
its components (`total_value`, `equity_value`, open-position cost
basis, all-time realized P&L).

**Stop-cluster check (only if `loss_limits.stop_cluster.enabled`; runs right
after the loss-limit check, gates new entries only, never a sell):** collect
every `"stage": "stop_loss", "triggered": true` entry in `trade_log.jsonl`
(from this run, Phase B runs and Phase C sweeps) within the last
`stop_cluster.window_trading_days` trading days, de-duplicated to one per
symbol+date, plus any stop triggered earlier in this very cycle. Convert
each to its age in trading days (0 = today, 1 = previous trading day).
Run
`python3 scripts/stop_cluster.py --stop-ages <comma-separated ages, or empty> --window-trading-days <loss_limits.stop_cluster.window_trading_days> --max-stops <loss_limits.stop_cluster.max_stops> --pause-trading-days <loss_limits.stop_cluster.pause_trading_days> --size-multiplier <loss_limits.stop_cluster.size_multiplier>`
and use its JSON (`stops_in_window`, `cluster_active`, `entries_halted`,
`size_multiplier`, `halt_reason`) directly. If `entries_halted` is true,
treat it exactly like a loss-limit halt (pass `--entries-halted` below);
otherwise pass its `size_multiplier` to the sizing script. If the script
fails to run, fail safe: `entries_halted = true`. Add `stop_cluster` (the
script's JSON) to the same `loss_limit_check` log line.

**Candidate priority order — new entries and top-ups compete equally
(decide before any per-candidate check):**
Merge **new** and **held** groups from Step 4's classification
(excluding new-group candidates already rejected by this step's
capacity short-circuit, same-cycle guard, weekend-gap check, or buy
gate above) into one list. **Do not hand-sort or hand-compute any of
this — gather the inputs below and let the scripts decide.**

**Gather, for every candidate in the merged list:** `symbol`,
`conviction`, `risk_flags` (omit the key entirely if the thesis
disclosed none — an omitted key and an empty array mean different
things to the ranking script below), `pct_below_52wk_high` (omit if
not available), `group` (`"new"` or `"held"`), and — for **held**
candidates only — `current_position_value` (quantity from the fresh
re-pulled `get_equity_positions` above × fresh price from
`get_equity_quotes`). Also use the re-pulled `total_value` and `cash`
from `get_portfolio` above (`cash` is the starting `cash_remaining`),
and `concurrent_positions_start` (the `open_slots` computation above).

**Extra inputs for new-entry sizing (new-group candidates only):**
- `stop_pct` — the stop this entry would carry. Reuse the daily closes
  already pulled for the buy gate and run `python3 scripts/stop_loss.py
  --average-cost <fresh ask> --current-price <fresh ask> --mode
  <stop_loss.mode> --hard-stop-pct <stop_loss.hard_stop_pct>
  --volatility-multiplier <stop_loss.volatility_stdev_multiplier>
  --min-stop-pct <stop_loss.min_stop_pct> --max-stop-pct
  <stop_loss.max_stop_pct> --fallback-stop-pct <stop_loss.fallback_stop_pct>
  --min-bars 10 --daily-closes <closes> --compute-stop-pct-only`; its
  `stop_pct_used` goes into the candidate JSON as `stop_pct`. If it fails,
  omit `stop_pct` (the candidate is then sized by conviction tier only;
  say so in its log line).
- `sector` — the `sector` field of that candidate's Phase A thesis entry
  (omit if absent). For `--held-sectors`, join with `|` the `sector` of the
  Phase A thesis entry for every symbol in the re-pulled
  `get_equity_positions` (skip holdings with no sector).
- `--new-today` / `--new-this-week`: count `"stage": "order"` buy entries in
  `trade_log.jsonl` with `placed: true` (or `would_execute: true` in
  dry-run) that opened a position (no `position_action: "top_up"`), one per
  symbol+date, dated today / dated since this week's Monday.

Rank the candidates, then size them — pipe the candidate list (a JSON
array) through both scripts in sequence (directly chainable):
`python3 scripts/rank_candidates.py | python3 scripts/position_sizing.py --total-value <total_value> --cash-start <cash> --concurrent-positions-start <concurrent_positions_start> [--entries-halted] --max-position-pct <position_sizing.max_position_pct_of_account> --max-concurrent-positions <position_sizing.max_concurrent_positions> --min-cash-buffer-pct <position_sizing.min_cash_buffer_pct> --min-top-up-usd <position_sizing.min_top_up_usd> --min-top-up-pct-of-target <position_sizing.min_top_up_pct_of_target> --conviction-pct "high:0.20,medium:0.12,low:0.06" [--top-ups-disabled, when position_sizing.top_ups_enabled is false] --risk-per-trade-pct <position_sizing.risk_per_trade_pct_of_account> --size-multiplier <stop_cluster size_multiplier, 1.0 if none> --max-new-per-day <position_sizing.max_new_positions_per_day> --new-today <N> --max-new-per-week <position_sizing.max_new_positions_per_week> --new-this-week <N> --max-per-sector <position_sizing.max_positions_per_sector> --held-sectors "<sector|sector|...>"`
`rank_candidates.py` sorts by conviction tier first (`high` before
`medium` before `low`), then `risk_flags` count ascending within a
tier (a missing `risk_flags` field sorts last, treated as worst
case), then `pct_below_52wk_high` descending (a missing field sorts
last in its tier) — a high-conviction top-up can end up ranked ahead
of a lower-conviction new entry and vice versa.
`position_sizing.py` then processes strictly in that ranked order,
compounding the running cash/concurrency totals as each candidate is
approved. Pass `--entries-halted` whenever the loss-limit check above
(or a stop-loss/take-profit script failure) halted entries this cycle
— the sizing script then rejects every candidate uniformly with the
standard halt reason and leaves the totals unchanged.

**Log `risk_flags` and `pct_below_52wk_high` as structured fields on
every risk_check entry from this sort — winners and rejections alike**
(the only place this survives, since `pending_proposals.jsonl` is
overwritten daily).

Use the final script's JSON output directly — rather than recomputing
any of it:
- its `results` array: one entry per candidate, in ranked order, each
  carrying `passed`, and depending on outcome: `reason`,
  `position_action: "top_up"`, `dollar_amount`,
  `current_position_value`, `target_size`, `headroom`,
  `concurrent_positions_after`, `cash_remaining_after`,
  `cash_buffer_after_pct`, plus for new entries `sized_by`
  (`"conviction"` or `"risk"` — the dollar size was cut to honor
  `risk_per_trade_pct_of_account`), `stop_pct`, `sector`/`sector_check`
- top-level `cash_remaining_final` and
  `concurrent_positions_after_final`

A **new**-group candidate rejected purely for lack of slots carries
the script's own `"买入后持仓数 (N) 超过
max_concurrent_positions (M) — 本周期名额已被更高优先级的候选占满"` wording, to show it's scarcity, not quality.

**If either script fails to run**, do not guess a result: reject every
still-pending candidate this cycle — log `"stage": "risk_check",
"passed": false, "reason": "rank_candidates.py/position_sizing.py
运行失败 — 本周期未下任何订单,请手动核对"` for
each — rather than falling back to manual computation.

For each candidate, log `"stage": "risk_check"` with that candidate's
`results` entry fields verbatim.

Every `risk_check` entry must include `proposal_date` (copied from the
candidate's `"date"` in `pending_proposals.jsonl` — Step 0's idempotency
key) and, for `direction: "long"`, `risk_flags` and `pct_below_52wk_high`
(for auditing the priority sort). Top-up entries must also include
`"position_action": "top_up"`.

## Step 8 — Buy-side execution

**Execute approved buys:** for every candidate Step 7's sizing
approved (new entries and top-ups), in ranked order, run the exact
same review → live-order-gate → place → confirm procedure as Step 6's
"Execute sells now" (`review_equity_order` first, the same Live-order
gate conditions, the same fill-confirmation and logging shape) — with
one difference: the pre-trade estimate logged alongside each order is
`quote_ask`/`quantity` here (a buy fills near the ask), not the
`quote_bid` used for sells.

Never change `execution.mode` yourself. Every `order` entry must carry
`proposal_date` (same as Step 7's `risk_check` entries) — Step 0's
idempotency check matches against either a `risk_check` or `order`
entry.

## Step 8.5 — Sync the FriesTrader watchlist

Runs right after Step 8's buy execution and before Step 9's logging.
Keeps a Robinhood watchlist named `FriesTrader` (this exact
`display_name`, not `universe.watchlist_name`) holding every stock this
cycle committed to buy. It is add-only and a convenience list: nothing in
this pipeline reads it back, and it never changes a candidate, a sizing,
or an order.

`to_add` = the `symbol` of every Step 8 `"stage": "order"` entry that
has `"side": "buy"` **and** either `"placed": true` (live mode) or
`"would_execute": true` (dry-run mode) — i.e. the buy passed Step 7's
risk checks, the `review_equity_order` review raised no blocking alert,
and it either went through the live-order gate or would have. Both new
entries and top-ups count. Exclude every candidate that was rejected in
Step 7, whose review raised a blocking alert, or whose order was not
placed because the live-order gate was closed in live mode. Sells never
add anything. Use only this cycle's own `order` entries.

If `to_add` is empty, skip this step entirely (no watchlist calls, no
`watchlist_sync` line). Otherwise:
1. `get_watchlists`, match `display_name == "FriesTrader"` to get its
   `list_id`. If there is no match, `create_watchlist` with
   `display_name="FriesTrader"` and use the returned id (note
   `"created": true`).
2. `get_watchlist_items` on that `list_id` for the symbols already on it.
3. `to_add` minus symbols already on the list. If any remain, one
   `add_to_watchlist` call with `symbols`. Symbols already on the list are
   skipped, not re-added.

Never remove anything from the list, and never touch any other
watchlist. This step must never block or fail the run: on any error
(including a permission error on `create_watchlist`/`add_to_watchlist`),
do not retry, log it in the `watchlist_sync` line's `errors`, and
continue to Step 9 as normal.

## Step 9 — Logging

Append every decision to `trade_log.jsonl` — one JSON line each:
`stop_loss`, `take_profit`, `conviction_trim`, `loss_limit_check`, `watchlist_sync` (only if
Step 8.5 ran), `risk_check` (pass/fail,
including Step 7's weekend-gap rejections, buy-gate rejections
(price-gap, extension, wash-sale, sell re-entry lock), and top-up
evaluations), and `order` stages, matching the shape already in
`trade_log.jsonl`/`trade_log_template.jsonl`. Top-up entries must include
`"position_action": "top_up"`.

**Every line — including the final `cycle_summary` — needs a real
`"timestamp"`** (`HH:mm:ss`, e.g. via `TZ='America/Los_Angeles' date +'%H:%M:%S'`
— never guessed), no date prefix. Separate from `"date"`/`"proposal_date"`
— for readability only, never used for idempotency, dry-run count, or
other logic; only `date` and `proposal_date` are mechanical.

When Step 8.5 ran, log one `"stage": "watchlist_sync"` line (before the
final `cycle_summary`):
```json
{"date": "YYYY-MM-DD", "timestamp": "HH:mm:ss", "stage": "watchlist_sync", "list": "FriesTrader", "mode": "dry_run|live", "created": false, "added": ["RNG"], "skipped_already_present": [], "errors": []}
```
`added`/`skipped_already_present` are plain symbol lists (empty if none);
`errors` holds a short message per failed call.

**Always append exactly one final line per run**, even if nothing else
happened:
```json
{"date": "YYYY-MM-DD", "timestamp": "HH:mm:ss", "stage": "cycle_summary", "mode": "dry_run|live", "candidates_considered": N, "orders_reviewed": N, "orders_placed": N}
```
Load-bearing — Step 0's dry-run cycle count depends on this line existing
every run, keyed off `"date"` (distinct dates), not `"timestamp"`.

**After appending, regenerate `trade_log_recent.md`** (full overwrite,
not append) — a short, plain-English recap of today's cycle for a quick
mobile/GitHub read, not another machine format. A `# YYYY-MM-DD`
heading, then prose/bullet sections covering only what actually
happened this cycle (skip anything empty): the loss-limit check result,
including this cycle's computed `net_deposits_usd`;
each held position's stop-loss/take-profit status (symbol, `stop_pct`
used, gain/drawdown, and whether it triggered, fired a tier, sold, or
is just holding); each new-entry/top-up candidate considered and its
outcome in one line (approved and sized, or rejected and why); and any
orders actually placed (symbol, buy/sell, dollar amount); and, when
Step 8.5 ran, which symbols were added to the FriesTrader watchlist. This is a
readable render of what this cycle already decided — no new research,
no re-deciding anything. Convenience view only, not a second audit
trail: `trade_log.jsonl` is still the source of truth, and if the two
ever disagree, trust `trade_log.jsonl`.

### Saving to the repo

Once everything above is written, commit and push. This works whether
the checkout is on `main` or a detached HEAD — don't check which, and
don't try to fix it:
```
git add trade_log.jsonl trade_log_recent.md
git commit -m "Phase B run <date> <timestamp>"
git push origin HEAD:main
```
If the push is rejected, run `git pull --rebase origin main` once, then
`git push origin HEAD:main` once more. If it still fails, stop retrying
and report the exact error in the final summary. The commit stays
local, so it can still be recovered.
**Never** run `git checkout`, `git switch`, `git reset`, `git stash`,
`git merge`, `git branch -f`, or any force-push to "fix" branch state.
In an unattended run these can be blocked by the permission system,
stalling the run with real fills never pushed.

## Hard rules

- Never change `execution.mode` or any `risk_rules.json` value.
- Never call `place_equity_order` unless the live-order gate (Step 6 for
  sells, Step 8 for buys — same conditions) is open at that moment.
- The only account-changing calls besides orders are Step 8.5's
  `create_watchlist`/`add_to_watchlist` on the `FriesTrader` list. Never
  remove items from it or touch any other watchlist.
- A "high conviction" thesis never overrides a failed mechanical check.
- The stop-cluster breaker, daily/weekly loss limits, per-day/per-week/
  per-sector entry caps and risk-based sizing only ever limit buys; they
  never block, delay or resize a stop_loss/take_profit/exit_existing sell.
- If required data can't be retrieved (portfolio, positions, P&L history),
  fail safe — treat the check as failed/halt new entries — and log exactly
  what failed.
- The wash-sale guard (Step 7's buy gate) only ever blocks a buy. It
  must never block, delay, or resize a
  stop_loss/take_profit/conviction_trim/exit_existing sell — a tax
  outcome never overrides risk management.
