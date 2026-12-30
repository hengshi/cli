# Compose receipt 与多图累积

主流程只需遵守 SKILL.md：不拼接 stdout，不手工操作 receipt；这里是机制细节。

ChatBI runtime 会在 `hbi chatbi compose` 成功收到 API 响应后，将组成结果合并写入 runtime
管理的 `/home/agent/workspace/.chatbi-compose-receipt.json`，再输出 stdout。同一个 agent job 中的
多次 compose 会按图表累积到同一份 receipt：`views`、`charts`、`chartsData`、`dataInfo` 逐图追加，
相同图表请求会原位替换，最多保留最近 8 张图。
数据集问数使用 `run`、`run-batch`，或以 `--app` / `--dataset` 调用 `compose` 时，若展开公式
与当前数据集的一个已保存指标定义唯一匹配，且标题、输出列、显式标签、过滤、排序、条数和其他图表
设置一致，则指标引用与该公式视为同一请求，保留最新结果。仅标题相同的不同指标或时间范围仍分别
保留。每次 compose
的 stdout 都是合并后的组成结果（加 `--summary` 时是紧凑摘要：`answerability` 与
`luiChart.views` / `charts` / `chartsData`），因此最后一次 compose 的输出已包含本轮全部图表；不要自己拼接
stdout 或 receipt。runtime 会在本轮 workspace archive 前读取并删除该 receipt，因此它不会进入下一轮
workspace，也不能作为跨轮文件依赖。stdout 是 compose 的完整结果：不要把 `hbi chatbi compose` 的输出
pipe 给 `jq`、`head`、`cut` 后再判断成功或作为图表结果；需要展示时只做只读查看，图表恢复以
runtime-managed receipt 为准。不要手工创建、修改或删除这个文件，也不要用它替代 HBI query/compose。
