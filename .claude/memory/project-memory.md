# FriesTrader 项目记忆

这份文件由 `CLAUDE.md` 导入。只放长期稳定的项目知识，不放每日运行状态。
运行状态（最近一次 Phase A/B 的结果、熔断情况、账户数字）要现读，例如 `tail -n 5 trade_log.jsonl`，或 `git show <commit>:pending_proposals.jsonl`。

## 项目概况
- 三个阶段：
  - **Phase A**（太平洋时间约 14:36）：扫描候选、搜新闻、写 thesis，覆盖写入 `pending_proposals.jsonl`。
  - **Phase B**（约 06:36）：读取提案，做风控和仓位计算，下单（实盘），写入 `trade_log.jsonl`。
  - **Phase C**（盘中）：只检查止损和止盈，只卖不买，不搜新闻。
- 指令文件：`PHASE_A_TASK.md`、`PHASE_B_TASK.md`、`PHASE_C_TASK.md`；规则：`risk_rules.json`；设计文档：`doc/`。
- 调度器在仓库外，本仓库只包含脚本和数据。

## 数据与脚本
- 新闻来源：Phase A 用网页搜索（WebSearch），没有固定的新闻 API 或 RSS。引用最多的是 finviz.com 这类聚合站，和“优先一手来源”的要求有差距。
- 账户快照：Phase B 调用 `get_portfolio` 记录；Phase C 不记录账户数字。
- 止损集群熔断（`scripts/stop_cluster.py`，配置在 `risk_rules.json` 的 `loss_limits.stop_cluster`）：
  - 最近 4 个交易日内有 4 次及以上止损，即形成集群（2026-12-17 起由 3/5 次放宽，见 `risk_rules.json`）。
  - 距最近一次止损不满 2 个交易日，禁止新开仓和加仓。
  - 之后若集群仍在窗口内，新仓金额乘以 0.5。
  - 只影响买入，卖出不受影响。
- 仪表盘：`python3 dashboard/build.py --open` 生成 `dashboard/dist/index.html`（已加入 .gitignore）。
  - 某天的 Phase A 运行显示在下一个交易日下面。
  - Daily 视图的 Phase A 日期只能从 `risk_check` 行的 `proposal_date` 取。止损/止盈订单行的 `proposal_date` 是当天，不能用。
- 已知文档不一致：`doc/04-新人上手与全面解读.md` 写的新闻检索预算是 30，`risk_rules.json` 里是 40，以 `risk_rules.json` 为准。
