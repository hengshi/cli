# 展示格式（formatter）

## context 中的 `displayFormat`

字段或指标在 context 条目里可能带可选的 `displayFormat`：它只反映用户手动保存过、且后端持久化的展示格式（如 `unit`、`suffix`、`percent`、`decimal`、`thousands`、`dateFormat` 等白名单键）。后端不保存前端默认格式：没有 `displayFormat` 只表示该字段没有资源级显式配置，仍由前端默认规则展示，不代表“没有单位/无格式”。用户未要求改变格式时不要传 `--format` 覆盖；需要换算或改格式时，先参考 `displayFormat` 里的已有单位/缩放（`suffix`/`unit`）再写显式 formatter。

`hbi chatbi compose --format UID=<json>` 的 value 是**轴级 flat formatter**，与图表轴
`options.axes[].formatter` 完全同构。它是扁平对象，不是资源级的 typed map；不要写成
`{"number": {...}}` 这种 wrapper。

它只影响这一列怎么显示，不改变查询、数值、排序或 evidence。

## 字段

除 `null_format` / `empty_format` 外，字段名都是 camelCase；CLI 也接受
`nullFormat` / `emptyFormat` 别名，并在发请求前归一化为 snake_case。

| 字段 | 类型 | 作用 | 默认 |
| --- | --- | --- | --- |
| `prefix` | string | 数值前缀（不缩放） | `""` |
| `suffix` | string | 单位换算：按数值缩放后显示单位符号。取值是数值字符串：`"1000"`、`"10000"`、`"1000000"`、`"100000000"`、`"1000000000000"`；也接受 `K` / `M`，或 `auto`（按量级自动选单位）。数值按当前界面单位体系解释：中文界面 `100000000` 是亿，英文/德文界面会落到 Million | `""`（不缩放） |
| `percent` | string | 百分比。非空时**数值先 ×100**，再把该文本追加到结果；原始值已经是百分点（如 24 表示 24%）时不要用，改用 `unit:"%"` | `""` |
| `unit` | string | 纯文本后缀，**不做换算**，用于“元”“人”“笔”这类单位 | `""` |
| `decimal` | integer | 小数位数，0～20 | `2` |
| `fillInDecimalPlaces` | boolean | 小数位不足时补 0 | `false` |
| `thousands` | boolean | 千分位分隔 | `false`（聚合数值轴前端会默认补 `true`） |
| `scientificNotation` | boolean | 科学计数法；与 `thousands` / `percent` 互斥，不要同时设置 | `false` |
| `showPlus` | boolean | 正数显示 `+` | `false` |
| `showSuffix` | boolean | 是否显示 `suffix` 对应的单位符号 | `true` |
| `null_format` | object | 空值（null）替换：`{"type":"无数据"}`、`{"type":"0"}`、`{"type":"-"}`，或 `{"type":"custom","format":"自定义文本"}` | `{"type":"null"}` |
| `empty_format` | object | 空字符串替换：`{"type":"empty"}`、`{"type":"null"}` 或 `{"type":"custom","format":"自定义文本"}` | `{"type":"empty"}` |
| `aggregate` | string | 日期粒度（`year`/`quarter`/`month`/`week`/`day`），由服务端按查询写入；compose 请求里提供会返回参数错误 | 由服务端写入 |
| `dateFormat` / `dateDowFormat` / `dateNumberFormat` | string | 日期显示掩码，配合 `activeKey:"dateFormat"` 使用；只对日期轴有意义 | 无 |

以下字段出现在资源级 `config.formatter` 或旧版图表配置里，**compose 的 `--format` 不要使用**：
`desensitization`（脱敏）、`defaultAggrType`、`formulaType`、`mode`、`replaceValue`、
`customValue`、`nullReplace`。

## 合并规则

- 服务端把 formatter 合并到该列的轴：轴上已有的键（例如时间桶的 `aggregate`）保留，
  请求里给的键覆盖；值为 `null` 的键视为不修改。
- `aggregate` 由服务端维护，请求里无论给什么值（包括 `null`）都会报错。
- 没有给到的键走图表自己的默认值：先继承数据集字段/指标已配置的展示格式，再回落到产品默认
  （数字默认 2 位小数；聚合数值默认千分位）。请求里显式给出的键优先于数据集字段配置。
- 显式 formatter 只影响这一张图的这一列，不会回写数据集或指标配置。

## 常见写法

| 用户要求 | formatter |
| --- | --- |
| 亿元 | `{"suffix":"100000000","unit":"元"}` |
| 原始单位为份，要求亿份 | `{"suffix":"100000000","unit":"份"}`，轴名同时写 `发行份额(亿份)` |
| 万元，保留 1 位小数 | `{"suffix":"10000","unit":"元","decimal":1,"fillInDecimalPlaces":true}` |
| 百万元 | `{"suffix":"1000000","unit":"元"}` |
| 千元 | `{"suffix":"1000","unit":"元"}` |
| 自动按万/亿缩写 | `{"suffix":"auto"}` |
| 百分比 / 增长率 | `{"percent":"%"}`（原始值 0.1532 → `15.32%`） |
| 已经是百分点（24 表示 24%） | `{"unit":"%","decimal":2}`（不要用 `percent`，否则界面显示 2400%） |
| 正文百分比单元格 | 每个数值单元格都必须带 `%`；表头已有 `(%)` 也不能省略，例如 `2.50%`、`-4.91%` |
| 派生比率默认 | `{"percent":"%","decimal":2}`（原始值 0.0156 → `1.56%`；见下节） |
| 千分位、无小数 | `{"thousands":true,"decimal":0}` |
| 空值显示 `-` | `{"null_format":{"type":"-"}}` |
| 金额前缀人民币符号 | `{"prefix":"¥","thousands":true,"decimal":2}` |

