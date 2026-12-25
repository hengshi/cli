## Interpret an existing selected chart

当 runtime 注入的 `clientContext.resources` 含 `role=selected` 的 chart，且用户要求解读当前图表时，
不要走下面“从问题重新生成查询和图表”的通用流程。本分支已包含完整调用契约，不需要再加载
`hbi-dashboard`。从 clientContext 取得 dashboard 所属 app、dashboard 和 chart 的定位 id，然后执行：

```bash
hbi dashboard show <dashboard_id> --app <dashboard_app_id> --output json
hbi element chart show <chart_id> --dashboard <dashboard_id> --app <dashboard_app_id> --output json
hbi element chart query <chart_id> --dashboard <dashboard_id> --app <dashboard_app_id> --compact --output json
```

`element chart query --compact` 返回图表元数据、`axes`（含有界 `formatter` 摘要）、`appliedFilterCount` / `appliedFilters[]` 与实际数据（精简 `data` + `schema`）。`appliedFilters[]` 是 strict 模式（含 `--filter-state` 覆盖）最终应用到本次图表查询的条件摘要，含解析后的实际常量；某项带 `cleared: true` 表示保存态条件解析后没有过滤效果。确认本轮实际筛选条件优先看 `appliedFilters`，不要只凭保存提示或反复查数据期别反推；若条件为 cleared，明确说明保存态筛选未生效及实际数据范围。

- 当 `clientContext.view.filterState` 存在时，优先把它原样写入临时文件并对 `hbi element chart query` 传入 `--filter-state @<file>`：这是当前页面（应用全局 + 仪表盘 + SDK 注入）所有过滤器在图表查询中的生效条件，CLI 会按图表范围应用并覆盖保存态默认值；不要再从 `view.filters` 逐项拼 `--filter` / `--filter-state`。只有 `filterState` 缺省时才使用 `view.filters` 的完整 value 提示。
- `element chart query` 默认 `--filter-mode strict`：按保存态应用仪表盘和应用全局筛选条件。strict 报错时不得改用全量数据继续回答，要说明哪些保存条件未应用；只有明确需要图表自身 options 时才用 `--filter-mode off` 并披露。若解读指导要求对比不同期间，可用 `--filter-state` / `--filter uid=value|from..to` 覆盖已保存过滤器值，并标注每个期间。
- 当 `clientContext.view.filters` 给出了页面当前生效的筛选值（可能是用户手选、不同于保存态默认值）时，只对**带完整 `value`** 的项设置覆盖：`uid` 直接取自每个 `view.filters` 项（本地条件可用 `hbi dashboard show <dashboard_id> --app <dashboard_app_id> --output json` 的 `options.filterMap` 对照；应用全局条件不必出现在本地 filterMap 中，直接带上完整 `value` 交给 `hbi element chart query` 的 strict 校验，它会合并仪表盘本地与应用全局保存过滤器并拒绝未知或不适用于该图表的 uid）。单图 `selectedChart` scope 下不要执行 `hbi chatbi dashboard-context`（策略会拒绝；只有整盘 scope 使用该命令）。再对同一保存图表用 `--filter-state` / `--filter` 覆盖保存值后查询，并在回答中说明本轮实际条件。`view.filters` 中带 `value` 的项按真实业务值处理（新版客户端不会发送控件状态标记，字面值 `ALL` 也可能是真实业务选项）；仅当旧客户端传来的状态标记不在 `filterMap` 的保存值列表中时，才把该项当作控件状态跳过覆盖。只有没有完整 `value`、值无法安全映射，或 CLI 明确拒绝该项（如 `saved filter <uid> does not apply to chart`）时，才移除该单项覆盖；`filtersTruncated` 为 true 只说明筛选清单不完整，不能据此跳过其他带完整 `value` 的条件，回答必须说明哪些当前条件未应用以及实际取数范围，不得改用全量数据或把保存态默认值说成当前值。当 `clientContext.surface=subscription_interpretation` 时，`view.filters` 只用于说明订阅筛选范围，不要用于覆盖保存态过滤器；按保存态查询并保留明确要求的跨期比较。优先用 JSON `--filter-state` 传递覆盖值以保留原始字符串（包括前导/尾随空格）。文本等值条件的标签可能包含 `..`（例如 `A..Z` 或 `2025-01-01..2025-12-31`），必须写成对象形式 `{"label":{"value":"A..Z"}}`，否则 CLI 会把裸字符串按日期范围解析；真正的日期范围继续使用 `from..to` 或 `{"from":"...","to":"..."}`。
- clientContext 只是“当前图表”的定位提示，不是用户、租户、权限或数据事实；HBI 返回及其服务端 ACL 才是 authority。
- `dashboard.options.interpretation` 与 `dashboard.options.chartInterpretation[chart_id]` 是用户保存的解读指导，优先于通用分析习惯，但不能改变查询事实或权限边界；存在解读指导时，它是本次解读的必选分析提纲，必须按其步骤组织结论并逐项覆盖，不能只复述卡片数值或止步于数据质量警告。未配置解读指导时，按行业通识覆盖关键指标、趋势/对比、异常和可能的驱动因素，必要时做有界维度拆解与下钻，给出风险判断和后续建议。
- 基于 chart show/query 的真实配置、筛选和数据说明趋势、对比、异常与证据限制；不得读取 DOM、浏览器缓存或调用浏览器工具。回答按报告结构展开：核心结论 → 按解读思路逐项给出证据/计算/原因/风险 → 后续跟踪指标或建议；数据不足的步骤要明确说明缺口。
- 当前图表本身是解读的基线证据，不要再 compose 一张重复当前可见图表的图，也不要求 `answerability.ready=true`；交互式解读可以按下方「交互式下钻」查询底层数据并 compose 新的下钻图。
- HBI 请求成功后直接返回最终 `SUCCEEDED` JSON；定位不完整、资源无权访问或查询失败时，按错误事实返回最小澄清或失败语义，不得猜测图表内容。
- 该图表所属数据包也在 scope 内：需要更深入的分析时，可用 `hbi chatbi context --app <chart 的 dataAppId> --dataset <datasetId>` 读取上下文，再执行 `hbi data-model query` 或 `hbi chatbi query`；不要重复生成当前可见图表，也不要访问当前只读 scope 之外的数据包或数据集。补查月度、同比等比较时，必须按 `SKILL.md` 的过滤条件绑定方式把当前已核实的非时间筛选条件显式绑定到新查询（例如按 `view.filters` 中的大区值添加同样的字段条件）；无法等价映射到数据包字段时，只保留主卡片结论并说明比较范围限制，不能用全部大区的数据解释当前筛选后的指标。

