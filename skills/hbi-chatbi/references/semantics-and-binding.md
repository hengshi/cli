# Semantic binding

root context 的 `fields` 与 `metrics` 是事实来源。relation hint 只用于判断应该扩展哪一个 relation，不是完整 schema。需要 relation 字段时：

```bash
hbi chatbi context --app <app_id> --dataset <dataset_id> \
  --relation <relation_dataset_id> --delta --output json
```

root reference 写 `{field}`；relation reference 使用 `relationDetails.fieldReference`，不得把 `joinDatasetId` 当 HQL 前缀。

## 已保存指标之间的运算

根 `metrics[].fieldName`（如 `{metricA}`）可以作为单独指标轴直接引用，但不能直接参与算术，也不能再套聚合或 `CALCULATE`：`{metricA}-{metricB}` 会被 compose 判为指标轴不是聚合，`sum({metricA})-sum({metricB})` 会报嵌套聚合，`calculate({metricA}-{metricB})` 可能报预计算列不存在。需要对两个已保存指标做差值、合计或比率时，从 context 读取两个指标的 `expression`，各自原样展开后用运算符连接，并保留相同的 `--where` 过滤，例如：

```sql
diff=(sum({库存}) FILTER (WHERE {日期} = CALCULATE(max({日期})))) - (sum({库存}) FILTER (WHERE {日期} = CALCULATE(min({日期}))))
```

只有单个指标本身可以直接写 `{metricA}`；任何算术输出都要用 `--expr-label` 给出业务名称。只有已保存指标的 label 和 expression 都匹配用户所问度量时才使用该保存指标；否则直接从原始字段计算，绝不能拿其他指标代用（例如用规模指标代替份额/数量字段）。

用户请求的实体名若与 root field 的 `fieldName` 或 `label` 精确匹配，优先绑定该 root field，即使它是数字 ID 或编码字段。relation 上的展示字段只有在用户明确说“名称/name/店铺名称/商品名称”等展示属性，或 root 没有精确实体字段时才替代。例如用户问“哪些店铺”且 root 有“店铺”字段，不要自动改成 relation 的“店铺名称”。

按实体分析时要区分身份键与展示名称。若 context 暴露了同一实体的 ID/编码和关联名称，且 source contract 没有保证名称唯一，应以 ID/编码保留查询粒度，尤其是同时按月份分组、比较目标值或使用 `--having` 时；不能只按可能重复的名称聚合，否则不同实体会合并。名称可用于展示，但名称可能重复时，结果还要保留 ID/编码或其他区分信息。按目标值筛选分组结果时，应在实体 ID 与请求时间粒度上分别聚合实际值和目标值，再在同一粒度用 `--having` 比较（例如 `sales > target`），不能先合并同名实体再比较总额。

当 root 实体字段只有代码/编号/ID（字段 label/description 说明是“代码”“编号”“ID”）而关联数据集提供可读名称，且用户问的是实体列表/排行（例如“哪些产品/客户”“前 N 个”“列出……”），输出同时保留可读名称和代码/ID，不要只返回裸代码；但 root 已经有可读名称字段时直接用名称，不要再额外加代码/ID，除非用户明确要求代码或特定字段。过滤日期和 helper 字段不要放进最终 `--select`/`--order`。

