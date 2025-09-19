# 决策

**决策**活动用于模拟一个产生决策结果的过程，该过程会
`true`
或者一个
`false`
结果，类似于C#中的
`if`
## 输入参数

| 名称        | 类型          | 描述                                     |
| ----------- | ------------- | ----------------------------------------------- |
`Condition`
|
`Input<bool>`
| 一个计算结果为布尔值的表达式 |

## 结果

| 名称  | 描述                                       |
| ----- | ------------------------------------------------- |
| 真    | 当条件评估为真时触发                           |
`true`
| 假 | 当条件评估为假时触发
`false`
## 使用方法

以下工作流程展示了如何使用的示例：
`Decision`
活动可以在一个...内部使用
`Flowchart`
活动。

{% code fullWidth="false" %}
```csharp
using Elsa.Workflows;
using Elsa.Workflows.Activities;
using Elsa.Workflows.Activities.Flowchart.Activities;
using Elsa.Workflows.Contracts;
using Endpoint = Elsa.Workflows.Activities.Flowchart.Models.Endpoint;

namespace ElsaServer.Workflows;

public class FlowDecisionWorkflow : WorkflowBase
{
    protected override void Build(IWorkflowBuilder builder)
    {
        builder.Name = "Flow Decision Workflow";

        var age = builder.WithVariable<int>();
        var promptWriteLine = new WriteLine("What is your age?");
        var readLine = new ReadLine(age);
        var isAdult = new FlowDecision(context => age.Get(context) >= 18);
        var adult = new WriteLine("You are an adult.");
        var minor = new WriteLine("You are a minor.");
        var finish = new Finish();

        builder.Root = new Flowchart
        {
            Activities =
            {
                promptWriteLine,
                readLine,
                isAdult,
                adult,
                minor,
                finish
            },
            Connections =
            {
                new(promptWriteLine, readLine),
                new(readLine, isAdult),
                new(new Endpoint(isAdult, "True"), new Endpoint(adult)),
                new(new Endpoint(isAdult, "False"), new Endpoint(minor)),
                new(new Endpoint(adult), new Endpoint(finish)),
                new(new Endpoint(minor), new Endpoint(finish))
            }
        };
    }
}
```
```
{% endcode %}
```

用心翻译，只为分享。您的打赏将使开源文档的维护更具可持续性。
<img src="../../.gitbook/assets/skm.jpg" alt="">
