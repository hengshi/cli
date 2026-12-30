# Fixed period and projection

## 结构化时间窗口（首选）

需要相对时间窗口时，优先给 `hbi chatbi run` / `run-batch` 或 `hbi data-model query` 传 `timeScope`（命令行是
`--time-scope '<json>'`；批量 JSON spec 中字段名是 `timeScope`），不要手算日期区间。CLI 会以字段元数据校验日期字段，按数据锚点
计算半开区间 `[start, endExclusive)`，把它注入 query `where`，并在返回中回显 `resolvedPeriod`：

```json
{
  "field": "日期",
  "period": {"kind": "lastComplete", "unit": "month", "count": 3},
  "anchor": {"date": "2026-12-15", "source": "persistedDataRange"}
}
```

- `field`：root 数据集真实 date/time 字段名（不能用 label 或月份字段替代）。
- `period.kind`：
  - `latest`：最新可用字段粒度桶（快照/最新日期）。
  - `previous`：数据锚点所在期间之前的第 `count` 个期间；`{"kind":"previous","unit":"day"}` 即昨日/上一日。
  - `lastComplete`：截至最新完整期间的 `count` 个完整期间；`count` 默认 1，排除未完结的当前月/季度。
  - `lastYears`：近 `count` 年年度桶，包含最新年度（允许 YTD）。
  - `currentToDate`：当前期间起始日至最新可用数据日（例如本月 1 日至最新日期）。
- `unit`：`day` / `month` / `quarter` / `year`。
- `anchor.date`：数据最新日期，不是墙上时钟；`anchor.source` 必须如实标明：
  - `persistedDataRange`：来自 context 字段 `dataRange.max`，仅作为持久化 hint；
  - `freshProbe`：已用只读查询确认最新值；
  - `explicit`：用户明确给出。
- 可选 `grain`：字段值本身就是月/季/年桶时显式设为 `month`/`quarter`/`year`；默认 `day`。
  低于字段 grain 的期间单位会被拒绝。
- 时间桶与数字分量要分开：`day()` / `date()` / `week()` / `month()` / `quarter()` / `season()` / `year()` / `hour()` / `minute()` / `second()` / `ms()` / `millisecond()` / `trunc_*` 返回截断后的时间值，可作为时间桶轴；timestamp 字段可以按 `yyyy-MM-dd HH:mm:ss.SSS` 粒度分桶，最小支持到毫秒。`dow()` / `dom()` / `doy()` / `hod()` / `moh()` / `som()` / `extract_*` / `yoy` / `qoy` / `moy` / `woy` 返回数字分量，是普通数值维度，不是 time bucket，也不能满足上期对比的时间桶要求。

手算 `--where` 只用于没有结构化时间窗口可用的复杂过滤或不支持该类字段/表达式时；其余规则见下文。

先判断日期的语义：如果用户只用日期限定一个报告期，而没有问“按月/每天/趋势/哪个期间”，日期是 filter，不是 chart 列。“过去 N 天/月/年”“近 N 期”“2023 年”“截至某日”都只是报告窗口；它们本身不构成时间序列。

时点/快照指标（库存、余额、人数、门店数、规模、份额、数量等；chatDesc 标注快照/时点/最新报表月）的期间语义是“期间末/期间内最新快照”，不是期间内所有日期求和；用户未给日期时取最新可用日期并说明，查询必须先过滤到该最新日期/最新报表月，再按需求聚合或分组。跨实体的“最新”快照必须用数据集全局最新日期显式 `--where "{date} = '<global latest date>'"` 过滤，不能用每个实体各自的 max 日期、每组 `FILTER (WHERE date = CALCULATE(max(date)))`，也不要给最新日期缺失的实体回填更早日期；最新日期 Top N 排行只包含该全局最新日期有记录的实体，缺失的实体直接排除。最近一年日期范围列表的下界严格晚于 `latest_date - 1 year`，排除正好一年前的边界日期。数据集提供显式期间字段（如 `月份`/`期间` 字段）时，月度趋势/汇总优先按该字段分组。详见 [semantics-and-binding.md](semantics-and-binding.md) 的「时点 / 非可加指标」。

“近 N 个月/天”默认指截至最新完整周期的 N 个完整期间：如果最新数据日期落在尚未结束的当前月，排除该不完整期间并在回答里说明（例如最新日期 `2026-12-15` 时，近 12 个月是 `2025-12` 至 `2026-11`）；只有用户明确要求包含当前/滚动期间时才纳入。未给具体日期的“季度”/季度指标默认取最近一个完整报表季度，排除未结束的当前季度（例如最新 `2026-12-15` 取 2026 Q3，截至 `2026-09-30`），除非用户明确问当前季度累计。筛选分类值时直接使用 context/数据/value-search 返回的原始 literal 值，不要自行简化或编造不存在的类别标签。“近 N 年”按年度桶从 `最新数据年份 - N + 1` 到 `最新数据年份`，最新年份可包含截至最新日期的 YTD 数据；年度/季度桶默认包含最新数据年份/季度，即使未完结（除非用户要求完整年/完整季度）。相对日期以最新数据日期为锚点：上一日/昨日是数据中最新日期的前一日（如最新 `2026-12-15` → `2026-12-14`），不是按墙上时钟猜测；context 字段若带有向量化任务持久化的 `dataRange: {min,max}`，它可作为最早/最晚日期和数值范围的第一提示，但不是实时值：存在时优先参考，问题关键边界用查询 evidence 复核，缺失或当前过滤改变范围时用只读查询探测；本期以及与期末/当前快照一起出现的“期间”使用截至最新数据日期的最新报表期间（例如当前月 1 日至最新日期），不要静默扩大或收窄；只有单独问流量/累计合计且没有本期/期末锚点的“期间”才使用全部可用数据范围。当前快照分布/明细同时包含时点指标与期间发生额/费用类字段时，整条查询过滤到最新日期（期间发生额按当前报表期间），不要跨历史日期求和。时点/快照指标仍按“最新日期/期间末快照”口径。

