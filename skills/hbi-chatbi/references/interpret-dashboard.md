## Interpret the current dashboard

当 runtime manifest 含 `selectedDashboard` 且用户要求解读当前仪表盘时，先读取服务端授权的有界结构摘要：

```bash
hbi chatbi dashboard-context --app <dashboard_app_id> --dashboard <dashboard_id> --output json
```

该摘要给出仪表盘标题、整体解读指导、图表 inventory（含每个图表的 `interpretation` 解读指导）与筛选器 inventory，但不复制完整布局或运行时 options。
筛选器 inventory 的 `filters[]` 包含有界的 `uid` / `id` / `title` / `type` / `field` / `granularity` / `value`。`filterCount` 给出当前可见的筛选条件总数：仪表盘本地条件，加上能读取到的应用全局条件（不含参数控件、展示按钮）；读取不到应用全局条件时只包含仪表盘本地条件，并带 `filtersUnavailable: true`。`filters[]` 最多 32 条，另有约 7,500 字节的 filters 总预算；超限时先移除 `value` 再截短清单，`filtersTruncated` 为 true，回答中不得把提示当作完整清单或完整值。标量字符串 `value` 最多 256 字符；数组最多 20 项；复合值有序列化上限，超长会转为截断字符串。`value` 是保存的默认/选择值；日期条件可能以保存条件中的日期常量（例如 `2026-08-15`）给出；选择器保留 `{"type":"dynamic","value":"TRUNC_MONTH(TODAY()-1)"}` 这类形状，它不是前端求值后的当前展示值。动态与静态混合的日期条件（例如 `between(... now ...)`）也整体标为 `dynamic`，不会只暴露其中一个静态端点；不得把其中的静态日期当作完整范围。`granularity` 是日期粒度（例如 `month`、`week`），不是日期值，回答中不得把 granularity 当作筛选日期。`element chart query` 在严格模式下会应用同一组仪表盘与应用全局保存条件。
指标主题域图表（`measureSubjectId` 非空，包括动态主题域 KPI）的 `charts[]` 额外给出保存的轴绑定 `axes[]`；普通图表仍走 `dataAppId` / `datasetId`，不含该字段。`axes[]` 只包含 `axisName` / `kind` / `fieldName` / `fieldType` / `op` / `label` / `labelOrigin` / `measureSubjectId` / `sourceMeasureId` 这类标量字段，不包含布局、formatter 或数据值；每图最多 32 条，超出时只保留前 32 条并带 `axesTruncated: true`，此时不得把列表当作完整绑定。优先复用这些绑定：指标 key 取 `kind=measure` 轴的 `op`（静态指标与 `sourceMeasureId` 同值；动态主题域为字符串 key），不要取 `measureSubjectId`；维度绑定按轴的 `kind` 取：`kind=function` 用 `op({fieldName})`（例如 `group({...})`、`year({订单日期})`），`kind=formula` 且没有 `fieldName` 时用 `op` 里的完整 HQL。只有绑定缺失或用户明确换了维度时，才用 `hbi chatbi context --subject <measureSubjectId> --query "<指标短语>" --output json` 收窄候选；不要用 `scope-candidates` / `model-candidates` / `hbi search` 或反复读取整份 subject context 来重新发现图表已经绑定的指标。

操作（authoring）模式下问数同样走这条链路；`compose` 产出的图表可以继续作为后续操作步骤（例如添加到仪表盘）的输入。

复用 `axes[]` 重新 query 时，把轴上的业务名通过 `--by-label` / `--measure-label` 写回新命令，例如
`--by-label org="组织" --measure-label revenue="营业收入"`。轴名优先取 `labelOrigin`（服务端解析的字段/指标名），
其次取 `label`；`label` 等于 `fieldName` 或是一串 hash 时不要当成展示名。否则表格表头和图例会回退到 uid 或字段 hash。

根据 inventory 对每个与问题相关的持久化图表执行：

```bash
hbi element chart show <chart_id> --dashboard <dashboard_id> --app <dashboard_app_id> --output json
hbi element chart query <chart_id> --dashboard <dashboard_id> --app <dashboard_app_id> --output json
```

