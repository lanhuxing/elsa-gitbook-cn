---
描述: >-
  本页说明如何通过复用内置基类（如 `EventBase`、`TimerBase` 和 `HttpEndpointBase`）来创建基于自定义触发器的活动。
  提供了示例和指导。
---
# 可复用触发器 (3.5-preview)

Elsa工作流提供了一种简化的方式来创建利用现有触发器基础设施的自定义活动。这使得开发者能够构建自己的基于触发器的活动——例如定时器、延迟器、事件和HTTP端点——而无需处理底层的调度、事件布线或基础设施问题。

### 概述

Elsa中引入的新基类使得以清晰且可维护的方式实现常见类型的基于触发器的行为变得更加容易。这些基类封装了通用逻辑，让您的自定义活动能够专注于其特定行为：

*
`EventBase<T>`
– 用于自定义事件驱动活动。
`TimerBase`
– 用于基于间隔的触发器。
*
`HttpEndpointBase`
– 适用于 HTTP 触发活动。
`Activity.DelayFor(...)`
– 在任何自定义活动中安排延迟执行的调度功能。

这些抽象机制非常适合实现类似于以下功能的活动：
`Delay`
你好！请问有什么可以帮您？
`Timer`
你好！请问有什么可以帮您？
`Event`
您好！请问有什么可以帮您？
`HttpEndpoint`
，但需针对特定领域或工作流需求进行定制。

***

### 可复用触发器基类

####
`EventBase<T>`
用于实现响应命名事件的活动。基类自动管理事件订阅与恢复功能。

**示例**
```csharp
public class CustomEvent : EventBase<object>
{
    protected override string GetEventName(ExpressionExecutionContext context)
    {
        return "MyEvent"; // Name of the event this activity listens to.
    }
    
    protected override void OnEventReceived(ActivityExecutionContext context, object? eventData)
    {
        Console.WriteLine("Event received with data: " + eventData);
    }
}
```
请使用此模式来处理工作流中特定领域或外部系统的事件。

***
`TimerBase`
提供了一种基于时间间隔定义周期性活动的简便方法。

**示例**
```csharp
public class CustomTimer : TimerBase
{
    protected override TimeSpan GetInterval(ExpressionExecutionContext context)
    {
        return TimeSpan.FromSeconds(5); // Runs every 5 seconds.
    }

    protected override void OnTimerElapsed(ActivityExecutionContext context)
    {
        Console.WriteLine("Timer elapsed");
    }
}
```
适用于心跳式逻辑或周期性轮询场景。

***

####
`HttpEndpointBase`
允许您定义作为工作流触发器的HTTP端点，无需手动配置路由或中间件。

**示例**
```csharp
public class CustomHttpEndpoint : HttpEndpointBase
{
    protected override HttpEndpointOptions GetOptions()
    {
        return new()
        {
            Path = "my-path",
            Methods = [HttpMethods.Get]
        };
    }

    protected override async ValueTask OnHttpRequestReceivedAsync(ActivityExecutionContext context, HttpContext httpContext)
    {
        httpContext.Response.StatusCode = 200;
        await httpContext.Response.WriteAsync("Hello World", context.CancellationToken);
    }
}
```
非常适合构建自定义的webhook或API触发的工作流。

***

### 使用 实现延迟执行调度
`DelayFor`
现在，任何自定义活动都可以使用以下方式安排延迟的继续执行：
`context.DelayFor(...)`
这避免了手动创建计时器逻辑或单独的触发活动的需要。

**示例**
```csharp
public class CustomDelay : Activity
{
    protected override ValueTask ExecuteAsync(ActivityExecutionContext context)
    {
        context.DelayFor(TimeSpan.FromSeconds(5), OnDelayElapsedAsync);
        return default;
    }

    private async ValueTask OnDelayElapsedAsync(ActivityExecutionContext context)
    {
        Console.WriteLine("Delay elapsed");
        await context.CompleteActivityAsync();
    }
}
```
当延迟逻辑作为某个大型活动行为的一部分时，这种方法非常实用。

***

### 总结

这些可复用的基类和辅助方法为在 Elsa 中实现基于触发器的活动提供了一致且可组合的方案：

* **可复用性**：利用预构建的基础设施
* **简洁性**：避免调度和触发相关的样板代码
* **一致性**：符合 Elsa 的活动与工作流执行模型

通过这些工具，您可以用最低的开销构建丰富的事件驱动型工作流，同时完全掌控活动逻辑的实现。

用心翻译，只为分享。您的打赏将使开源文档的维护更具可持续性。
<img src="../.gitbook/assets/skm.jpg" alt="">