实体名称和代码必须保持独立列，不要把名称和代码用 `concat` 拼成一列（`concat` 只用于把一个分类层级的一个维度拼成单标签）。当数据集字段或 chatDesc 区分父/主实体和子/明细单元时（字段 label 以“主/父”开头或含 main/parent，对照全称/子单元名称），优先使用父/主实体名称而不是完整法定名称或子单元名称；聚合/计数问题默认按父/主实体分组、合并子单元（除非用户明确问子单元），并按父/主实体代码去重计数；如果父/主实体代码只存在于关联数据集，必须展开 relation 使用其父/主代码，不要统计 root 的子/明细代码。记录、历史和明细清单类问题必须保留子/明细行，不要折叠成一个父实体行；root 只有代码的记录/历史清单先投影 root 明细代码再投影关联父/主名称。其他情况下使用数据集正常的实体名称字段，不要擅自用简称替代完整名称。普通筛选表、flag 表或单实体属性查询不要额外投影实体代码/ID 列（除非用户要求代码、root 只有代码/ID，或下面的独立事件/异常清单规则适用）。root 数据集只有代码/ID 没有可读名称、relation 提供展示名称时，实体列表/排行先投影代码列再投影名称列；root 已有可读名称加代码时，实体/事件清单按问题顺序或先名称后代码投影，单实体属性查询不要额外投影实体代码列。分类编码字段直接按原始编码字段分组，不要用 `if()` 把编码映射成文本，除非用户明确要求标签文本。独立实体事件清单如果只返实体加事件日期/状态而没有其他指定属性，即使 root 已有可读实体名称也必须同时带实体代码，按“名称、代码、事件日期/状态”顺序投影；如果问题还问了事件日期/状态之外的具体属性，不要套用这条，保留正常/完整实体名称且不要把代码或事件日期加进输出列；异常清单（哪些对象缺少/没有…、差异/异常明细）带实体代码、名称和每条实体的明细记录数（如明细代码 COUNT，不是缺失/匹配上的关联记录数）。按时长/年限阈值筛选时，先取每个主体全部记录的最早起始日期，保留至少有一条 active 记录（结束/离职日期为空）的主体（除非用户问历史/所有/已结束主体），按起始日期阈值过滤（如 `start_date <= latest_date - N years`），投影主体和原始起始日期，不要计算或展示时长。

按实体展开的分布问题（“按/各/每个 X 统计……是多少？哪家/哪个最高/最低？”）要输出全部分组并按指标排序，不能用单数 Top 1 压成一行；问题同时要总体汇总/变化和分类明细时，两张图都要产出（总体在前，明细在后）。问题同时问“有多少 X”和“分别有哪些/是什么”（包括多个渠道/状态分别有哪些）时，用一张每个实体一行的表（行数即计数），投影实体名称和各渠道/状态的 0/1 标志（条件聚合如 `max(if(condition,1,0))`），覆盖任一渠道/状态命中的全部实体；不要加实体代码列，不要先单独出计数 KPI，也不要拆成按渠道的多张列表图。

每个显式 literal 分开处理。地点已命中一个 relation，不表示另一个裸露组织/品牌/成员也属于该 relation。对未标注的组织或实体，先检查其他 relation hint 的直接名称字段，再考虑 group/brand/type。不得用行业常识把用户文本改为邻近分类值。

在澄清前，对每个未绑定的命名 literal 运行：

```bash
hbi data-model value-search --app <app_id> --dataset <dataset_id> \
  --exact --query "<原始 literal>" --output json
```

只有 context 已确定候选字段时才能加 `--candidate-field`。省略它会进行有界、程序化的文本字段等值探测；返回的 `schema` 是可直接用于 query 的真实匹配字段。复合名称必须整段搜索，例如 `华住托管`，不能先搜“华住”再把结果绑定到酒店集团。

exact 没有 canonical match 时，代码/编号类 literal 先尝试一次 `value-search --prefix`（如 `600519` → `600519.SH`），再对**同一整段原始 literal**运行一次普通 `value-search`；结果 `coverage=partial` 只表示被截断，不是不存在。若它返回 canonical `schema` 与 `value`，用该完整 value 作为最终等值条件。普通 fuzzy `value-search` 的 `unmatchedQueries` 仅表示候选查询未命中，绝不是 absence evidence。

若两次 value-search 都未给出 binding，但 relation hint 中存在与 literal 后缀语义一致的候选字段，先扩展该 relation detail，再做一次有界候选 query。只允许移除 literal 与目标 field label **共同结尾**的通用分类后缀，并要求剩余词干与一个完整候选值完全相等；不得拆词、做包含匹配或按行业常识挑选候选。例如 `华住集团` 对 relation field `酒店集团`，可验证候选完整值 `华住`，但不能把 `华住托管` 任意截成 `华住`。

