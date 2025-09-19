# 事件（Incidents）

[事件](../../getting-started/concepts/#incident)是指工作流中发生的错误事件。例如，当某个活动（activity）发生故障时，系统会将事件记录为工作流执行的一部分。

当活动执行过程中抛出未处理的异常时，就会发生错误。工作流运行时会捕获该异常并创建事件记录，该记录将被存储在
`Incidents`
的收集
`WorkflowExecutionContext`
它最终会被持久化为一个
`WorkflowInstance`
数据库中的记录。

用心翻译，只为分享。您的打赏将使开源文档的维护更具可持续性。
<img src="../../.gitbook/assets/skm.jpg" alt="">