- `selectedDashboard` 是整盘读取的服务端权限边界；scope 里的 `applications` 是看板图表实际读取的数据包（服务端推导），可用于新的分析；clientContext 中的当前筛选值只是有界 view hint，不能扩大 app、dashboard 或 chart 范围。
- 已保存图表查询（`element chart query`）默认使用 `--filter-mode strict`：CLI 会按保存态把仪表盘和应用全局筛选条件展开成该图表的 `outerWhere` 后取数，与仪表盘快照使用同一组保存条件。任一适用筛选器无法解析，或应用全局条件无法读取（403/404）时，命令会报错，不得改用全量数据继续回答；只有明确需要「图表自身保存的 options」时才使用 `--filter-mode off`，并在回答中说明哪些保存条件未应用、查询实际使用的数据范围。存在非空 `filters[]` 或 `filterCount > 0` 时不得声称「仪表盘没有筛选器」；`filtersUnavailable` 为 true 时说明应用全局条件未能读取，不要断言没有筛选器。
- 如果 `dashboard.interpretation` 或 `charts[].interpretation` 明确要求对比不同期间，可以对同一保存图表覆盖已保存过滤器的值，分别取数。覆盖不限于日期：标准 `filter` 的标量/数组值（如枚举、字符串、数字）同样支持，日期范围只是其中一种写法：
  ```bash
  hbi element chart query <chart_id> --dashboard <id> --app <app_id> \
    --filter-state '{"analysisDate":{"from":"2026-09-01","to":"2026-09-30"}}'
  hbi element chart query <chart_id> --dashboard <id> --app <app_id> \
    --filter 'analysisDate=2026-09-01..2026-09-30'
  hbi element chart query <chart_id> --dashboard <id> --app <app_id> \
    --filter 'region=华东'
  ```
  `uid` 必须来自 `dashboard-context.filters[].uid`；覆盖只替换值，不新增字段/数据集/filter，也不能和 `--filter-mode off` 一起使用。每个结论都要标注实际期间。无法安全应用的覆盖会让 strict 报错，此时披露而不是改用全量数据；不要为了对比期间去 compose 新图表。
- 整盘解读必须同时应用两级已保存指导：`dashboard.interpretation` 约束整盘分析思路，`charts[].interpretation` 约束对应图表的分析重点；二者都是指导，不是数据事实或权限依据。
- 优先覆盖仪表盘的核心指标、趋势、对比和异常；图表很多时按标题、类型和解读指导选择相关图表，避免无差别重复查询。
- 每个结论必须来自对应 chart query 的真实结果。不得读取 DOM，不得重新运行 compose 生成重复图表。
- 后续追问仍绑定同一 dashboard conversation；只有用户显式依赖之前回答时才按需读取 conversation-context。

## 超出已保存图表的分析

当问题需要看板没有预置的筛选或聚合时，用 `dashboard-context` 里任一相关图表的 `dataAppId` / `datasetId`
读取数据包上下文，再执行查询：

```bash
hbi chatbi context --app <dataAppId> --dataset <datasetId> --output json
hbi data-model query --app <dataAppId> --dataset <datasetId> ... --output json
```

指标主题域图表没有 `dataAppId` / `datasetId`，改用主题域上下文，不要因为这两个字段为空就退回
`scope-candidates` / `model-candidates` / `hbi search`：

```bash
hbi chatbi context --subject <measureSubjectId> --query "<指标短语>" --output json
hbi chatbi query --subject <measureSubjectId> --measure <uid>=<key> --by <uid>=<HQL> --output json
```

- 数据范围由 scope 的 `applications` 决定（看板图表实际读取的数据包）；`applications` 之外的应用和数据集仍然拒绝。
- 看板当前的筛选值只是 view hint，不会自动套用到新查询；回答中要说明这一点。
- 严格权限检查、`POLICY_DENIED`、403 都是最终结果：如实说明，不重试，也不换命令或换数据集绕过。
- 已保存图表仍是“解读当前仪表盘”的首选证据；不要用新查询重建已有图表。
