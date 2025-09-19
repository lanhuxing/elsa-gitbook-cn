---
描述：将日志条目发送至一组可配置的日志目标（称为接收器）
---
# 日志记录

工作流设计器可将**日志记录**活动拖放至画布，用于从工作流中发出结构化日志条目。

\  
该
`Message`
输入支持[消息模板](https://learn.microsoft.com/en-us/dotnet/core/extensions/logging#log-message-template)，允许使用占位符，例如
`Hello {Name}`
将通过**Arguments**输入提供的运行时值替换。

该活动暴露以下属性：

* **Message**：要输出的日志消息模板。
* **Level**：日志级别（跟踪、调试、信息、警告、错误、严重）。
* **Category**：日志类别（默认为“Process”）。
* **Arguments**：消息模板中命名或索引占位符的值。
* **Attributes**：要包含为属性的附加键/值对。
* **SinkNames**：要写入的目标接收器（显示为可用接收器的复选框列表）。

当应用程序暴露多个接收器时，它们会出现在**Sinks**选择器中，以便工作流作者可以为日志条目选择一个或多个目标。

在工作流中的使用示例：
```csharp
new Log("Workflow started", LogLevel.Information)
```
您也可以指定接收器和属性：
```csharp
new Log
{
    Message = new("Order received: {OrderId}"),
    Arguments = new(new { OrderId = orderId }),
    SinkNames = new(new[] { "FileJson" })
}
```
## 自定义日志接收器

日志框架支持通过自定义日志接收器配置与实现进行功能扩展。了解更多信息，请参阅[日志框架](../../features/logging-framework.md)。

用心翻译，只为分享。您的打赏将使开源文档的维护更具可持续性。
<img src="../../.gitbook/assets/skm.jpg" alt="">
