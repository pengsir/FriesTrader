# FriesTrader — 给 Claude 的项目说明

这是一个自动交易流水线（实盘 `mode: live`，会真的下单）。开始工作前先读下面导入的项目记忆：

@.claude/memory/project-memory.md

规则：
- 不要改 `risk_rules.json` 的数值，也不要把 `dry_run` 改成 `live`，除非用户明确同意。
- 不要替用户下单、卖出或取消订单。
- `pending_proposals.jsonl` 由 Phase A 每次整体覆盖，不要手工编辑；历史在 git 里。
- `trade_log.jsonl` 只由 Phase B / Phase C 写入。
- 不要把每日运行状态写进记忆文件。需要最新状态时，直接读取数据文件或 git 历史。
