# 错误恢复与收尾

## 通用原则

- 同一条失败命令不要原样重试。同一个问题上最多尝试两种不同形状；仍失败就缩小范围或返回最小澄清。
- 失败后不得静默更换应用或数据集；需要换 scope 时按 [scope-and-context.md](scope-and-context.md) 的澄清规则处理。
- 先读 CLI 的真实错误文本（`error.message`、`error.errorCode`、`exitCode`），不要根据现象猜原因。
- 内部错误只在 loop 内修复，不作为最终回答内容；最终回答只描述业务结论和必要的失败语义。
- 保持工具调用有界：简单 KPI/筛选目标 ≤3 次，趋势/排行 ≤8 次，多图/严格表格 ≤15 次；同一问题两种查询形状失败或到达预算后，改用最简单受支持写法或说明限制，不继续试探。
- context 是 schema authority；不要用连续 `count` / `distinct_count` / `group` 查询逐字段摸字段或取值。不要 grep/浏览技能目录，不要反复用 shell/jq/node 检查 compose receipt；最后一次 run/compose stdout 已包含 `chartsData` / `charts` / `views`。只在问题确实需要未覆盖分支时读 1 个对应 reference。
- 需要为 `run-batch --input` 或其它命令创建临时 JSON/文件时，优先用 `hbi chatbi run-batch --input - <<'JSON' ... JSON` 直接走 stdin heredoc，或 `cat > /tmp/spec.json <<'EOF'`，不要依赖临时文件；不要调用 `apply_patch` 或编辑器命令（沙箱未提供，会直接失败）。
- 不探测未在技能中出现的方言函数/技巧（`CUBE`、`ROLLUP`、`GROUPING SETS`、`generate_series` 等），也不要用 `window` / `over ()` / `lag` 造合计或改写 saved metric（同粒度占比的 `sum({x}) / sum(sum({x})) over ()` 属于正常占比公式）；需要表格合计/小计行时，用 `--chart-options` 的 `table.total` / `table.subtotals` 原生 rollup；不要用 `chatbi combine` / union / 窗口函数拼合计行，也不要拆成额外图表。
- 占比/份额优先按当前筛选范围的分子/分母字段计算（如 `sum(x) / sum(sum(x)) over ()`），不要直接投影可能已四舍五入的预计算占比字段；分母为 0 的增长率/占比返回 `NULL` 而不是 0。
- `hbi chatbi combine` 只做同一数据模型内多 source 的字段连接/派生，不用于追加合计行或 union 结果行。不要读取或 grep `/usr/local/bin/hbi` 二进制、不要用 node/strings 提取二进制字符串，也不要反复 fuzz 子命令校验错误来猜 JSON schema；只用文档示例或 `--help`。不要读取技能目录下的 `evals/` 或其他内部评测文件来找用法。
- 跨数据模型被要求合成一张表时：最多一次 `run` / `run-batch` 分别出各数据集的独立表，只投影该数据集真实拥有的列；每张独立表仍要给出该表自身的合计（用 `chart-options.table.total` / `chart-options.table.subtotals` 原生合计；若该表无法内联合计，再在正文明确写出该表的合计数值、单位和表名）；只把跨数据集的差异列/合并合计说明为无法计算；不要调用 `combine`、不要读技能文档找 workaround、不要用窗口函数拼合计。
- 无关联数据集被要求合成一张表时，必须按数据集分别出图（一次 `run-batch`）并说明无法合并，不再尝试 join/combine/手工拼表；禁止输出合并图表或 Markdown 表。未明确要求不要加合计行。
- 单位展示先遵循 `display-format.md`：保留原始 evidence 值，用 `--format` 的 `suffix` 缩放并保留轴名/表头单位；结果表保存到仪表盘后会在查看时按查看者语言解释 `suffix`，只有查看时除数不变的简单单位或固定倍率且与表头一致时才隐藏单元格量级（`showSuffix:false`、不写 `unit`，清继承值用 `unit:""`；原值已同表头单位时显式写 `suffix:""` 清除自动缩写）。`10000`/`100000000` 与 `suffix:"auto"` 不能用于可能跨语言查看的结果表隐藏量级；无法保证时自动选单位保留单元格量级和单位并去掉表头固定量级，用户指定单位则保留表头单位、正文 Markdown 表按已知倍率换算、结果表无法保证倍率时先澄清。百分比 `%` 仍逐格保留。只有题目明确要求计算值按目标单位输出，或 context `displayFormat` 表明存储单位与目标单位不同时，才在聚合表达式内换算，且不要重复缩放。
- `run-batch` 的 `compose.format` 接受数组或 `uid -> formatter` 对象；`compose.intent` 与 `compose.requiredOutputs` 可同时设置但必须一致（最好只设一个）。