```bash
hbi chatbi context --app <app_id> --dataset <dataset_id> \
  --relation <relation_dataset_id> --delta --output json

hbi data-model query --app <app_id> --dataset <dataset_id> \
  "COUNT({known_non_null_field})" \
  --by "candidate=group({{relation_dataset_id}}.{candidate_field})" \
  --sort value:desc --limit 100 --output json
```

`known_non_null_field` must be replaced with a field from the already-read root/relation
context (for example an order id); the backend rejects `COUNT(*)`; use a real field unless a real query has
already verified that the current backend accepts it.
候选 query 必须带上已绑定的时间和其他范围条件；只有一个完整候选通过词干全等时，才可在最终 evidence query 中用该 relation `fieldReference` 加等值 `--where`。多个候选、没有候选，或最终 query 无法执行时才澄清。

若 field description 明确说明“未特别说明时使用本字段”或同义约定，它高于字段名直觉，是默认时间口径。GMV、支付金额、支付完成、订单数、入店、离店等指标或事件词不能覆盖这个默认声明；所有日期 filter、period comparison 和时间 `--by` 都使用默认时间字段。若没有这种语义证据且只剩一两个合理时间字段，分别运行最小 query；在有结果能够回答时停止，不要先澄清。

## 时点 / 非可加指标（snapshot / semi-additive）

库存、库存数量/金额、余额、存款、贷款余额、人数、在职人数、门店数、存量、期末值、市值/规模等是时点或快照型指标。同一实体在多个日期会重复出现，跨日期 `sum` / `avg` / `count` 会把多份快照重复计算；库存 11 个日期各 1,100 时，跨日期求和得到 12,100 是错误口径，不是当前库存。

- **识别**：指标名或 field description 含库存、余额、人数、门店数、存量、期末、时点、快照、截至等词；或同一实体在多个日期重复出现、指标值不应随日期累加。名称不显式含这些词时，也按字段描述和业务语义判断；无法确定时宁可澄清，不要跨日期求和。
- **用户未指定日期**：
  1. field description 有默认时间口径时按它；
  2. 否则取该指标在数据中的最新可用日期（“当前/最新/现在”同样映射到最新日期）；
  3. 日期确实无法确定（多个候选时间字段、业务日期与库存日期并存）时，按结构化澄清契约先问日期，一次问全相关槽位。
  答案必须写明采用的日期；不要静默跨日期求和。
- **用户指定日期**：按该日期过滤，返回该日期的快照。
- **用户指定期间**（年/季/月/截至某日）：取期间末或期间内最新快照，并说明日期；不要对期间内所有日期求和。若当前 HQL/工具无法表达 period-end / lastchild，退回逐日期结果或澄清，不能求和代替。
- **用户明确要求按日期**（“按库存日期/逐日/趋势”）：保留日期维度，输出每个日期的快照值，不要压成单值。
- **维度可加性**：同一日期内的仓库、商品、分类等维度可以正常分组或汇总；时点指标只在时间维度上不可加。人数、门店数等 distinct 类指标即使在同一日期，跨维度相加也可能重复，按业务口径去重。
- **示例**：库存表有 11 个库存日期，同一分类每天 1,100。问“厨房电器库存数量” → 取最新库存日期并回答 1,100；问“按库存日期看厨房电器库存” → 输出 11 行；问“2024 年库存” → 取 2024 年期间末/期间内最新快照并说明日期。

最终 query 必须覆盖每个时间、地点、命名成员、组织/品牌、指标和分组。单一命名实体是 `--where` 约束，不是 `--by` 维度，除非用户明确要求按它展开。每个 `--expr`、`--by`、`--sort`、`--having` uid 使用短 ASCII 标识符；普通维度使用 `group(...)`，时间维度使用实际 HQL。uid 只是查询身份，不是展示名：派生公式没有数据集 label，必须用 `--expr-label UID=TEXT` 提供用户语言的可读名（见 [period-comparison.md](period-comparison.md) 的“输出显示名”）。成员比较在 query 中以条件聚合和 `--having` 完成，不要将多行结果留给回答文本自行比较。
