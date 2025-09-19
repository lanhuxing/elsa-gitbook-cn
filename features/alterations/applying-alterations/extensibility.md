# 可扩展性

Elsa工作流支持自定义变更类型，允许开发者定义自己的类型并将其作为变更使用。

要定义自定义变更类型，请实现
`IAlteration`
接口。
```csharp
public interface IAlteration
{
}
```
接下来，实现一个处理变更类型的**变更处理器**。
```csharp
public interface IAlterationHandler
{
    bool CanHandle(IAlteration alteration);
    ValueTask HandleAsync(AlterationContext context);
}
```
或者，从
`AlterationHandlerBase<T>`
基类用于简化实现。

最后，将变更处理程序注册到服务集合中。
```csharp
services.AddElsa(elsa => 
{
    elsa.UseAlterations(alterations => 
    {
        alterations.AddAlteration<MyAlteration, MyAlterationHandler>();
    })
});
```
## 示例 <a href="#example" id="example"></a>

以下示例展示了如何定义自定义变更类型及其处理程序。
```csharp
public class MyAlteration : IAlteration
{
    public string Message { get; set; }
}

public class MyAlterationHandler : AlterationHandlerBase<MyAlteration>
{
    public override async ValueTask HandleAsync(AlterationContext context, MyAlteration alteration)
    {
        context.WorkflowExecutionContext.Output.Add("Message", context.Alteration.Message);
    }
}
```


用心翻译，只为分享。您的打赏将使开源文档的维护更具可持续性。
<img src="../../../.gitbook/assets/skm.jpg" alt="">