## 命令执行与失败判定

- `hbi` 失败时会返回非零退出码，并把错误 envelope 写到 stderr。**不要把 hbi 命令放进 `| head` / `| jq` 这类管道后再判断成功**：管道只保留最后一条命令的退出码，`| head -c` 或 `| jq` 成功会把前面的失败掩盖成 `exitCode=0`。解读下钻补查（`element chart query` 之外的 `data-model query` / `chatbi query`）只有在错误明确包含 `维度选择有误` 时才按 context 的 `fieldName` 修正一次字段绑定；同一错误再次出现立即停止补查，用已保存图表或已有查询证据完成解读并说明缺口。不要仅凭 `error/chart-config-error` 改维度：该错误码也可能是指标不存在/已下线或其他配置问题，应按具体 `debug`/错误信息处理。
- 需要限制输出时用 CLI 自己的 `--limit` / `--select` / `--output`，不要用 `| head -c` 截断 hbi 输出。
- 不要为了查看退出码或裁剪错误而在同一次工具调用里追加 `; echo "exit=$?"`、`head`、`wc` 或重定向后再读取：最后一条命令的退出码会覆盖 hbi 的失败，外层工具会把本轮误报为成功。直接运行 `hbi ... --output json`；需要落盘时单独执行 `hbi ... > file`，失败检查用 `if ! hbi ... > file; then cat file.err >&2; exit 1; fi` 或后续独立调用读取。
- 必须组合命令时：用 `set -o pipefail;` 前缀，并用 `&&` 而不是 `;` 串联有依赖的命令；前一条失败后不要继续解析它的输出文件。
- 看到输出里有顶层 `"error"` 就按失败处理，即使外层退出码是 0；`jq` 读出 `null` 不等于“没有数据”，可能是上一条命令已经失败。
- 字段或函数报错时，先看 `hbi chatbi context --app <app> --dataset <dataset>`（subject 用 `hbi chatbi context --subject <subject>`）或数据集入口的 `hbi data-model query ... --capability`；只读任务不要用 `hbi data-model show`，delegated 只读策略会返回 `POLICY_DENIED`。去重计数用 `distinct_count({field})`，不要猜 `countd`、`COUNTD`、`COUNT_DISTINCT` 这类函数名；空值判断用 `isnull({field})` / `isnotnull({field})`。

## HQL / having 失败

- `--having` 可以直接引用 `--expr` 和 `--by` 的 uid，CLI 会在发送前展开：`--expr` uid → 保存表达式，`--by` uid → 维度表达式。
- 多个 `--having` 是 AND；需要 OR 时重复 `--having-any`（组内 OR），两组之间是 AND。例如 `--having "c > 0" --having-any "a > 0" --having-any "b > 0"` 表示 `c > 0 AND (a > 0 OR b > 0)`。flat OR 一律用 `--having-any`，不要写成单条字符串；只有 `--having-any` 表达不了的嵌套混合布尔（例如 `(a > 0 OR b > 0) AND (c > 0 OR d > 0)`）才写成单条 `--having`。
- 本地会拒绝的情况：无法识别的标记（拼写错误、未加引号的字符串）或无法解析的语法。按错误文本修正，不要原样重试。
- 服务端语法失败（`error/hql-gramma-error`）：先按错误修正 HQL，再沿用原查询参数重跑，不要改变输出结构。需要单独校验时，服务端支持该能力的版本可把原查询的 `--evidence` 去掉并改用 `--validate`（两者互斥）；老版本或 subject 查询没有 `--validate`，subject 按 `hbi chatbi context --subject <subject>` 核对维度和指标后重试，不要照提示改跑数据集命令。
- 如果仍出现 `HBI_COMMAND_FAILED` / `error/hql-cast-fail`：通常是常量类型不一致（数字别名与字符串比较），改成匹配的类型；仍失败再去掉 `--having`，按相关指标排序取有界 Top N，并在回答里说明筛选口径。
- 指标轴报 `METRIC_AXIS_NOT_AGGREGATE`、`error/hql-aggregate-function-nested`，或对 `{metricA}` 这类根指标写 `calculate({metricA}-{metricB})` 报预计算列不存在：说明你在对已保存指标做运算或重复聚合。不要反复换写法试错；按 [semantics-and-binding.md](semantics-and-binding.md) 把两个指标的保存 `expression` 原样展开后相减/相加，保留 `--where`，重跑最终 `--evidence` query 再 compose。
- 保持 HQL 语法：字符串用单引号、列表用 `in ['A', 'B']`、uid 用短 ASCII 标识符；不要直接搬 SQL 写法。

