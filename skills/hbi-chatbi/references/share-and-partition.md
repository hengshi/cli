# Share and partition-share

先判断分子与分母是否位于最终 `--by` 的同一粒度。

同粒度占比使用一条条件聚合 evidence query。公共时间、地点和实体筛选放入 `--where`；只有分子独有成员条件留在 `IF(...)` 内。若后端支持窗口总计，可以直接把分母写成当前分组全集，例如 `share=sum({zzc}) / sum(sum({zzc})) over ()`，这样不会引入额外的 partition-key 列；先确认该表达式在当前数据集可执行。窗口写法不可用时再用条件聚合或 partition-share。优先用当前筛选范围的分子/分母字段计算占比，不要直接投影可能已四舍五入的预计算占比字段（除非它是当前唯一可用来源）；分母为 0 时返回 `NULL`。最终只输出 ratio（以及展示实体列），不能把原始分子金额当作占比，也不能输出分子、分母或在文本中相除；即使是“按X拆分规模/金额，各X占比多少”的表述，也只投影分组维度和占比列，不要额外带原始金额/规模列，也不要先单独 compose 一张原始规模图。注意“分布 / 拆分”未出现“占比 / 份额 / share”时要求的是原始指标的分组结果，不是占比。

占比列采用派生比率的百分比口径。下列示例使用默认的两位小数，正文按同一 evidence 换算。格式规则见
[display-format.md](display-format.md) 的“派生比率的默认百分比”。

```bash
set -o pipefail
hbi data-model query --app <app_id> --dataset <dataset_id> \
  --expr high_end_share="SUM(IF({hotel_type} = '高档型', 1, 0)) / COUNT({order_id})" \
  --expr-label high_end_share="高档型订单占比" \
  --where "{city} = '上海市'" --evidence --output json \
  | hbi chatbi compose --app <app_id> --dataset <dataset_id> \
      --select high_end_share --order high_end_share \
      --format 'high_end_share={"percent":"%","decimal":2}' \
      --diagnostics --intent-value '{"requiredOutputs":["high_end_share"]}' \
      --input - --output json
```

订单去重时使用 HQL `distinct_count(...)`，不要写 SQL `COUNT(DISTINCT ...)`。

跨粒度占比（例如按商圈、品牌展示，但分母只按商圈）使用 `partition-share`。两条 evidence query 必须有相同的 `--where` 和 `--having`、相同单一 metric、无排序，且真实行数小于 `--limit`；否则不能计算。

所有分母 `--by` uid 都是分区键，必须逐个传给 `partition-share --partition-key`。例如分子按 `month,district,brand`、分母按 `month,district` 时，必须传 `--partition-key month --partition-key district`，不能只传其中一个。

不要只在分子 `--where` 添加品牌/成员条件而分母不加：这会违反相同 filters 契约。若给分子与分母同时加该条件，分母的业务含义也会变成“所选成员总额”，不再是全体份额；先确认这是否仍符合用户问题。`partition-share` 失败时不得退化成把每个成员变成独立条件聚合列；用户要求逐成员行时，最终 evidence 必须保留贡献维度并以 `partition-share | compose` 结束。

```bash
set -o pipefail
hbi data-model query --app <app_id> --dataset <dataset_id> \
  --expr order_count="COUNT({order_id})" \
  --by district="group({district})" --by brand="group({brand})" \
  --where "<same filters>" --limit 100 --evidence --output json \
  --write-output /tmp/chatbi-numerator.json

hbi data-model query --app <app_id> --dataset <dataset_id> \
  --expr order_count="COUNT({order_id})" \
  --by district="group({district})" \
  --where "<same filters>" --limit 100 --evidence --output json \
  --write-output /tmp/chatbi-denominator.json

hbi chatbi partition-share --app <app_id> --dataset <dataset_id> \
  --numerator /tmp/chatbi-numerator.json \
  --denominator /tmp/chatbi-denominator.json \
  --partition-key district \
  --numerator-value order_count --denominator-value order_count \
  --output-value order_share --output json \
  | hbi chatbi compose --app <app_id> --dataset <dataset_id> \
      --select district --select brand --select order_share \
      --order district --order brand --order order_share \
      --format 'order_share={"percent":"%","decimal":2}' \
      --diagnostics --intent-value '{"requiredOutputs":["district","brand","order_share"]}' \
      --input - --output json
```

Numerator must contain the partition key plus a contribution dimension; denominator must group by exactly that key. Do not edit the evidence files. Only the two job-local `/tmp` evidence files are permitted writes.

当问题的展示主语是“每个月 / 按月的市场份额”，time bucket 是第一列。分子按 `month,province,brand`、分母按 `month,province` 时，终态必须为：

```bash
set -o pipefail
hbi chatbi partition-share ... --partition-key month --partition-key province \
  | hbi chatbi compose --app <app_id> --dataset <dataset_id> \
      --select month --select province --select brand --select share \
      --order month --order province --order brand --order share \
      --format 'share={"percent":"%","decimal":2}' \
      --diagnostics --intent-value '{"requiredOutputs":["month","province","brand","share"]}' \
      --input - --output json
```

跨数据集占比或拼接如果涉及的两个数据集不在同一个数据模型（没有模型关联关系），不能在一张图里完成：不能写 `{{其他数据集}}` 引用，也不能用 `hbi chatbi combine`、手算或文本表格把两边合并成一张结果。底层图表和仪表盘不支持跨模型作图，必须提示用户先在数据模型中建立关联关系再问数；同时分别对每个独立数据模型查询并分别 compose 成独立图表，保持用户要求的列结构、粒度和合计行，不要在正文或文本表格里拼合并跨模型结果，并说明它们不能合并。合计与增幅口径同 `scope-and-context.md`「同源一致与候选值隔离」：只对可加指标按明细加总，整体增幅用同一模型、同一筛选范围的总变化量除以基期总量（缺基期先补查同源数据），不能累加各品类增幅。`hbi chatbi combine` 仅可用于同一数据模型内的多个 source 查询定义（CLI 会逐项执行 sources 查询，见 `SKILL.md`「查询与 compose」），后端会拒绝跨模型来源。
