# 应用变更操作

您无需提交变更计划进行异步执行，可直接通过
`IAlterationRunner`
服务。例如：
```csharp
var alterations = new List<IAlteration>
{
    new ModifyVariable("MyVariable", "MyValue")
},

var workflowInstanceIds = new[] { "26cf02e60d4a4be7b99a8588b7ac3bb9" };
var runner = serviceProvider.GetRequiredService<IAlterationRunner>();
var results = await runner.RunAsync(plan, cancellationToken);
```
当立即执行变更计划时，变更会同步应用并返回结果。您需要手动调度受影响的工作流实例以恢复执行。请使用
`IAlteredWorkflowDispatcher`
您好！请问有什么我可以帮助您的吗？
```csharp
var dispatcher = serviceProvider.GetRequiredService<IAlteredWorkflowDispatcher>();
await dispatcher.DispatchAsync(results, cancellationToken);
```
这将通知工作流引擎拾取已变更的工作流实例并执行它们。

用心翻译，只为分享。您的打赏将使开源文档的维护更具可持续性。
<img src="../../../.gitbook/assets/skm.jpg" alt="">
