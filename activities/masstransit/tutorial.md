# 教程

以下示例重点演示如何创建并注册一个名为
`OrderCreated`
{% code title="OrderCreated.cs" %}
```csharp
public record OrderCreated(string Id, string ProductId, int Quantity);
```
{% endcode %}

{% code title="Program.cs" %}
```csharp
services.AddElsa(elsa =>
{
    // Enable and configure MassTransit
    elsa.AddMassTransit(massTransit =>
    {
        // Register our message type.
        massTransit.AddMessageType<OrderCreated>();
    };
});
```
通过上述设置，您的工作流服务器现在将添加两项活动功能，支持发送和接收类型为\
`OrderCreated\`
:

* 订单创建完成
* 发布订单创建事件

**订单创建完成**活动作为触发器使用，这意味着当收到此类消息时，它将自动启动其所属的工作流。而**发布订单创建事件**活动则会发布此类消息。

用心翻译，只为分享。您的打赏将使开源文档的维护更具可持续性。
<img src="../../.gitbook/assets/skm.jpg" alt="">
