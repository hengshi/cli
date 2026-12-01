# 展示格式（formatter）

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
| `percent` | string | 百分比。非空时**数值先 ×100**，再把该文本追加到结果 | `""` |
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
| 万元，保留 1 位小数 | `{"suffix":"10000","unit":"元","decimal":1,"fillInDecimalPlaces":true}` |
| 百万元 | `{"suffix":"1000000","unit":"元"}` |
| 千元 | `{"suffix":"1000","unit":"元"}` |
| 自动按万/亿缩写 | `{"suffix":"auto"}` |
| 百分比 / 增长率 | `{"percent":"%"}`（原始值 0.1532 → `15.32%`） |
| 千分位、无小数 | `{"thousands":true,"decimal":0}` |
| 空值显示 `-` | `{"null_format":{"type":"-"}}` |
| 金额前缀人民币符号 | `{"prefix":"¥","thousands":true,"decimal":2}` |

## 注意

- `suffix` 负责换算，`unit` 只追加文本。写 `{"suffix":"亿元"}` 不会缩放，也不会显示单位；
  正确写法是 `{"suffix":"100000000","unit":"元"}`。
- 单位要同时写进轴名：query 用 `--expr-label revenue="净流入金额（亿元）"`，否则表头和图例
  没有单位，和数值对不上。
- `percent` 会乘 100。原始值已经是 15.32（而不是 0.1532）时不要再套 `percent`，否则会变成
  1532%。
- 用户没有明确要求数字格式时不要传 `--format`，保留产品默认与数据集已配置的格式。
- 主题域（`hbi chatbi query --subject ... | hbi chatbi compose --subject ...`）的 measure 轴
  可能沿用数据集/指标已配置的格式，并在渲染时归一化小数位、千分位或单位符号；需要精确控制
  展示格式时优先走数据集 `agent-compose`。
- `decimal` 只限制小数位数，不足位不补 0；要固定显示 `12.0` 这类格式时同时设 `fillInDecimalPlaces: true`。
- `suffix` 的单位体系跟随界面语言：中文界面按万/亿，英文/德文界面按 Thousand/Million 解释同一个数值。