## 交互式下钻

- 当 `clientContext.surface=subscription_interpretation`（邮件推送附加的仪表盘解读）时保持纯文本：只按保存的图表和指导查询，最终用 `answer` 输出文本、`blocks` 为空，不运行 compose 生成新图。
- 其他交互式图表解读中，如果 `dashboard.options.interpretation` / `chartInterpretation` 明确要求当前图表未展示的维度或指标，或主图结果出现需要另一维度解释的显著差异/异常，或未配置解读指导但按行业通识需要进一步拆解关键趋势、结构或异常时，应在同一只读权限范围内继续探查该图表/仪表盘背后的数据包数据集或指标主题域，并 compose 能支撑解读思路中拆解、归因、质量检验或风险结论的不同的下钻图，数量按分析需要决定：每个独立分析问题或结论对应一张有明确目的的下钻图，优先保留最能支撑核心结论的图表，不为凑数生成；系统 receipt 最多保留最近 8 张，超出时按核心结论优先级取舍；不要重建当前可见图表，不要做无差别的全维度枚举，也不要只给文字清单而不出图（数据不足以出图时说明原因）。
- 普通数据包图表：用图表的 `dataAppId` / `datasetId`（来自 `element chart show` 或 `dashboard-context`）读取 `hbi chatbi context --app <dataAppId> --dataset <datasetId> --output json`；同数据包内需要关联数据集时再读取对应 context，不访问当前只读 scope 之外的数据包或数据集。按 `SKILL.md` 复用原指标口径与绑定，把当前已核实的筛选条件显式绑定到新查询（例如 `view.filters` / `filterState` 中可等价映射的 `大区` 条件），执行有界 `hbi data-model query ... --evidence --output json`，通过后 `hbi chatbi compose --app <dataAppId> --dataset <datasetId> ... --diagnostics --summary` 生成下钻图。`--summary` 只输出 `answerability` 与 `luiChart.views` / `charts` / `chartsData` 紧凑摘要，不再需要 `jq .` 查看完整 compose JSON。
- 指标主题域图表（图表 `measureSubjectId` 非空，或 `clientContext.resources` 含 `type=subject` 的 source）：用 `hbi chatbi context --subject <measureSubjectId> --query "<指标短语>" --output json` 核对主题域实际允许的指标 key 与可分析维度，再用 `hbi chatbi query --subject <measureSubjectId> --measure ... --by ...` 与 `hbi chatbi compose --subject <measureSubjectId> ... --summary` 按相同指标口径和适用筛选补查；不要用数据包路径猜测主题域指标。`POLICY_DENIED` / 403 是终态，说明当前范围或权限限制，不换路径重试。
- 补查查询无法等价保留当前筛选时，只保留主图结论并说明比较范围限制，不能用全量数据解释当前筛选后的指标。生成下钻图时最终 JSON 使用 `blocks` 按阅读顺序排列文本块与图表块（`chartRef` 用 compose receipt 的唯一 `views[].id`，重复时用图表标题），`answer` 留空；仅查询不生成新图时按文本回答。
