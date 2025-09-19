# 配置

我们可以通过事件策略来配置工作流引擎在发生事件时应采取的措施。

## 全局配置 <a href="#global" id="global"></a>

默认策略为
`FaultStrategy`
不过我们可以通过设置来更改它
`IncidentStrategy`
该财产的所有权属于
`WorkflowOptions`
类：
```csharp
services.Configure<IncidentOptions>(options =>
{
    options.DefaultIncidentStrategy = typeof(ContinueWithIncidentsStrategy);
});
```
默认策略将应用于所有未显式配置策略的工作流程。

## 工作流特定配置 <a href="#workflow-specific" id="workflow-specific"></a>

我们可以通过设置...来为工作流程配置事件处理策略。
`WorkflowOptions`
该财产的所有权属于
`Workflow`
类：
```csharp
public class MyWorkflow : WorkflowBase
{
    protected override void Build(IWorkflowBuilder builder)
    {
        builder.WorkflowOptions.IncidentStrategyType = typeof(ContinueWithIncidentsStrategy);
    }
}
```
我们也可以通过 Elsa Studio 配置工作流程的事件策略：

<figure><img src="../../.gitbook/assets/workflow-definition-incident-settings.png" alt=""><figcaption></figcaption></figure>

用心翻译，只为分享。您的打赏将使开源文档的维护更具可持续性。
<img src="../../.gitbook/assets/skm.jpg" alt="">
