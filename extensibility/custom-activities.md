---
description: 本主题介绍如何使用自定义活动扩展 Elsa。
---
# 自定义活动

Elsa 内置了众多即用型活动，涵盖从简单的“设置变量”到复杂的“发送邮件”等各种任务。这些工具能够协助构建和

要充分释放 Elsa 的潜力，您需要创建符合特定需求的自定义活动。针对特定领域设计的自定义活动可以优化工作流的创建和管理流程，使其更高效且更具个性化。

通过学习创建自定义活动，您可以扩展 Elsa 的功能特性。我们将提供简单的步骤指导，帮助您将这些定制化解决方案集成到特定领域。

## 创建自定义活动﻿ <a href="#creating-custom-activities" id="creating-custom-activities"></a>

要创建自定义活动，首先需要定义一个实现
`IActivity`
接口或继承自具有接口的基类。例如包括：
`Activity`
或
`CodeActivity`
一个自定义活动的简单示例是向控制台输出消息的活动：
```csharp
using Elsa.Extensions;
using Elsa.Workflows;

public class PrintMessage : Activity
{
    protected override async ValueTask ExecuteAsync(ActivityExecutionContext context)
    {
        Console.WriteLine("Hello world!");
        await context.CompleteActivityAsync();
    }
}
```
让我们剖析这个样本
`PrintMessage`
## **基本组件**﻿

* 该
`PrintMessage`
类继承自
`Elsa.Workflows.Activity`
，它实现了
`IActivity`
接口。
* 一个活动的核心是
`ExecuteAsync`
方法。它定义了活动在工作流中执行时执行的操作。
* 该
`ActivityExecutionContext`
参数，名为
`context`
此处提供了对工作流执行上下文的访问。它是进入工作流环境的门户，提供了与工作流执行流程、数据等进行交互的方法。

## **关键操作**﻿

*
`ExecuteAsync`
这里是主要操作发生的地方。例如，
`Console.WriteLine("Hello world!");`
向控制台打印一条消息。在实际应用场景中，此部分将处理核心任务，例如数据处理或连接其他系统。
* 使用
`await context.CompleteActivityAsync();`
意味着活动已完成。完成活动是推动工作流前进的关键。

## 活动与代码活动对比﻿ <a href="#activity-vs-code-activity" id="activity-vs-code-activity"></a>

如果您的自定义活动具有简单的工作流程，并在完成任务后立即结束，使用
`CodeActivity`
这让事情变得更简单。这个基类会在活动完成后自动将其标记为已完成，因此您无需编写任何额外的完成代码。

让我们来看看如何重做这个
`PrintMessage`
正在使用
`CodeActivity`
以此为基础。这表明无需手动完成：
```csharp
using Elsa.Workflows;

public class PrintMessage : CodeActivity
{
    protected override void Execute(ActivityExecutionContext context)
    {
        Console.WriteLine("Hello world!");
    }
}
```
## 元数据﻿ <a href="#activity-metadata" id="activity-metadata"></a>

该
`ActivityAttribute`
可用于为您的自定义活动提供用户友好的详细信息，例如其显示名称和描述。以下是一个使用示例：
`ActivityAttribute`
与
`PrintMessage`
活动。这在Elsa Studio等工具中非常有用。
```csharp
using Elsa.Workflows;
using Elsa.Workflows.Attributes;

[Activity("MyCompany", "MyPlatform/MyFunctions", "Print a message to the console")]
public class PrintMessage : CodeActivity
{
    protected override void Execute(ActivityExecutionContext context)
    {
        Console.WriteLine("Hello world!");
    }
}
```
在此示例中，该活动被标注了一个命名空间
`"MyCompany"`
，一类
`"MyPlatform/MyFunctions"`
为清晰起见，提供说明如下：

Elsa Studio 中的树形视图活动选择器支持树状结构内的嵌套分类。只需使用
`/`
使用字符分隔类别。更多详情请参见[此处](../studio/design/activity-pickers-3.7-preview.md)。

## 组合活动﻿ <a href="#composite-activities" id="composite-activities"></a>

