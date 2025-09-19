# 使用触发器

另一种运行工作流的方式是通过触发器。

触发器由一个活动表示，该活动向工作流外部的服务提供触发细节，这些服务最终负责触发工作流。

Elsa 内置了多种开箱即用的触发器，例如：

* HTTP 端点：当向工作流服务器发送指定 HTTP 请求时触发工作流。
* 定时器：基于 TimeSpan 表达式按指定间隔触发工作流。
* Cron：基于 CRON 表达式按指定间隔触发工作流。
* 事件：当工作流服务器接收到指定事件时触发。

我们将以 HTTP 端点触发器为例进行说明。

## 使用代码

以下代码示例展示了一个使用 HTTP 端点作为触发器的简单工作流。

{% code title="HelloWorldHttpWorkflow.cs" %}
```csharp
using System.Net;
using Elsa.Http;
using Elsa.Workflows;
using Elsa.Workflows.Activities;

namespace Elsa.Samples.AspNet.HelloWorld;

public class HelloWorldHttpWorkflow : WorkflowBase
{
    protected override void Build(IWorkflowBuilder builder)
    {
        builder.Root = new Sequence
        {
            Activities =
            {
                new HttpEndpoint
                {
                    Path = new("/hello-world"),
                    SupportedMethods = new([HttpMethods.Get]),
                    CanStartWorkflow = true
                },
                new WriteHttpResponse
                {
                    StatusCode = new(HttpStatusCode.OK),
                    Content = new("Hello world!")
                }
            }
        };
    }
}
```
{% endcode %}

## 使用 Elsa Studio

按照本指南逐步学习如何使用 HTTP 端点触发器创建一个简单的 HTTP 工作流。

{% embed url="https://dubble.so/guides/http-trigger-zuc6xtxdvoo49omo5oly" %}

用心翻译，只为分享。您的打赏将使开源文档的维护更具可持续性。
<img src="../../.gitbook/assets/skm.jpg" alt="">
