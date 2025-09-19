# 外部应用程序交互

一个常见场景是使用独立的工作流服务器处理任务编排，并由另一个独立应用程序负责执行这些任务。

为演示这种协作模式，我们将创建两个通过**Webhook**相互通信的ASP.NET Core Web应用程序：

* **ElsaServer**：基于[本指南](../application-types/elsa-server.md)创建的ASP.NET Core Web应用程序脚手架
* **Onboarding**：另一个ASP.NET Core Web应用程序，提供Webhook端点接收工作流服务器事件，并为用户提供查看和完成任务的可视化界面

这两个应用将共同实现员工入职流程。工作流服务器负责流程编排，而入职应用则负责执行工作流服务器请求的各个任务。工作流服务器将利用
`RunTask`
用于请求由 _Onboarding_ 应用执行任务的活动。

这些任务将由人工用户完成。当任务被标记为完成后，系统会以 HTTP 请求的形式向工作流服务器发送信号，随后流程将进入下一步骤。

## 开始前的准备 <a href="#before-you-start" id="before-you-start"></a>

本指南需要以下组件：

* [Elsa Server](../application-types/elsa-server.md) 项目
* [Elsa Studio](../getting-started/containers/docker.md#elsa-studio) 容器

准备就绪后请返回此处继续操作。

## Elsa Server <a href="#elsa-server" id="elsa-server"></a>

我们将首先配置 Elsa Server 项目，使其具备发送 Webhook 事件的能力。

### 配置 Webhooks <a href="#webhooks" id="webhooks"></a>

{% stepper %}
{% step %}
### 添加 Webhooks 包

在 ElsaServer.csproj 中添加以下包：
```bash
dotnet add package Elsa.Webhooks
```
{% endstep %}

{% step %}
### 更新 Program.cs

为启用 webhook 功能，请更新
`Program.cs`
通过将以下代码添加到Elsa构建器委托中：

{% code title="Program.cs" %}
```csharp
elsa.UseWebhooks(webhooks => webhooks.ConfigureSinks += options => 
    builder.Configuration.GetSection("Webhooks")
    .Bind(options)
);
```
{% endcode %}

这将从
`appsettings.json`
接下来，我们对其进行配置。
{% endstep %}

{% step %}
### 更新 appsettings.json 文件

更新
`appsettings.json`
通过添加以下部分：

{% code title="appsettings.json" %}
```json
"Webhooks": {
    "Sinks": [
        {
            "Id": "1",
            "Name": "Run Task",
            "Filters": [
                {
                    "EventType": "Elsa.RunTask"
                }
            ],
            "Url": "https://localhost:5002/api/webhooks/run-task"
        }
    ]
}
```
通过此设置，每当工作流服务器触发时，都会调用已配置的URL。
`RunTask`
活动执行。
{% endstep %}
{% endstepper %}

## 创建工作流

我们将了解如何通过编程方式和设计器两种方式创建工作流。

### 编程方式

要创建入职工作流，请按以下步骤操作：

{% stepper %}
{% step %}
**创建工作流类**

创建一个名为
`Onboarding`
{% code title="Workflows/Onboarding.cs" %}
```csharp
using Elsa.Extensions;
using Elsa.Workflows;
using Elsa.Workflows.Activities;
using Elsa.Workflows.Contracts;
using Elsa.Workflows.Runtime.Activities;
using Parallel = Elsa.Workflows.Activities.Parallel;

namespace ElsaServer.Workflows;

public class Onboarding : WorkflowBase
{
    protected override void Build(IWorkflowBuilder builder)
    {
        var employee = builder.WithVariable<object>();
        builder.Root = new Sequence
        {
            Activities =
            {
                new SetVariable
                {
                    Variable = employee,
                    Value = new(context => context.GetInput("Employee"))
                },
                new RunTask("Create Email Account")
                {
                    Payload = new(context => new Dictionary<string, object>
                    {
                        ["Employee"] = employee.Get(context)!,
                        ["Description"] = "Create an email account for the new employee."
                    })
                },
                new Parallel
                {
                    Activities =
                    {
                        new RunTask("Create Slack Account")
                        {
                            Payload = new(context => new Dictionary<string, object>
                            {
                                ["Employee"] = employee.Get(context)!,
                                ["Description"] = "Create a Slack account for the new employee."
                            })
                        },
                        new RunTask("Create GitHub Account")
                        {
                            Payload = new(context => new Dictionary<string, object>
                            {
                                ["Employee"] = employee.Get(context)!,
                                ["Description"] = "Create a GitHub account for the new employee."
                            })
                        },
                        new RunTask("Add to HR System")
                        {
                            Payload = new(context => new Dictionary<string, object>
                            {
                                ["Employee"] = employee.Get(context)!,
                                ["Description"] = "Add the new employee to the HR system."
                            })
                        }
                    }
                },
                new End()
            }
        };
    }
}
```
{% endcode %}

上述工作流将自动在流程引擎中注册，因为Elsa服务器配置为查找与
`Program`
类。

完成上述设置后，接下来我们将创建_入职_应用程序。
{% endstep %}
{% endstepper %}

### 设计器

我们将使用 Elsa Studio 创建[以下工作流](https://raw.githubusercontent.com/elsa-workflows/elsa-guides/main/src/guides/external-app-interaction/employee-onboarding.json)：

<figure><img src="../.gitbook/assets/onboarding-workflow-designer.png" alt=""><figcaption></figcaption></figure>

{% hint style="info" %}
**下载与导入**

您可下载该工作流并通过 Elsa Studio 进行导入。
{% endhint %}

#### **设计工作流**﻿

启动工作流服务器应用程序及连接到该服务器的 Elsa Studio 容器。

请按以下步骤创建工作流：

{% stepper %}
{% step %}
**创建工作流**

* [ ] 从主菜单选择 **Workflows | Definitions** 并点击 **Create Workflow** 按钮
* [ ] 输入
`Employee Onboarding`
在**名称**字段中输入。
* [ ] 点击**确定**创建工作流。
{% endstep %}

{% step %}
**添加员工变量**

稍后执行工作流时，我们将发送待入职员工的相关信息。

为获取此员工输入信息，我们会将其存储在一个名为
`Employee`
从**变量**选项卡中，创建一个名为
`Employee`
类型为
`Object`
{% endstep %}

{% step %}
**添加设置员工活动**

从活动选择器中，将**设置变量**活动拖放至设计画布，并按以下方式配置其输入字段：

* 变量\
  员工
* 值

{% tabs %}
{% tab title="JavaScript" %}
```javascript
getInput("Employee")
```
{% endtab %}

{% tab title="C#" %}
```csharp
return Input.Get("Employee");
```
{% endtab %}
{% endtabs %}
{% endstep %}

{% step %}
**添加创建邮箱账户活动**

现在需要为新员工创建一个邮箱账户。

工作流服务器本身不会执行此任务，而是会向我们稍后将创建的入职应用程序发送一个webhook事件。

为了发送这个webhook事件，我们利用"运行任务"活动。

将**运行任务**活动添加到设计界面，并按如下方式配置：

* **任务名称**\
`Create Email Account`
* **载荷**

{% tabs %}
{% tab title="JavaScript" %}
```javascript
return { 
   employee: getEmployee(), 
   description: "Create an email account for the new employee." 
}
```
{% endtab %}

{% tab title="C#" %}
```csharp
return new
{
   Employee = Variables.Employee,
   Description = "Create an email account for the new employee." 
};
```
{% endtab %}
{% endtabs %}
{% endstep %}

{% step %}
**添加创建Slack账户活动**

现在已为新员工设置好电子邮件账户，接下来需要配置其Slack账户。

与创建电子邮件账户任务类似，工作流应通过另一个"运行任务"活动向Onboarding应用程序发送webhook事件。

在设计界面添加**运行任务**活动，并按以下方式配置：

* **任务名称**\
`Create Slack Account`
* **
`Payload`
**

{% tabs %}
{% tab title="JavaScript" %}
```javascript
return {
    employee: getEmployee(),
    description: "Create a Slack account for the new employee."
}
```
{% endtab %}

{% tab title="C#" %}
```csharp
return new {
    Employee = Variables.Employee,
    Description = "Create a Slack account for the new employee."
};
```
{% endtab %}
{% endtabs %}
{% endstep %}

{% step %}
**添加创建 GitHub 账户活动**

在创建 Slack 账户的同时，Onboarding 应用应当能够同步创建 GitHub 账户。

此处同样需要通过另一个运行任务（Run Task）活动向 Onboarding 应用发送 webhook 事件。

在设计界面添加另一个**运行任务**活动，并按如下方式配置：

* **任务名称**\
  创建 GitHub 账户
* **有效载荷**

{% tabs %}
{% tab title="JavaScript" %}
```javascript
return {
    employee: getEmployee(),
    description: "Create a GitHub account for the new employee."
}
```
{% endtab %}

{% tab title="C#" %}
```python
return new {
    Employee = Variables.Employee,
    Description = "Create a GitHub account for the new employee."
};
```
{% endtab %}
{% endtabs %}
{% endstep %}

{% step %}
**添加至人力资源系统活动**

在为新员工配置Slack账户和GitHub账户的同时，应当将其信息录入人力资源系统。

正如您可能已经想到的，工作流需要通过另一个"运行任务"活动向入职系统发送webhook事件。

在设计界面添加另一个**运行任务**活动，并按以下方式配置：

* **任务名称**\
  添加至人力资源系统
* **有效载荷**

{% tabs %}
{% tab title="JavaScript" %}
```javascript
return {
    employee: getEmployee(),
    description: "Add the new employee to the HR system."
}
```
{% endtab %}

{% tab title="C#" %}
```python
return new {
    Employee = Variables.Employee,
    Description = "Add the new employee to the HR system."
};
```
{% endtab %}
{% endtabs %}
{% endstep %}

{% step %}
**添加结束活动**

尽管此步骤为可选，但通常建议明确标示工作流的结束。
{% endstep %}

{% step %}
### 连接活动

现在所有组件已就位，请按照[上方示意图](external-application-interaction.md#designer)所示将它们连接起来。
{% endstep %}

{% step %}
### 发布工作流

在调用工作流之前，需点击**发布**按钮将更改发布。
{% endstep %}
{% endstepper %}

## 创建入职申请系统

我们将基于MVC Web应用程序模板创建新项目来构建入职申请系统。

该应用程序的核心功能是接收来自工作流服务器的Webhook事件，并在数据库中创建任务记录。

应用程序界面将展示这些任务的列表，并允许用户点击**完成**按钮。

点击该按钮后，系统将向工作流服务器发送HTTP请求以恢复入职工作流的执行。

<figure><img src="../.gitbook/assets/onboarding-task-list.png" alt=""><figcaption></figcaption></figure>

请按以下步骤创建_入职申请_系统：

{% stepper %}
{% step %}
创建项目

执行以下命令生成新的MVC应用程序：
```bash
dotnet new mvc -o Onboarding
```
{% endstep %}

{% step %}
添加依赖包

进入项目目录：
```bash
cd Onboarding
```
然后添加以下包：
```bash
dotnet add package Microsoft.EntityFrameworkCore
dotnet add package Microsoft.EntityFrameworkCore.Sqlite
dotnet add package Microsoft.EntityFrameworkCore.Design
dotnet add package Microsoft.EntityFrameworkCore.Sqlite.Design
dotnet add package Elsa.EntityFrameworkCore
dotnet add package Elsa.EntityFrameworkCore.Sqlite
```
{% endstep %}

{% step %}
### 创建 OnboardingTask 实体

在本应用中，我们将使用 Entity Framework Core 将引导任务存储至 SQLite 数据库。首先，通过创建名为
`OnboardingTask`
{% code title="Entities/OnboardingTask.cs" %}
```csharp
namespace Onboarding.Entities;

/// <summary>
/// A task that needs to be completed by the user.
/// </summary>
public class OnboardingTask
{
    /// <summary>
    /// The ID of the task.
    /// </summary>
    public long Id { get; set; }

    /// <summary>
    /// An external ID that can be used to reference the task.
    /// </summary>
    public string ExternalId { get; set; } = default!;

    /// <summary>
    /// The ID of the onboarding process that the task belongs to.
    /// </summary>
    public string ProcessId { get; set; } = default!;

    /// <summary>
    /// The name of the task.
    /// </summary>
    public string Name { get; set; } = default!;

    /// <summary>
    /// The task description.
    /// </summary>
    public string Description { get; set; } = default!;

    /// <summary>
    /// The name of the employee being onboarded.
    /// </summary>
    public string EmployeeName { get; set; } = default!;

    /// <summary>
    /// The email address of the employee being onboarded.
    /// </summary>
    public string EmployeeEmail { get; set; } = default!;

    /// <summary>
    /// Whether the task has been completed.
    /// </summary>
    public bool IsCompleted { get; set; }

    /// <summary>
    /// The date and time when the task was created.
    /// </summary>
    public DateTimeOffset CreatedAt { get; set; }

    /// <summary>
    /// The date and time when the task was completed.
    /// </summary>
    public DateTimeOffset? CompletedAt { get; set; }
}
```
{% endcode %}
{% endstep %}

{% step %}
**入职数据库上下文 (OnboardingDbContext)**

接下来，我们创建数据库上下文：

{% code title="Data/OnboardingDbContext.cs" %}
```csharp
using Onboarding.Entities;
using Microsoft.EntityFrameworkCore;

namespace Onboarding.Data;

public class OnboardingDbContext(DbContextOptions<OnboardingDbContext> options) : DbContext(options)
{
    public DbSet<OnboardingTask> Tasks { get; set; } = default!;
}
```
{% endcode %}
{% endstep %}

{% step %}
**Program.cs**

更新
`Program.cs`
要将数据库上下文（DB Context）注册到依赖注入（DI）中：

{% code title="Program.cs" %}
```csharp
builder.Services.AddDbContextFactory<OnboardingDbContext>(options => options.UseSqlite("Data Source=onboarding.db"));
```
{% endcode %}  
{% endstep %}  

{% step %}  
### 创建迁移  

为了让应用程序自动生成必要的数据库结构，我们需要生成迁移类。  

运行以下命令来完成此操作：
```bash
dotnet ef migrations add Initial
```
{% endstep %}

{% step %}
### 应用迁移

运行以下命令以应用迁移：
```bash
dotnet ef database update
```
这将应用迁移并在 onboarding.db SQLite 数据库中生成 Task 表。
{% endstep %}

{% step %}
**任务列表用户界面**

现在我们已经设置好了数据库访问层，接下来让我们着手开发用于显示任务列表的用户界面。为此，我们将首先引入一个名为
`IndexViewModel`
对于
`Index`
行动
`homeController`
{% code title="Views/Home/IndexViewModel.cs" %}
```csharp
using Onboarding.Entities;

namespace Onboarding.Views.Home;

public class IndexViewModel(ICollection<OnboardingTask> tasks)
{
    public ICollection<OnboardingTask> Tasks { get; set; } = tasks;
}
```
{% endcode %}
{% endstep %}

{% step %}
**HomeController**

更新
`Index`
行动
`HomeController`
要使用视图模型：

{% code title="Controllers/HomeController.cs" %}
```csharp
using System.Diagnostics;
using Microsoft.AspNetCore.Mvc;
using Microsoft.EntityFrameworkCore;
using Onboarding.Data;
using Onboarding.Models;
using Onboarding.Services;
using Onboarding.Views.Home;

namespace Onboarding.Controllers;

public class HomeController(OnboardingDbContext dbContext, ElsaClient elsaClient, ILogger<HomeController> logger) : Controller
{
    public async Task<IActionResult> Index(CancellationToken cancellationToken)
    {
        var tasks = await dbContext.Tasks.Where(x => !x.IsCompleted).ToListAsync(cancellationToken: cancellationToken);
        var model = new IndexViewModel(tasks);
        return View(model);
    }

    public IActionResult Privacy()
    {
        return View();
    }

    [ResponseCache(Duration = 0, Location = ResponseCacheLocation.None, NoStore = true)]
    public IActionResult Error()
    {
        return View(new ErrorViewModel { RequestId = Activity.Current?.Id ?? HttpContext.TraceIdentifier });
    }
}
```
{% endcode %}
{% endstep %}

{% step %}
**Index.cshtml**

更新
`Index.cshtml`
任务列表显示视图：

{% code title="Views/Home/Index.cshtml" %}
```cshtml
@model Onboarding.Views.Home.IndexViewModel
@{
    ViewData["Title"] = "Home Page";
}

<div class="text-center">
    <h1 class="display-4">Tasks</h1>
    <p>Please complete the following tasks.</p>
</div>

<div class="container">
    <table class="table table-bordered table-hover">
        <thead class="table-light">
        <tr>
            <th scope="col">Task ID</th>
            <th scope="col">Name</th>
            <th scope="col">Description</th>
            <th scope="col">Employee</th>
            <th scope="col"></th>
        </tr>
        </thead>
        <tbody>
        @foreach (var task in Model.Tasks)
        {
            <tr>

                <th scope="row">@task.Id</th>
                <td>@task.Name</td>
                <td>@task.Description</td>
                <td>@($"{task.EmployeeName} <{task.EmployeeEmail}>")</td>
                <td>
                    <form asp-action="CompleteTask">
                        <input type="hidden" name="TaskId" value="@task.Id"/>
                        <button type="submit" class="btn btn-primary">Complete</button>
                    </form>
                </td>
            </tr>
        }
        </tbody>
    </table>
</div>
```
{% endcode %}
{% endstep %}

{% step %}
**处理任务完成**

该
`HomeController`
能够列出待处理任务。现在，让我们为其添加另一个操作，用于处理用户点击"完成"按钮时的事件。

请将以下操作方法添加到
`HomeController`
您好！请问有什么我可以帮助您的吗？
```csharp
public async Task<IActionResult> CompleteTask(int taskId, CancellationToken cancellationToken)
{
    var task = dbContext.Tasks.FirstOrDefault(x => x.Id == taskId);

    if (task == null)
        return NotFound();

    await elsaClient.ReportTaskCompletedAsync(task.ExternalId, cancellationToken: cancellationToken);

    task.IsCompleted = true;
    task.CompletedAt = DateTimeOffset.Now;

    dbContext.Tasks.Update(task);
    await dbContext.SaveChangesAsync(cancellationToken);

    return RedirectToAction("Index");
}
```
完整的控制器应如下所示：

{% code title="Controllers/HomeController.cs" %}
```csharp
using System.Diagnostics;
using Microsoft.AspNetCore.Mvc;
using Microsoft.EntityFrameworkCore;
using Onboarding.Data;
using Onboarding.Models;
using Onboarding.Services;
using Onboarding.Views.Home;

namespace Onboarding.Controllers;

public class HomeController(OnboardingDbContext dbContext, ElsaClient elsaClient, ILogger<HomeController> logger) : Controller
{
    public async Task<IActionResult> Index(CancellationToken cancellationToken)
    {
        var tasks = await dbContext.Tasks.Where(x => !x.IsCompleted).ToListAsync(cancellationToken: cancellationToken);
        var model = new IndexViewModel(tasks);
        return View(model);
    }
    
    public async Task<IActionResult> CompleteTask(int taskId, CancellationToken cancellationToken)
    {
        var task = dbContext.Tasks.FirstOrDefault(x => x.Id == taskId);

        if (task == null)
            return NotFound();

        await elsaClient.ReportTaskCompletedAsync(task.ExternalId, cancellationToken: cancellationToken);

        task.IsCompleted = true;
        task.CompletedAt = DateTimeOffset.Now;

        dbContext.Tasks.Update(task);
        await dbContext.SaveChangesAsync(cancellationToken);

        return RedirectToAction("Index");
    }

    public IActionResult Privacy()
    {
        return View();
    }

    [ResponseCache(Duration = 0, Location = ResponseCacheLocation.None, NoStore = true)]
    public IActionResult Error()
    {
        return View(new ErrorViewModel { RequestId = Activity.Current?.Id ?? HttpContext.TraceIdentifier });
    }
}
```
{% endcode %}

以上代码清单使用了
`ElsaClient`
{% 步骤 %}
**报告任务完成**，我们将在下一步创建此功能。
{% 结束步骤 %}

{% 步骤 %}
**Elsa API 客户端**

为了与 Elsa 服务器的 REST API 进行交互，我们将创建一个名为
`ElsaClient`
创建一个名为
`ElsaClient`
{% code title="Services/ElsaClient.cs" %}
```csharp
namespace Onboarding.Services;

/// <summary>
/// A client for the Elsa API.
/// </summary>
public class ElsaClient(HttpClient httpClient)
{
    /// <summary>
    /// Reports a task as completed.
    /// </summary>
    /// <param name="taskId">The ID of the task to complete.</param>
    /// <param name="result">The result of the task.</param>
    /// <param name="cancellationToken">An optional cancellation token.</param>
    public async Task ReportTaskCompletedAsync(string taskId, object? result = default, CancellationToken cancellationToken = default)
    {
        var url = new Uri($"tasks/{taskId}/complete", UriKind.Relative);
        var request = new { Result = result };
        await httpClient.PostAsJsonAsync(url, request, cancellationToken);
    }
}
```
{% endcode %}
{% endstep %}

{% step %}
**注册Elsa客户端**

更新
`Program.cs`
请按如下方式配置Elsa HTTP客户端：

{% code title="Program.cs" %}
```csharp
var configuration = builder.Configuration;

builder.Services.AddHttpClient<ElsaClient>(httpClient =>
{
    var url = configuration["Elsa:ServerUrl"]!.TrimEnd('/') + '/';
    var apiKey = configuration["Elsa:ApiKey"]!;
    httpClient.BaseAddress = new Uri(url);
    httpClient.DefaultRequestHeaders.Authorization = new AuthenticationHeaderValue("ApiKey", apiKey);
});
```
{% endcode %}
{% endstep %}

{% step %}
**appsettings.json**

上一步中使用的 Elsa 配置节在 appsettings.json 中定义如下：

{% code title="appsettings.json" %}
```json
{
    "Elsa": {
        "ServerUrl": "https://localhost:5001/elsa/api",
        "ApiKey": "00000000-0000-0000-0000-000000000000"
    }
}
```
{% endcode %}
{% endstep %}

{% step %}
**接收Webhook**

现在我们已有显示任务列表的功能，接下来需要设置一个能够从工作流服务器接收任务的webhook控制器。

创建一个名为
`WebhookController`
{% code title="Controllers/WebhookController.cs" %}
```csharp
using Onboarding.Data;
using Onboarding.Entities;
using Onboarding.Models;
using Microsoft.AspNetCore.Mvc;

namespace Onboarding.Controllers;

[ApiController]
[Route("api/webhooks")]
public class WebhookController(OnboardingDbContext dbContext) : Controller
{
    [HttpPost("run-task")]
    public async Task<IActionResult> RunTask(WebhookEvent webhookEvent)
    {
        var payload = webhookEvent.Payload;
        var taskPayload = payload.TaskPayload;
        var employee = taskPayload.Employee;

        var task = new OnboardingTask
        {
            ProcessId = payload.WorkflowInstanceId,
            ExternalId = payload.TaskId,
            Name = payload.TaskName,
            Description = taskPayload.Description,
            EmployeeEmail = employee.Email,
            EmployeeName = employee.Name,
            CreatedAt = DateTimeOffset.Now
        };

        await dbContext.Tasks.AddAsync(task);
        await dbContext.SaveChangesAsync();

        return Ok();
    }
}
```
{% endcode %}

以上代码清单使用了
`WebhookEvent`
用于反序列化Webhook有效载荷的模型。该
`WebhookEvent`
相关模型定义如下：

{% code title="Models/WebhookEvent.cs" %}
```csharp
namespace Onboarding.Models;

public record WebhookEvent(string EventType, RunTaskWebhook Payload, DateTimeOffset Timestamp);
public record RunTaskWebhook(string WorkflowInstanceId, string TaskId, string TaskName, TaskPayload TaskPayload);
public record TaskPayload(Employee Employee, string Description);
public record Employee(string Name, string Email);
```
{% endcode %}  
{% endstep %}  
{% endstepper %}  

## 运行入门流程 <a href="#running-the-onboarding-process" id="running-the-onboarding-process"></a>  

现在，Elsa 服务器和入门应用都已准备就绪，让我们来尝试运行。  

{% stepper %}  
{% step %}  
**启动入门应用**  

运行入门项目：
```bash
dotnet run --urls=https://localhost:5002
```
{% endstep %}

{% step %}
**启动入职工作流**

要启动入职工作流的新执行实例，我们将向Elsa服务器的REST API发送一个HTTP请求，该API能够通过工作流定义ID执行工作流并接收输入参数。

我们将发送一个代表待入职新员工的简短JSON数据作为输入：
```bash
curl --location 'https://localhost:5001/elsa/api/workflow-definitions/{workflow_definition_id}/execute' \
        --header 'Content-Type: application/json' \
        --header 'Authorization: ApiKey 00000000-0000-0000-0000-000000000000' \
        --data-raw '{
        "input": {
            "Employee": {
            "Name": "Alice Smith",
            "Email": "alice.smith@acme.com"
        }
    }
}'
```
请确保替换
`{workflow_definition_id}`
{% step %}  
**查看任务**  

上述请求执行后，系统将在数据库中创建新任务，并显示于Web应用程序中：  

<figure><img src="../.gitbook/assets/onboarding-task-list-view.png" alt=""><figcaption></figcaption></figure>  
{% endstep %}  

{% step %}  
### 完成任务  

点击"Complete"按钮后，任务将在数据库中标记为已完成，工作流将继续执行。刷新任务列表页面时，该任务会消失，但数据库中会生成3个新任务：  

<figure><img src="../.gitbook/assets/onboarding-task-list-2.png" alt=""><figcaption></figcaption></figure>  
{% endstep %}  

{% step %}  
### 工作流完成  

当所有任务完成后，工作流将标记为已完成状态：  

<figure><img src="../.gitbook/assets/onboarding-workflow-completed.png" alt=""><figcaption></figcaption></figure>  
{% endstep %}  
{% endstepper %}  

## 总结 <a href="#summary" id="summary"></a>  

本指南演示了如何搭建Elsa Server项目并配置其向**Onboarding**应用发送Webhook事件。  

我们了解了如何利用**运行任务(Run Task)**活动生成运行任务Webhook事件，并通过Onboarding应用调用Elsa REST API将指定任务上报为已完成状态，从而驱动工作流继续执行。  

## 源代码 <a href="#source-code" id="source-code"></a>  

本指南完整代码请参见[此处](https://github.com/elsa-workflows/elsa-guides/tree/main/src/guides/external-app-interaction)。  

（注：根据技术文档翻译规范，保留所有专有名词原文格式，包括Elsa Server/Run Task/Webhook/REST API等术语，并确保代码链接与图片路径保持不变）

用心翻译，只为分享。您的打赏将使开源文档的维护更具可持续性。
<img src="../.gitbook/assets/skm.jpg" alt="">
