# Top N and projection

When the user only asks for a bounded ranking, order by the ranking metric and use `--limit N` in one final query. This includes “前 1 名” and “只显示第 1 名”. Add a secondary sort when ties need a stable order. Skip tie probes and enumeration and pipe the evidence directly into compose. If the user also asks whether a rank is tied, check that rank before compose and respect the chart's requested row count. Include tied members in the chart when the user asks to see them.

```bash
set -o pipefail
hbi data-model query --app <app_id> --dataset <dataset_id> \
  --expr order_count="COUNT({order_id})" \
  --by hotel="group({hotel_name})" \
  --sort order_count:desc --sort hotel:asc --limit 10 \
  --evidence --output json \
  | hbi chatbi compose --app <app_id> --dataset <dataset_id> \
      --select hotel --select order_count \
      --order hotel --order order_count \
      --diagnostics --intent-value '{"requiredOutputs":["hotel","order_count"]}' \
      --input - --output json
```

`--limit N` without `--sort` only truncates. Do not expose technical IDs. If the user requests business attributes plus a ranking metric, put requested attributes first and the ranking metric last. When there are additional requested metrics that are not the ranking metric, project them before the ranking metric. For example, “订单数最高的酒店，列出城市、商圈、GMV” orders columns as hotel → city → business district → GMV → order_count. Use `--select` as a whitelist and `--order` to cover every selected uid; repeat each flag rather than comma-joining values. For a threshold list, the threshold metric remains a requested output: “销量大于 1,800,000 的月份” projects both `month` and `sales`, not only `month`.

未指定返回条数的“哪个 … 最高 / 最低 / 最快 / 最慢”是单数 Top 1，按排名指标降序或升序查询。先探测，在确认唯一后用 `--limit 1` 展示。单行结果本身不是唯一性证据。

### 单数 Top 1 的唯一性必须探测

`--limit 1` 只展示第一行。次级排序（例如 `--sort emp:asc`）仅用于稳定同值成员的顺序。`limitSource=explicit` 和 `answerability.ready=true` 只说明查询上限的来源和证据是否可用于 compose。排名唯一性取决于探测返回的指标值。

未指定返回条数的单数 Top 1，必须先探测并列，再执行最终 query / compose。按探测证据判断是否唯一。

1. 用相同的过滤、分组、指标表达式和排序跑一次只读探测，排名指标作为主排序，显式指定 `--limit 2`。两个或更多成员共享极值时，排在前两行的指标一定同值。两行足够判断是否并列，并列人数由后续查询确定。
2. 若仅返回一行且结果没有截断迹象，或第二行的指标值严格低于（降序）或高于（升序）第一行，已确认唯一，可以用 `--limit 1` 产出最终 evidence 并 compose。
3. 若前两行同值，枚举同值成员。`data-model query` 保留探测所用的过滤、分组、表达式和排序。若同一条命令中的排名表达式是 `--expr order_count="COUNT({order_id})"`，探测值为 5，则加上 `--having "order_count = 5" --limit 1000`。`--having` 的完整条件是一个 shell 参数，其中的 uid 来自该命令的 `--expr`。比率或浮点指标不要用等号硬匹配探测值：改用相同排序的连续同值行读取，或在展示精度下按 `>=`（降序最高）/ `<=`（升序最低）定义阈值。
4. subject query 或无法用 uid 做 `--having` 的派生比较指标，保留相同的过滤、分组、指标和排序，先用 `--limit 1000` 读取开头连续同值的成员。若遇到不同值，已找到并列组的边界，用已确认的并列行数作为最终 evidence 查询的 `--limit`，使 compose 只接收并列成员。
5. 并列枚举的截断口径：返回行数达到本次显式 `--limit`，且最后一行仍是同值成员时，视为可能还有未返回的并列成员；提高 `--limit` 重跑，或无法继续扩大时，在图表和回答中说明已返回的范围及可能还有并列成员。`data-model query` / `chatbi query` 的 evidence 不提供 `total` / `hasMore` / `truncated` 或 `--offset`，不要把列表命令的分页字段套用到它们；只有真正返回这些字段的列表入口才按字段继续分页。降序的同值最高标注「并列第一」，升序的同值最低标注「并列最低」。

并列的数值直接使用探测 query 返回的结果，不要自己估算或改写。探测 query 是只读诊断，不需要 compose。最终 evidence 仍必须原样 pipe 给 compose。对于需要核实并列的请求，若只有 `--limit 1` 的证据，或 `--limit 2` 只返回一行且标明结果被截断，说明并列尚未核实。

“全部 / 每个 / 列出所有 / 哪些 / 有哪些” is not Top N. They request every matching item unless the user gives a number, page, or other bound. For a final ChatBI threshold/list query with no count, use `--limit 1000`, not the default 10. `data-model query` / `chatbi query` do not return `total` / `hasMore` / `truncated` or an offset: treat "returned rows == explicit limit" as possibly truncated and state the returned scope, or raise the limit. Only list commands that actually return those fields may page by them. Do not use unbounded `--all`.