## compose / answerability

- `ready=false`：按 `nextActions` 修正 projection 或补齐 evidence；不要用缺失的必需输出作结论。修正后最多重跑一次。
- `ready=true` 但没有 `luiChart`：问题适合可视化且诊断给出具体原因时，做一次针对性修正；否则按文本回答并完成本轮，不要伪称已生成图表。
- 同一个 compose 不要原样重复。runtime-managed receipt 会累积本轮图表（最多 8 张），最后一次 `ready=true` 的 stdout 已包含全部图表。
- 如果图表无法生成但 query evidence 已足够，直接输出文本答案；单一汇总指标仍应尝试 KPI 图。

## 空结果与动态参数

- 同一 scope 连续两次空结果时，停止换分组、换维度或换产品代码重试；先核对时间范围、产品或参数绑定，以及默认参数是否与外层 filter 一致，再决定澄清或说明限制。
- 数据集或所选指标公式使用动态参数时，默认值可能来自列表首项；参数绑定是否用 `--param` 一律按主技能「绑定核心规则」判定（含所选指标/字段保存表达式的检查），恢复阶段不要另做 `querySourceUsage` 判定，也不要把已绑定的 `--param` 改成外层 `where`。不要连续试探不同产品代码；参数无法确定时，明确说明当前默认范围并请用户确认。
- **带 `--param` 的查询不要在未知结果时直接 pipe 给 compose。** 先落盘 evidence，检查退出码和行数，再决定是否出卡；零行结果先说明参数范围或澄清，不能先返回一张空卡。

  ```bash
  set -o pipefail
  evidence="$(mktemp)"
  hbi data-model query ... --param "产品代码[]=019657" --evidence --output json > "$evidence" \
    || { cat "$evidence" >&2; exit 1; }
  rows="$(jq -er '.result.data | if type == "array" then length else error("result.data must be an array") end' "$evidence")" \
    || { cat "$evidence" >&2; exit 1; }
  if [ "$rows" -eq 0 ]; then
    # 参数待核对：说明当前参数范围或澄清，不调用 compose
    :
  else
    hbi chatbi compose ... --input "$evidence"
  fi
  ```

  有数据时用 `compose --input` 消费同一份 evidence，不要为了检查行数再查一次。只有一行且数值为 0 是正常结果，不能按零行拦截。

  subject 查询**不能带 `--evidence`**（CLI 会以退出码 4 拒绝）；完整带参写法是：

  ```bash
  set -o pipefail
  evidence="$(mktemp)"
  hbi chatbi query --subject <subject_id> \
    --measure sales=<measure_id_or_field_name> --by month="month({date})" \
    --param "产品代码=019657" --param-app <APP_ID> --output json > "$evidence" \
    || { cat "$evidence" >&2; exit 1; }
  ```

  subject 的 evidence 结构相同，后续行数检查和 `compose --input "$evidence"` 复用上面的逻辑，不要改用数据集命令或补 `--evidence`。

## 时间与轮次预算

- 目标是尽快给出终态。图表全部 `ready` 后不要再做数据范围核对、重复 query、格式检查或额外的整盘扫描。
- 复杂多目标问题：先用一条 query 覆盖多个指标，再按需要拆成最多 8 张图 compose；不要把每个指标拆成独立 query。
- 已经积累较多工具调用时，优先输出已有证据支持的结论；不要在最后阶段继续扩展分析。
- 最后一次 compose 成功后立即停止所有 HBI 调用并输出最终 JSON。不要在同一轮里为了“再确认一下”重跑已完成的 query。