chatDesc / 字段描述中的交叉项规则必须遵守：`其中：...`、小计等交叉标记不能与主类相加，总体合计/趋势/排行默认排除它们，除非用户明确只问该项。问题同时包含两个不同分析（如总体汇总/变化 + 分类/实体明细，或 Top N 排名 + 哪些实体变化最快）时，要按提问顺序分别 compose 两张图：总体 KPI 或 Top N 在前，明细/变化排名在后；不要省略或合并第一个分析。变化/环比/趋势未说明变化指标时默认用增长率，不要因此要求澄清。Top N 图只投影实体列和排名指标，过滤日期和 helper 字段不进 `--select`/`--order`。差异/异常 KPI 表（差异/缺口/是否异常/未确认）在金额和比率后按顺序追加总记录数、actual > base（如确认 > 申请）的 over 记录数、actual < base（如确认 < 申请）的 under 记录数；顺序固定为总数、over、under。问题要求按多个维度拆分/统计/排查/看 Top N（`按A、B`）且 context 中这些字段都存在时，在同一张表里按命名顺序组合这些维度，不要拆成多张图或要求澄清；`按A或B` 或明确要求分别按各维度时不要澄清，按命名顺序为每个维度分别 compose 图表（第一个命名维度在前）；问题含 `排名` 且在 `按` 后列出多个维度（如 `按A、B看…排名`）时，绝不把多个维度合到一张排名表，按命名顺序为每个维度分别 compose 图表。问题未说明变化指标时默认增长率；下降/减少额用基期或上期值减最新值（下降为正），增长/增加额用最新值减基期值。同一分组问题里的多个指标（如“规模、份额和只数分别多少”）保留在同一张图。询问某实体在管/持有的产品明细时按产品维度分组，只有用户问合计/汇总时才汇总为一行。按分类层级（一级至三级分类等）作为一个维度时，用 `concat(一级, ' / ', 二级, ' / ', 三级)` 合并为单个标签。

取期末值时优先用明确的日期边界（例如 `{date} >= '2026-08-31' AND {date} < '2026-09-01'`；日期/时间字段上的单日 `{date} = 'YYYY-MM-DD'` 也会被 CLI 规范为半开区间），不要用 `DAY()` 猜日号：HQL 的 `DAY()` 是 `TRUNC_DAY` 的别名，返回截断后的日期；取 1–31 的日号要用 `DOM()` / `EXTRACT_DAY()`。详见 hql-expert 的 `function_reference.md` 的「Time function aliases」。

固定期间 KPI 只投影请求指标：

```bash
set -o pipefail
hbi data-model query --app <app_id> --dataset <dataset_id> \
  --expr sales="sum({sales})" \
  --where "{date} >= '2023-09-01' AND {date} < '2023-10-01'" \
  --evidence --output json \
  | hbi chatbi compose --app <app_id> --dataset <dataset_id> \
      --select sales --order sales \
      --diagnostics --intent-value '{"requiredOutputs":["sales"]}' \
      --input - --output json
```

固定期间 Top N 或实体比较投影实体和请求指标；不要因 query 使用日期 filter 而选择日期列：

```bash
set -o pipefail
hbi data-model query --app <app_id> --dataset <dataset_id> \
  --expr sales="sum({sales})" \
  --by brand="group({brand})" \
  --where "{date} >= '2023-01-01' AND {date} < '2023-02-01'" \
  --sort sales:desc --sort brand:asc --limit 10 --evidence --output json \
  | hbi chatbi compose --app <app_id> --dataset <dataset_id> \
      --select brand --select sales \
      --order brand --order sales \
      --diagnostics --intent-value '{"requiredOutputs":["brand","sales"]}' \
      --input - --output json
```

只有以下情形才在固定期间 query 中选择时间：

- 用户明确要求显示日期、期间或按时间拆分；
- period comparison（此时读 `period-comparison.md`）；
- 时间序列、按时间展示的 share。

`--having` 中的阈值指标仍是用户请求的 output：“销量大于 X 的月份”至少选择 `month, sales`。但只问“某月销量是多少”时，不要为了 filter 或 helper 暴露额外的日期、当前值或基期值。

“哪些 / 有哪些 / 哪些店铺在哪些月份 / 每个”这类 threshold/list 没有数量上限时请求全部匹配项，不是 Top 10。最终 query 显式使用有界大 limit（例如 `--limit 1000`），并按请求实体维度、时间维度、阈值指标、目标/阈值指标的顺序投影。

先用 compose 列白名单表达展示契约：

- `--select` 保留最终 query 的每个 `--by` 分组和用户需要的指标；
- `--order` 覆盖每个 selected uid，顺序按问题展示主语，不复制 query 的 `--by` 顺序；
- 排名或计算 helper 只有在用户要求展示时才进入 compose。

用户明确要求的列名、列顺序和单位属于投影契约：`requiredOutputs`、`--select`、`--order` 保留请求列和顺序，轴名用 `--expr-label` / `--by-label` / `--measure-label` 保留请求列名含单位（例如 `发行份额(亿份)`）。显示单位换算和请求标签写法见 [display-format.md](display-format.md)；候选绑定与正文/表格同源见 [scope-and-context.md](scope-and-context.md#同源一致与候选值隔离)。
