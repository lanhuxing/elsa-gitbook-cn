# 工作流激活策略

工作流可通过**激活策略**进行配置，该策略控制特定工作流是否能够执行。例如，_始终执行_策略将始终允许工作流执行，而_单例模式_策略仅当不存在处于_运行中_状态的现有工作流实例时才会允许执行。

Elsa 默认提供以下激活策略：

<table><thead><tr><th>策略名称</th><th width="394">说明</th></tr></thead><tbody><tr><td>始终执行（Always）</td><td>始终允许工作流执行</td></tr><tr><td>单例模式（Singleton）</td><td>仅当不存在相同工作流的运行实例时允许执行</td></tr><tr><td>关联ID模式（Correlation）</td><td>仅当不存在具有相同关联ID的其他运行中工作流时，允许具有指定关联ID的工作流执行</td></tr><tr><td>关联单例模式（Correlated Singleton）</td><td>仅当不存在具有相同关联ID的相同工作流运行实例时，允许具有指定关联ID的工作流执行</td></tr></tbody></table>

用心翻译，只为分享。您的打赏将使开源文档的维护更具可持续性。
<img src="../.gitbook/assets/skm.jpg" alt="">