组合活动将多个任务合并为一个，支持带有条件和分支的复杂流程。该功能通过以下方式呈现：
`If`
以下活动示例：
```csharp
using Elsa.Workflows;
using Elsa.Workflows.Contracts;
using Elsa.Workflows.Models;

public class If : Activity
{
    public Input<bool> Condition { get; set; } = default!;
    public IActivity? Then { get; set; }
    public IActivity? Else { get; set; }

    protected override async ValueTask ExecuteAsync(ActivityExecutionContext context)
    {
        var result = context.Get(Condition);
        var nextActivity = result ? Then : Else;
        await context.ScheduleActivityAsync(nextActivity, OnChildCompleted);
    }

    private async ValueTask OnChildCompleted(ActivityCompletedContext context)
    {
        await context.CompleteActivityAsync();
    }
}
```
本示例展示了组合活动如何评估条件并选择两条可能路径之一继续执行，从而在工作流中有效模拟"if-else"语句。

{% hint style="info" %}
**编程式工作流与动态活动**

GitHub上存在一个与Elsa工作流项目相关的未解决问题：编程式工作流目前尚未支持动态提供的活动。您可点击[此处](https://github.com/elsa-workflows/elsa-core/issues/5162)查看该议题。
{% endhint %}

以下示例演示了如何使用
`If`
活动：
```csharp
using Elsa.Workflows;
using Elsa.Workflows.Activities;
using Elsa.Workflows.Contracts;

public class IfWorkflow : WorkflowBase
{
    protected override void Build(IWorkflowBuilder builder)
    {
        builder.Root = new If
        {
            Condition = new(context => DateTime.Now.IsDaylightSavingTime()),
            Then = new WriteLine("Welcome to the light side!"),
            Else = new WriteLine("Welcome to the dark side!")
        };
    }
}
```
## 活动结果﻿ <a href="#activity-outcomes" id="activity-outcomes"></a>

为活动设置自定义结果可基于特定条件精确控制后续流程。您可以通过使用
`FlowNodeAttribute`
在活动类上。例如：
```
[FlowNode("Pass", "Fail")]
```
该属性为活动指定了两种不同的结果：“通过”和“未通过”。这些结果决定了活动完成后可能的执行路径。若要在运行时触发特定结果，请使用
`CompleteActivityWithOutcomesAsync`
在您的活动执行逻辑中调用该方法。

请参考以下示例活动：
```csharp
using Elsa.Workflows;
using Elsa.Workflows.Activities.Flowchart.Attributes;

[FlowNode("Pass", "Fail")]
public class PerformTask : Activity
{
    protected override async ValueTask ExecuteAsync(ActivityExecutionContext context)
    {
        await context.CompleteActivityWithOutcomesAsync("Pass");
    }
}
```
在此示例中，已定义的结果会引导流程图中的执行流向，实现基于活动结果的条件化推进。这一机制增强了工作流的灵活性与决策能力，使其能够对活动结果作出动态响应。

## 输入项 <a href="#activity-input" id="activity-input"></a>

类似于C#方法接收参数并返回结果，活动（activity）既可接收输入项，也能生成输出结果。

本质上，活动在工作流中的作用就如同程序中的语句，它是构建工作流逻辑的基础组成部分。

若要在活动中定义输入项，只需在活动类中公开公共属性。例如，
`PrintMessage`
以下活动已更新为接收消息作为输入：
```csharp
using Elsa.Workflows;

public class PrintMessage : CodeActivity
{
    public string Message { get; set; }

    protected override void Execute(ActivityExecutionContext context)
    {
        Console.WriteLine(Message);
    }
}
```
### **元数据**﻿

使用
`InputAttribute`
为您的自定义活动添加输入详细信息，使其能够轻松包含显示名称和描述。此功能提升了活动输入的清晰度，在Elsa Studio等工具中尤为实用。

以下是一个应用实例：
`InputAttribute`
应用于
`Message`
属性：
```csharp
using Elsa.Workflows;
using Elsa.Workflows.Attributes;

[Activity("MyCompany", "Print Message")]
public class PrintMessage : CodeActivity
{
    [Input(Description = "The message to print.")]
    public string Message { get; set; }

    protected override void Execute(ActivityExecutionContext context)
    {
        Console.WriteLine(Message);
    }
}
```
## **表达式**﻿

通常，您会希望通过表达式动态设置活动的输入，而非使用固定的字面值。

例如，您可能希望打印的消息来源于工作流变量，而不是硬编码在活动输入中。

为实现这一功能，您需要将输入属性类型封装在
`Input<T>`
例如，
`PrintMessage`
以下活动已修改以支持其表达式。
`Message`
输入属性：
```csharp
using Elsa.Extensions;
using Elsa.Workflows;
using Elsa.Workflows.Models;

public class PrintMessage : CodeActivity
{
    public Input<string> Message { get; set; } = default!;

    protected override void Execute(ActivityExecutionContext context)
    {
        var message = Message.Get(context);
        Console.WriteLine(message);
    }
}
```
请注意，将输入属性封装在
`Input<T>`
改变其值的访问方式：
```csharp
var message = Message.Get(context);
```
以下示例展示了如何为指定表达式：
`Message`
在使用工作流构建器API创建的工作流中的属性：
```csharp
using Elsa.Workflows;
using Elsa.Workflows.Contracts;

public class PrintMessageWorkflow : WorkflowBase
{
    protected override void Build(IWorkflowBuilder builder)
    {
        var message = builder.WithVariable<string>("Message", "Hello, World!");

        builder.Root = new PrintMessage
        {
            Message = new(context => $"The message is: {message.Get(context)}")
        };
    }
}
```
在此场景中，我们使用简单的C#委托表达式来动态确定运行时打印的消息。

或者，也可以使用其他已安装的表达式提供程序语法，例如JavaScript：
```csharp
using Elsa.JavaScript.Models;
using Elsa.Workflows;
using Elsa.Workflows.Contracts;

public class PrintMessageWorkflow : WorkflowBase
{
    protected override void Build(IWorkflowBuilder builder)
    {
        var message = builder.WithVariable<string>("Message", "Hello, World!");

        builder.Root = new PrintMessage
        {
            Message = new(JavaScriptExpression.Create("`The message is: ${variables.message}`"))
        };
    }
}
```
## 输出 <a href="#activity-output" id="activity-output"></a>

活动可以生成输出。为此，需要实现类型为
`Output<T>`
例如，以下活动会生成一个介于0到100之间的随机数：
```csharp
using Elsa.Extensions;
using Elsa.Workflows;
using Elsa.Workflows.Models;

public class GenerateRandomNumber : CodeActivity
{
    public Output<decimal> Result { get; set; } = default!;

    protected override void Execute(ActivityExecutionContext context)
    {
        var randomNumber = Random.Shared.Next(1, 100);
        Result.Set(context, randomNumber);
    }
}
```
### **元数据**﻿

与输入属性类似，输出属性也可以通过元数据来增强。

这可以通过使用
`OutputAttribute`
一个示例的
`OutputAttribute`
应用于
`Result`
属性如下：
```csharp
using Elsa.Extensions;
using Elsa.Workflows;
using Elsa.Workflows.Attributes;
using Elsa.Workflows.Models;

public class GenerateRandomNumber : CodeActivity
{
    [Output(Description = "The generated random number.")]
    public Output<decimal> Result { get; set; } = default!;

    protected override void Execute(ActivityExecutionContext context)
    {
        var randomNumber = Random.Shared.Next(1, 100);
        Result.Set(context, randomNumber);
    }
}
```
工作流用户有两种使用活动输出的方法：

1. 通过工作流变量捕获输出
2. 直接从工作流引擎的内存寄存器访问输出

让我们详细分析这两种方法。

### **通过变量捕获**﻿

以下是使用工作流变量捕获输出的方法：
```csharp
using Elsa.Workflows;
using Elsa.Workflows.Activities;
using Elsa.Workflows.Contracts;

public class GenerateRandomNumberWorkflow : WorkflowBase
{
    protected override void Build(IWorkflowBuilder builder)
    {
        var randomNumber = builder.WithVariable("RandomNumber", 0m);

        builder.Root = new Sequence
        {
            Activities =
            {
                new GenerateRandomNumber
                {
                    Result = new(randomNumber)
                },
                new PrintMessage
                {
                    Message = new(context => $"The random number is: {randomNumber.Get(context)}")
                }
            }
        };
    }
}
```
在此工作流程中，步骤包括：

* 执行
`GenerateRandomNumber`
活动
* 将活动输出捕获到名为
`RandomNumber`
* 显示一条包含该值的消息
`RandomNumber`
变量

### **直接访问**﻿

以下是如何访问输出结果：
`GenerateRandomNumber`
直接进行活动：
```csharp
using Elsa.Extensions;
using Elsa.Workflows;
using Elsa.Workflows.Activities;
using Elsa.Workflows.Contracts;

public class GenerateRandomNumberWorkflow : WorkflowBase
{
    protected override void Build(IWorkflowBuilder builder)
    {
        builder.Root = new Sequence
        {
            Activities =
            {
                new GenerateRandomNumber
                {
                    Name = "GenerateRandomNumber1"
                },
                new PrintMessage
                {
                    Message = new(context => $"The random number is: {context.GetOutput("GenerateRandomNumber1", "Result")}")
                }
            }
        };
    }
}
```
这种方法需要指定将要访问其输出的活动名称以及输出属性的名称。

另一种类型安全的方法是先将活动声明为局部变量。这样便能够同时引用活动及其输出，如下所示：
```csharp
using Elsa.Extensions;
using Elsa.Workflows;
using Elsa.Workflows.Activities;
using Elsa.Workflows.Contracts;

public class GenerateRandomNumberWorkflow : WorkflowBase
{
    protected override void Build(IWorkflowBuilder builder)
    {
        var generateRandomNumber = new GenerateRandomNumber();

        builder.Root = new Sequence
        {
            Activities =
            {
                generateRandomNumber,
                new PrintMessage
                {
                    Message = new(context => $"The random number is: {generateRandomNumber.GetOutput<GenerateRandomNumber, decimal>(context, x => x.Result)}")
                }
            }
        };
    }
}
```
虽然两种方法都能有效管理活动输出，但需注意一个关键区别：活动输出具有瞬时性，仅存在于当前执行周期内。

若需在多个执行周期外访问输出值，建议将输出值捕获至变量中，因为变量本身具有持久化特性。

## 依赖注入 <a href="#activity-dependency-injection" id="activity-dependency-injection"></a>

要在活动中使用服务，您可以通过以下方式获取：
`context`
在活动的
`ExecuteAsync`
方法。这使得在工作流中可以轻松使用依赖注入。

以下是在活动中使用服务的简单示例：
```csharp
using Elsa.Extensions;
using Elsa.Workflows;

public class GetWeatherForecast : CodeActivity<WeatherForecast>
{
    protected override async ValueTask ExecuteAsync(ActivityExecutionContext context)
    {
        var apiClient = context.GetRequiredService<IWeatherApi>();
        var forecast = await apiClient.GetWeatherAsync();
        context.SetResult(forecast);
    }
}
```
{% hint style="info" %}
选择服务定位而非构造器注入

Elsa 优先采用服务定位模式而非构造器依赖注入，以便更轻松地在工作流定义中创建活动实例。若使用基于构造器的依赖注入，会加大通过编程方式构建和修改工作流图的难度。
{% endhint %}

## 阻塞活动﻿ <a href="#blocking-activities" id="blocking-activities"></a>

阻塞活动在工作流设计中代表一个重要概念，它使得工作流能够暂停执行，直至指定的外部事件发生。这类活动不会立即完成，而是会生成一个书签（类似于占位符），当满足所需条件时，工作流可以从同一位置恢复执行。该机制对于协调异步操作或等待外部输入特别有用。阻塞活动的示例包括：
`Event`
和
`Delay`
活动。

以下是一个阻塞活动的示例，该活动会创建一个书签来暂停其执行，等待外部触发以继续：
```csharp
using Elsa.Workflows;

public class MyEvent : Activity
{
    protected override void Execute(ActivityExecutionContext context)
    {
        context.CreateBookmark("MyEvent");
    }
}
```
以下是添加该功能的步骤：
`MyEvent`
将活动添加到工作流：
```csharp
public class MyEventWorkflow : WorkflowBase
{
    protected override void Build(IWorkflowBuilder builder)
    {
        builder.Root = new Sequence
       {
           Activities =
           {
               new WriteLine("Starting workflow..."),
               new MyEvent(), // This will block further execution until the MyEvent's bookmark is resumed.
               new WriteLine("Event occurred!")
           }
       };
    }
}
```
当工作流启动后，它会持续运行直至到达
`MyEvent`
活动。此时，工作流将暂停，创建一个书签，并等待外部信号以继续执行。在等待期间，工作流引擎无需执行其他操作，因此它会保存工作流实例并将其从内存中移除。

要从书签恢复工作流，系统需要以下信息：

* 启动书签的活动类型
* 由活动生成的书签有效载荷

如何使用...恢复工作流
`IWorkflowRuntime`
:

请按照以下步骤，通过使用阻塞活动中的书签负载来重新启动工作流：
`IWorkflowRuntime`
您好！请问有什么我可以帮助您的吗？
```csharp
var bookmarkPayload = "MyEvent";
var activityTypeName = ActivityTypeNameHelper.GenerateTypeName<MyEvent>();
await _workflowRuntime.TriggerWorkflowsAsync(activityTypeName, bookmarkPayload);
```
此方法可轻松添加至API控制器，以便在外部事件发生时恢复工作流运行。

## 触发器﻿ <a href="#activity-triggers" id="activity-triggers"></a>

触发器是一种特殊活动，专用于响应特定外部事件（如HTTP请求或消息队列中的消息）来启动工作流。该功能使工作流能够动态响应外部刺激，从而在各种自动化流程中具备高度灵活性。

举例来说，
`MyEvent`
之前被讨论为阻塞活动的活动，也可以被调整为作为触发器来使用：
```csharp
using Elsa.Extensions;
using Elsa.Workflows;

namespace Elsa.Server.Web.Activities;

public class MyEvent : Trigger
{
    protected override async ValueTask ExecuteAsync(ActivityExecutionContext context)
    {
        if (context.IsTriggerOfWorkflow())
        {
            await context.CompleteActivityAsync();
            return;
        }

        context.CreateBookmark("MyEvent");
    }

    protected override object GetTriggerPayload(TriggerIndexingContext context)
    {
        return "MyEvent";
    }
}
```
通过使用
`ITrigger`
接口或继承自
`Trigger`
当一个活动成为触发器时，它便能够驱动诸如（服务名称）等服务的运行。
`IWorkflowRuntime`
基于特定事件启动工作流，是创建响应式和事件驱动型工作流的关键所在。

理解工作流中的触发器活动至关重要。这些活动会检查自身是否直接启动了当前执行：若确实由它们触发，则会立即完成操作，而非暂停工作流等待外部触发。这种机制可避免工作流在启动阶段停滞，确保其仅在后续需要时才暂停运行。

通过运用此机制，当诸如（事件发生时），工作流即可实现自动启动。
`MyEvent`
活动发生。以下是一个工作流程示例
```csharp
public class MyEventWorkflow : WorkflowBase
{
    protected override void Build(IWorkflowBuilder builder)
    {
        builder.Root = new Sequence
       {
           Activities =
           {
               new MyEvent
               {
                    CanStartWorkflow = true // Enable this activity to start this workflow when triggered.
               },
               new WriteLine("Event occurred!")
           }
       };
    }
}
```
设置
`CanStartWorkflow`
属性
`true`
关于触发器活动。这允许活动启动工作流，对于激活工作流触发器至关重要。

要通过编程方式使用
`MyEvent`
触发时，应用与恢复书签相同的代码
`IWorkflowRuntime`
您好！请问有什么可以帮您的吗？
```csharp
var bookmarkPayload = "MyEvent";
var activityTypeName = ActivityTypeNameHelper.GenerateTypeName<MyEvent>();
await _workflowRuntime.TriggerWorkflowsAsync(activityTypeName, bookmarkPayload);
```
The
`IWorkflowRuntime`
服务是一项用于处理工作流流程的实用服务，例如启动新工作流或恢复暂停的工作流。它使开发人员能够轻松创建适应不同事件的工作流，从而提升应用程序的交互性和响应能力。

## 注册活动﻿ <a href="#registering-activities" id="registering-activities"></a>

在工作流中使用活动前，需先在活动注册表中进行注册。

最简单的注册方式是通过应用程序的启动代码实现。例如，以下Program.cs文件展示了如何注册
`PrintMessage`
活动：
```csharp
services.AddElsa(elsa => elsa
    .AddActivity<PrintMessage>()
);
```
或者，要注册特定程序集中的所有活动，
`AddActivitiesFrom<TMarker>`
可以使用扩展方法：
```csharp
services.AddElsa(elsa => elsa
    .AddActivitiesFrom<Program>()
);
```
该方法会注册包含指定类型的程序集内发现的所有活动。标记类型可以是程序集中的任意类，不一定必须是活动类。

## 活动提供程序﻿ <a href="#activity-providers" id="activity-providers"></a>

活动可以通过多种方式提供给系统。活动的类型从根本上由**活动描述符**表示。

活动描述符由**活动提供程序**提供。Elsa 开箱即用自带一个这样的实现，即
`TypedActivityProvider`
该提供程序根据实现.NET类型的活动生成活动描述符。
`IActivity`
接口。

该抽象层支持动态生成活动描述符源的高级应用场景。

设想这样一个场景：您需要基于Open API规范生成活动。每个资源操作都会自动转化为活动实例，而非采用传统
`SendHttpRequest`
直接开发活动。

要开发自定义活动提供程序，请按照以下步骤操作：

1. 实现
`Elsa.Workflows.Contracts.IActivityProvider`
2. 向系统注册您的自定义活动提供程序。

以下是一个活动提供程序的示例实现，该程序根据水果列表动态生成活动。
```csharp
using Elsa.Extensions;
using Elsa.Workflows.Contracts;
using Elsa.Workflows.Models;

namespace Elsa.Server.Web.Activities;

public class FruitActivityProvider(IActivityFactory activityFactory) : IActivityProvider
{
    public ValueTask<IEnumerable<ActivityDescriptor>> GetDescriptorsAsync(CancellationToken cancellationToken = default)
    {
        var fruits = new[]
        {
            "Apples", "Bananas", "Cherries",
        };

        var activities = fruits.Select(x =>
        {
            var fullTypeName = $"Demo.Buy{x}";
            return new ActivityDescriptor
            {
                TypeName = fullTypeName,
                Name = $"Buy{x}",
                Namespace = "Demo",
                DisplayName = $"Buy {x}",
                Category = "Fruits",
                Description = $"Buy {x} from the store.",
                Constructor = context =>
                {
                    var activity = activityFactory.Create<PrintMessage>(context);

                    activity.Message = new($"Buying {x}...");
                    activity.Type = fullTypeName;
                    return activity;
                }
            };
        }).ToList();

        return new(activities);
    }
}
```
该提供者利用一个简单的水果名称数组作为数据源，为每种水果生成活动描述符，象征"购买（水果）"活动。

如需注册此提供者，请使用
`AddActivityProvider<T>`
扩展方法：
```
services.AddActivityProvider<FruitActivityProvider>();
```
{% hint style="info" %}
**编程式工作流与动态活动**

目前，动态提供的活动无法在编程式工作流中使用。

此功能存在一个待解决的问题：[https://github.com/elsa-workflows/elsa-core/issues/5162](https://github.com/elsa-workflows/elsa-core/issues/5162)
{% endhint %}

## 总结 <a href="#summary" id="summary"></a>

在本主题中，我们探讨了自定义活动的创建、注册和使用。这些在工作流开发中至关重要，因为它们允许在工作流中包含特定领域的操作。

用心翻译，只为分享。您的打赏将使开源文档的维护更具可持续性。
<img src="../.gitbook/assets/skm.jpg" alt="">
