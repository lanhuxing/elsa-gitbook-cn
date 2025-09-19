# 策略

事件策略通过
`IIncidentStrategy`
接口：
```csharp
/// <summary>
/// A strategy for handling workflow incidents
/// </summary>
public interface IIncidentStrategy
{
    /// <summary>
    /// Handles an incident.
    /// </summary>
    /// <param name="context">The activity execution context where the incident occurred.</param>
    void HandleIncident(ActivityExecutionContext context);
}
```
开箱即用，目前提供两种策略：

1.
`FaultStrategy`
工作流引擎将停止工作流并将其标记为故障状态。
`ContinueWithIncidentsStrategy`
工作流引擎将继续执行工作流程，并为发生的每个错误创建事件记录。

用心翻译，只为分享。您的打赏将使开源文档的维护更具可持续性。
<img src="../../.gitbook/assets/skm.jpg" alt="">