## 派生比率的默认百分比

本轮查询链新建的派生比率列默认按百分比显示。派生比率指列名或
label 表达比例、份额、变化幅度，或通常以百分比计量的比率，例如报废率、缺陷率、毛利率、
订单占比、同比增长率、税率、利率；原始值通常是 0–1 的比例，增长率可为负或大于 1，仍按
比例处理。这里的“份额”指比例型占比（如市场份额、销售占比），不指以份/亿份/股等实物
单位计量的数量型指标（如发行数量、销售数量），后者不套 `percent`。汇率、市盈率等通常不以百分比
计量的比值不适用，即使名称含“率”：

- 给该列 `--format 'UID={"percent":"%","decimal":2}'`；表格显示 `1.56%`、`1.97%`，正文按
  同一 evidence 换算成百分比，两者使用同一分母和区间。
- 原始值已经是百分数（15.32 而不是 0.1532）时不套 `percent`；判断依据是表达式语义和原始
  刻度，不是数值是否大于 1。
- 非百分比比值不适用：客单价、单价、单位成本、人均产值等金额/数量比值，以及汇率、市盈率等
  通常不以百分比计量的比值，保持普通数字格式。
- 用户只指定小数位、千分位或附加单位文本时，将对应字段合入该列的默认 formatter，保留 `percent`。
  例如“保留 1 位小数”使用 `{"percent":"%","decimal":1}`，原始值 `0.015644…` 在表格和正文中均显示为 `1.6%`。
- 用户明确指定其他数值口径时按指定口径展示。例如“按小数保留 4 位、不要百分比”使用
  `{"decimal":4}`。明确要求科学计数法时使用 `scientificNotation`，它与 `percent`、`thousands` 互斥。
- dataset 字段/指标直引（`{c0}` 或字段裸引用）不套默认，保留数据集/指标已配置的格式；
  默认只作用于本轮查询链内新建的派生表达式。把已保存指标的表达式复制进 `--expr` 后，它已
  是本轮新建表达式，没有可继承的保存身份，仍按派生比率默认处理。

示例：报废率定义为 `SUM({defect_qty})/SUM({planned_qty})`，原始值 0.015644… / 0.019668…；
加 `--format 'scrap_rt={"percent":"%","decimal":2}'` 后显示 `1.56%` / `1.97%`，query 与
evidence 中的原始值不变。

## 注意

- `suffix` 负责换算，`unit` 只追加文本。写 `{"suffix":"亿元"}` 不会缩放，也不会显示单位；
  正确写法是 `{"suffix":"100000000","unit":"元"}`。`unit` 不要再写「亿元」「万元」「亿份」等
  已包含量级词的文本，否则界面会把量级符号和 `unit` 拼成「亿亿元」；基础单位只写「元」「份」等。
- 单位要同时写进轴名：query 用 `--expr-label revenue="净流入金额（亿元）"`，否则表头和图例
  没有单位，和数值对不上。
- 只写 `{"decimal":2}` 只改变小数位，不换算单位：原始份值 123,456,789 仍显示
  123,456,789，不会变成 1.23 亿份。用户要求「发行份额(亿份)」时，原始字段单位是「份」
  就同时用 `{"suffix":"100000000","unit":"份"}` 和轴名 `发行份额(亿份)`；字段本身
  已是亿份（例如 1.25）时不要再次套 `suffix`，否则会重复缩放。
- 用户请求的列名和单位是输出契约：轴名 / `--expr-label` 保留请求写法（如 `发行份额(亿份)`），
  不要改成「发行份额原值」、字段名或省略单位。同名词段有单位不同的多个候选字段时，先按
  [scope-and-context.md](scope-and-context.md#同源一致与候选值隔离) 绑定单一来源。
- `percent` 会乘 100。原始值已经是 15.32（而不是 0.1532）时不要再套 `percent`，否则会变成
  1532%；例如 dataset chatDesc 说明“百分比按百分点存储”、轴名已带 `(%)`、原始值 24 表示 24% 时，
  用 `{"unit":"%","decimal":2}` 或省略 `--format`，套 `percent` 会在界面表格显示 2400%。
- 用户没有明确要求数字格式时，普通数值列不要传 `--format`，保留产品默认与数据集已配置的格式；
  派生比率列按上一节默认百分比处理。
- 主题域（`hbi chatbi query --subject ... | hbi chatbi compose --subject ...`）的 measure 轴
  可能沿用数据集/指标已配置的格式，并在渲染时归一化小数位、千分位或单位符号；需要精确控制
  展示格式时优先走数据集 `agent-compose`。
- `decimal` 只限制小数位数，不足位不补 0；要固定显示 `12.0` 这类格式时同时设 `fillInDecimalPlaces: true`。
- `suffix` 的单位体系跟随界面语言：中文界面按万/亿，英文/德文界面按 Thousand/Million 解释同一个数值。
