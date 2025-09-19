---
description: >-
  在本主题中，我们将设置一个简单的控制台应用程序和一个能够承载并执行工作流的 ASP.NET Core 应用程序。
---
# Hello World

## 控制台 <a href="#setup" id="setup"></a>

{% stepper %}
{% step %}
#### 创建控制台应用程序

首先创建一个新的控制台应用程序：
```bash
dotnet new console -n "ElsaConsole"
```
{% endstep %}

{% step %}
#### 添加依赖包

进入新创建项目的根目录，并添加以下依赖包：
```bash
cd ElsaConsole
dotnet add package Elsa
```
{% endstep %}

{% step %}
**修改 Program.cs**

打开
`Program.cs`
并将其内容替换为以下内容：
```csharp
using Elsa.Extensions;
using Microsoft.Extensions.DependencyInjection;
using Elsa.Extensions;
using Elsa.Workflows.Activities;
using Elsa.Workflows;
using Microsoft.Extensions.DependencyInjection;

// Setup service container.
var services = new ServiceCollection();

// Add Elsa services to the container.
services.AddElsa();

// Build the service container.
var serviceProvider = services.BuildServiceProvider();

// Instantiate an activity to run.
var activity = new Sequence
{
    Activities =
    {
        new WriteLine("Hello World!"),
        new WriteLine("We can do more than a one-liner!")
    }
};

// Resolve a workflow runner to execute the activity.
var workflowRunner = serviceProvider.GetRequiredService<IWorkflowRunner>();

// Execute the activity.
await workflowRunner.RunAsync(activity);
```
这段代码设置了一个服务容器，并将Elsa服务添加到其中。
`serviceProvider`
可用于解析Elsa服务并运行工作流。
{% endstep %}
{% endstepper %}

## ASP.NET Core

{% stepper %}
{% step %}
**创建项目**

使用以下命令创建一个新的空ASP.NET应用程序：
```bash
dotnet new web -n "ElsaWeb"
```
{% endstep %}

{% step %}
**添加包**

进入项目根目录并安装Elsa包：
```bash
cd ElsaWeb
dotnet add package Elsa
dotnet add package Elsa.Http
```
{% endstep %}

{% step %}
**修改 Program.cs**

打开
`Program.cs`
在您的项目中创建并替换以下内容为提供的代码。

**Program.cs**
```csharp
using Elsa.Extensions;
using ElsaWeb.Workflows;

var builder = WebApplication.CreateBuilder(args);

// Add services to the container.
builder.Services.AddControllers();
builder.Services.AddElsa(elsa =>
{
    elsa.AddWorkflow<HttpHelloWorld>();
    elsa.UseHttp(http => http.ConfigureHttpOptions = options =>
    {
        options.BaseUrl = new Uri("https://localhost:5001");
        options.BasePath = "/workflows";
    });
});

var app = builder.Build();

// Configure the HTTP request pipeline.
app.UseHttpsRedirection();
app.UseAuthorization();
app.MapControllers();
app.UseWorkflows();
app.Run();
```
{% endstep %}

{% step %}
**添加 HttpHelloWorld 工作流**

创建一个名为
`Workflows`
并向其中添加一个名为
`HttpHelloWorld.cs`
**工作流/HttpHelloWorld.cs**
```csharp
using Elsa.Http;
using Elsa.Workflows;
using Elsa.Workflows.Activities;

namespace ElsaWeb.Workflows;

public class HttpHelloWorld : WorkflowBase
{
    protected override void Build(IWorkflowBuilder builder)
    {
        var queryStringsVariable = builder.WithVariable<IDictionary<string, object>>();
        var messageVariable = builder.WithVariable<string>();

        builder.Root = new Sequence
        {
            Activities =
            {
                new HttpEndpoint
                {
                    Path = new("/hello-world"),
                    CanStartWorkflow = true,
                    QueryStringData = new(queryStringsVariable)
                },
                new SetVariable
                {
                    Variable = messageVariable,
                    Value = new(context =>
                    {
                        var queryStrings = queryStringsVariable.Get(context)!;
                        var message = queryStrings.TryGetValue("message", out var messageValue) ? messageValue.ToString() : "Hello world of HTTP workflows!";
                        return message;
                    })
                },
                new WriteHttpResponse
                {
                    Content = new(messageVariable)
                }
            }
        };
    }
}
```
{% endstep %}
{% endstepper %}

## 总结 <a href="#summary" id="summary"></a>

本文档介绍了如何使用Elsa工作流配置控制台和ASP.NET Core应用程序。对于控制台应用，我们配置了服务容器，添加了Elsa，并运行了一个“Hello World”工作流。ASP.NET Core应用则将Elsa与HTTP端点集成以处理工作流。请按照代码示例添加包并
`Program.cs`
## 配置说明
更多详细信息请参考源代码链接。

## 源代码

* [控制台应用程序](https://github.com/elsa-workflows/elsa-guides/tree/main/src/installation/elsa-console)
* [ASP.NET Core 应用程序](https://github.com/elsa-workflows/elsa-guides/tree/main/src/installation/elsa-web)

用心翻译，只为分享。您的打赏将使开源文档的维护更具可持续性。
<img src="../.gitbook/assets/skm.jpg" alt="">
