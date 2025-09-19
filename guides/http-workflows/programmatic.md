# 编程方式实现

## 开始前的准备﻿ <a href="#before-you-start" id="before-you-start"></a>

本指南需要您准备好以下内容：

* 一个 [Elsa Server](https://elsa-workflows.github.io/elsa-documentation/elsa-server.html?section=Programmatic) 项目

准备就绪后，请返回此处继续阅读。

## 工作流概述﻿ <a href="#workflow-overview" id="workflow-overview"></a>

我们将定义一个名为
`GetUser`
该工作流旨在处理入站HTTP请求，通过从后端API获取指定用户ID对应的用户信息，并以JSON格式将数据写回客户端。

我们将使用[reqres.in](https://reqres.in/)作为后端API，该服务通过真实HTTP响应返回模拟数据。

工作流将解析入站HTTP请求，从路由参数中提取目标用户ID，并使用该值向reqres发起API调用。

以下是一个可立即在浏览器中尝试的HTTP请求示例：[https://reqres.in/api/users/2](https://reqres.in/api/users/2)

响应内容应类似于：
```json
{
    "data": {
        "id": 2,
        "email": "janet.weaver@reqres.in",
        "first_name": "Janet",
        "last_name": "Weaver",
        "avatar": "https://reqres.in/img/faces/2-image.jpg"
    },
    "support": {
        "url": "https://reqres.in/#support-heading",
        "text": "To keep ReqRes free, contributions towards server costs are appreciated!"
    }
}
```
我们的工作流本质上将作为一个代理，位于 reqres API 前端，并返回部分响应数据。

## 创建 C# 工作流﻿ <a href="#create-workflow-using-csharp" id="create-workflow-using-csharp"></a>

请按照以下步骤通过代码创建该工作流。

{% stepper %}
{% step %}
创建 Workflow

创建 GetUser.cs 文件并添加以下代码：

{% code title="GetUser.cs" %}
```csharp
using System.Dynamic;
using System.Net;
using Elsa.Http;
using Elsa.Http.Models;
using Elsa.Workflows;
using Elsa.Workflows.Activities;
using Elsa.Workflows.Contracts;

namespace WorkflowApp.Web.Workflows;

public class GetUser : WorkflowBase
{
    protected override void Build(IWorkflowBuilder builder)
    {
        var routeDataVariable = builder.WithVariable<IDictionary<string, object>>();
        var userIdVariable = builder.WithVariable<string>();
        var userVariable = builder.WithVariable<ExpandoObject>();

        builder.Root = new Sequence
        {
            Activities =
            {
                new HttpEndpoint
                {
                    Path = new("users/{userid}"),
                    SupportedMethods = new(new[] { HttpMethods.Get }),
                    CanStartWorkflow = true,
                    RouteData = new(routeDataVariable)
                },
                new SetVariable
                {
                    Variable = userIdVariable,
                    Value = new(context =>
                    {
                        var routeData = routeDataVariable.Get(context)!;
                        var userId = routeData["userid"].ToString();
                        return userId;
                    })
                },
                new SendHttpRequest
                {
                    Url = new(context =>
                    {
                        var userId = userIdVariable.Get(context);
                        return new Uri($"https://reqres.in/api/users/{userId}");
                    }),
                    Method = new(HttpMethods.Get),
                    ParsedContent = new(userVariable),
                    ExpectedStatusCodes =
                    {
                        new HttpStatusCodeCase
                        {
                            StatusCode = StatusCodes.Status200OK,
                            Activity = new WriteHttpResponse
                            {
                                Content = new(context =>
                                {
                                    var user = (dynamic)userVariable.Get(context)!;
                                    return user.data;
                                }),
                                StatusCode = new(HttpStatusCode.OK)
                            }
                        },
                        new HttpStatusCodeCase
                        {
                            StatusCode = StatusCodes.Status404NotFound,
                            Activity = new WriteHttpResponse
                            {
                                Content = new("User not found"),
                                StatusCode = new(HttpStatusCode.NotFound)
                            }
                        }
                    }
                }
            }
        };
    }
}
```
{% endcode %}
{% endstep %}
{% endstepper %}

让我们逐节解析这个工作流。

### 工作流变量﻿ <a href="#workflow-variables" id="workflow-variables"></a>
```csharp
var routeDataVariable = builder.WithVariable<IDictionary<string, object>>();
var userIdVariable = builder.WithVariable<string>();
var userVariable = builder.WithVariable<ExpandoObject>();
```
在此，我们定义了3个工作流变量。
`routeDataVariable`
变量用于捕获从HTTP端点活动输出的路由数据。该变量是一个字典类型。
`userIdVariable`
变量用于存储我们从...获取的用户ID值。
`routeDataVariable`
字典。
`userVariable`
该变量用于捕获从reqres API调用解析后的响应。由于reqres返回JSON格式内容，且捕获变量的类型为
`ExpandoObject`
您好，请问有什么可以帮您？
`SendHttpRequest`
该活动将把接收到的JSON响应解析为
`ExpandoObject`
### HttpEndpoint 活动﻿ <a href="#httpendpoint-activity" id="httpendpoint-activity"></a>
```csharp
new HttpEndpoint
{
    Path = new("users/{userid}"),
    SupportedMethods = new(new[] { HttpMethods.Get }),
    CanStartWorkflow = true,
    RouteData = new(routeDataVariable)
},
```
在这里我们看到
`HttpEndpoint`
活动被定义并通过设置为触发器进行配置
`CanStartWorkflow`
至
`true`
我们将其设置为
`Path`
属性以响应
`users/{userid}`
请注意，我们正在使用名为
`userid`
这是我们将用于从入站URL路径中获取所提供用户ID的键。

为了捕获路由数据，我们需将
`routeDataVariable`
变量赋值给
`RouteData`
活动输出。

### SetVariable 活动﻿ <a href="#setvariable-activity" id="setvariable-activity"></a>
```csharp
new SetVariable
{
    Variable = userIdVariable,
    Value = new(context =>
    {
        var routeData = routeDataVariable.Get(context)!;
        var userId = routeData["userid"].ToString();
        return userId;
    })
},
```
在这里我们看到
`SetVariable`
已定义并配置用于设置的活动
`userIdVariable`
将变量添加到键为...的字典条目中
`"userid"`
我们将其设置为
`Variable`
属性以引用
`userIdVariable`
变量及其
`Value`
将属性设置为一个回调函数，该函数从路由数据字典返回接收到的用户ID。

### SendHttpRequest 活动﻿ <a href="#sendhttprequest-activity" id="sendhttprequest-activity"></a>
```csharp
new SendHttpRequest
{
    Url = new(context =>
    {
        var userId = userIdVariable.Get(context);
        return new Uri($"https://reqres.in/api/users/{userId}");
    }),
    Method = new(HttpMethods.Get),
    ParsedContent = new(userVariable),
    ExpectedStatusCodes =
    {
        new HttpStatusCodeCase
        {
            StatusCode = StatusCodes.Status200OK,
            Activity = new WriteHttpResponse
            {
                Content = new(context =>
                {
                    var user = (dynamic)userVariable.Get(context)!;
                    return user.data;
                }),
                StatusCode = new(HttpStatusCode.OK)
            }
        },
        new HttpStatusCodeCase
        {
            StatusCode = StatusCodes.Status404NotFound,
            Activity = new WriteHttpResponse
            {
                Content = new("User not found"),
                StatusCode = new(HttpStatusCode.NotFound)
            }
        }
    }
}
```
The
`SendHttpRequest`
该活动已配置为向reqres API端点发送HTTP请求。

我们设置了其
`Url`
将属性设置为包含接收到的用户ID的URL。

为了捕获响应，我们将其分配给
`ParsedContent`
输出到
`userVariable`
变量。

由于工作流调用者提供的用户ID可能无法对应reqres后端中的用户记录，我们将活动配置为处理两种可能的HTTP状态码：

* 200 OK
* 404 Not Found

针对每种可能的状态码，我们会分配相应的
`WriteHttpResponse`
对于200状态码的情况，WriteHttpResponse活动访问了
`data`
从 reqres 接收到的用户响应对象包含以下字段：

- `id`：整数，用户唯一标识符
- `email`：字符串，用户电子邮箱地址
- `first_name`：字符串，用户名字
- `last_name`：字符串，用户姓氏
- `avatar`：字符串，用户头像图片的URL地址

（根据 reqres.in API 的典型响应结构，实际字段可能因API版本或端点不同而略有差异）
```
new HttpStatusCodeCase
{
    StatusCode = StatusCodes.Status200OK,
    Activity = new WriteHttpResponse
    {
        Content = new(context =>
        {
            var user = (dynamic)userVariable.Get(context)!;
            return user.data;
        }),
        StatusCode = new(HttpStatusCode.OK)
    }
},
```
## 运行工作流 <a href="#run-workflow" id="run-workflow"></a>

由于该工作流使用了
`HttpEndpoint`
该活动会在我们向 /workflows/users/{userId} 路径发送 HTTP 请求时触发。

您可以通过访问 [https://localhost:5001/workflows/users/2](https://localhost:5001/workflows/users/2) 进行测试。

响应内容应类似于：
```json
{
    "id": 2,
    "email": "janet.weaver@reqres.in",
    "first_name": "Janet",
    "last_name": "Weaver",
    "avatar": "https://reqres.in/img/faces/2-image.jpg"
}
```
### 总结 <a href="#summary" id="summary"></a>

在本指南中，我们学习了如何通过代码定义工作流。

我们利用了
`HttpEndpoint`
活动并将其用作启动工作流的触发器。

该工作流能够读取路由参数并将其存储于变量中，随后我们将此变量作为输入参数，向reqres API发送调用请求，从而获取目标用户信息。

我们还探讨了如何处理reqres返回的不同响应状态：200 OK（请求成功）与404 Not Found（未找到资源）。

本指南的源代码可在此处获取：[https://github.com/elsa-workflows/elsa-guides/tree/main/src/guides/http-workflows](https://github.com/elsa-workflows/elsa-guides/tree/main/src/guides/http-workflows)。

用心翻译，只为分享。您的打赏将使开源文档的维护更具可持续性。
<img src="../../.gitbook/assets/skm.jpg" alt="">
