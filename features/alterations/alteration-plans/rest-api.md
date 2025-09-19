# REST API

Alterations模块提供了一套用于管理变更计划的REST API。例如，若要提交一个修改变量、将工作流实例迁移至新版本并安排活动的计划，可使用以下请求：
```http
POST /alterations/submit HTTP/1.1
Host: localhost:5001

{
    "alterations": [
        {
            "type": "ModifyVariable",
            "variableId": "83fde420b5794bc39a0a7db725405511",
            "value": "Hello world!"
        },
        {
            "type": "Migrate",
            "targetVersion": 9
        },
        {
            "type": "ScheduleActivity",
            "activityId": "mY1rb4GRjkW3urm8dcNSog"
        }
    ],
    "workflowInstanceIds": [
        "88ce68d00e824c78a53af04f16d276ea"
    ]
}
```
回复将包含计划ID：
```json
{
  "planId": "6cdc459867a94027a6f237417acf398f"
}
```
您可以使用计划ID来查询该计划的状态：
```bash
GET /elsa/api/alterations/6cdc459867a94027a6f237417acf398f HTTP/1.1
Host: localhost:5001
```
回复将包含计划的状态：
```json
{
  "plan": {
    "alterations": [
      {
        "type": "ModifyVariable",
        "variableId": "9b4cecbe82204102813ee968d517bc8a",
        "value": "Hello world!"
      },
      {
        "type": "ScheduleActivity",
        "activityId": "BK2-RkUrgkmMj3RIkKfh9g"
      }
    ],
    "workflowInstanceIds": [
      "5d87afa152e54f88ac22e5d69ead6b69"
    ],
    "status": 2,
    "createdAt": "2023-10-04T22:34:31.28188+00:00",
    "completedAt": "2023-10-04T22:34:31.44371+00:00",
    "id": "6cdc459867a94027a6f237417acf398f"
  },
  "jobs": [
    {
      "planId": "6cdc459867a94027a6f237417acf398f",
      "workflowInstanceId": "5d87afa152e54f88ac22e5d69ead6b69",
      "status": 2,
      "log": [
        {
          "message": "ModifyVariable succeeded",
          "logLevel": 2,
          "timestamp": "2023-10-04T22:34:31.407518+00:00"
        },
        {
          "message": "ScheduleActivity succeeded",
          "logLevel": 2,
          "timestamp": "2023-10-04T22:34:31.415783+00:00"
        }
      ],
      "createdAt": "2023-10-04T22:34:31.28188+00:00",
      "completedAt": "2023-10-04T22:34:31.426614+00:00",
      "id": "92062c77cbcd419a87ac621886e5f60a"
    }
  ]
}
```
## 即时变更 <a href="#immediate-alterations" id="immediate-alterations"></a>

您无需提交异步执行的变更方案，可直接通过以下方式立即应用变更：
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
当变更计划立即执行时，变更会同步应用并返回结果。您需要手动调度受影响的工作流实例以恢复执行。请使用
`IAlteredWorkflowDispatcher`
您好！请问有什么我可以帮助您的吗？
```
var dispatcher = serviceProvider.GetRequiredService<IAlteredWorkflowDispatcher>();
await dispatcher.DispatchAsync(results, cancellationToken);
```
这将通知工作流引擎拾取已变更的工作流实例并执行它们。

## 可扩展性 <a href="#extensibility" id="extensibility"></a>

Elsa Workflows 支持自定义变更类型，允许开发者定义自己的类型并将其作为变更使用。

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
public interface IAlterationHandler where T : IAlteration
{
    bool CanHandle(IAlteration alteration);
    ValueTask HandleAsync(AlterationHandlerContext context);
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
### 示例 <a href="#example" id="example"></a>

以下示例展示了如何定义自定义变更类型及其处理程序。
```csharp
public class MyAlteration : IAlteration
{
    public string Message { get; set; }
}

public class MyAlterationHandler : AlterationHandlerBase<MyAlteration>
{
    public override async ValueTask HandleAsync(AlterationHandlerContext<MyAlteration> context, CancellationToken cancellationToken = default)
    {
        context.WorkflowExecutionContext.Output.Add("Message", context.Alteration.Message);
    }
}
```


用心翻译，只为分享。您的打赏将使开源文档的维护更具可持续性。
<img src="../../../.gitbook/assets/skm.jpg" alt="">
