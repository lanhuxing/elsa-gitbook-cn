# 从 JSON 加载工作流

从 JSON 加载工作流是将工作流存储于数据库或文件系统的理想方式。本指南将展示如何从 JSON 文件加载工作流。

## 控制台应用程序 <a href="#console-application" id="console-application"></a>

从 JSON 文件加载工作流最直接的方式是：先加载 JSON 文件内容，反序列化后执行生成的工作流实例。

{% stepper %}
{% step %}
#### 创建控制台项目
```bash
dotnet new console -n "ElsaConsole" -f net8.0
cd ElsaConsole
dotnet add package Elsa
dotnet add package Elsa.Testing.Shared.Integration
```
{% endstep %}

{% step %}
#### 更新 Program.cs 文件

以下是一个完整的 Program.cs 文件示例，展示了如何从 JSON 文件加载工作流并执行：

{% code title="Program.cs" %}
```csharp
using Elsa.Extensions;
using Elsa.Testing.Shared;
using Elsa.Workflows.Contracts;
using Elsa.Workflows.Management.Mappers;
using Elsa.Workflows.Management.Models;
using Microsoft.Extensions.DependencyInjection;

// Setup service container.
var services = new ServiceCollection();

// Add Elsa services.
services.AddElsa();

// Build service container.
var serviceProvider = services.BuildServiceProvider();

// Populate registries. This is only necessary for applications  that are not using hosted services.
await serviceProvider.PopulateRegistriesAsync();

// Import a workflow from a JSON file.
var workflowJson = await File.ReadAllTextAsync("HelloWorld.json");

// Get a serializer to deserialize the workflow.
var serializer = serviceProvider.GetRequiredService<IActivitySerializer>();

// Deserialize the workflow model.
var workflowDefinitionModel = serializer.Deserialize<WorkflowDefinitionModel>(workflowJson);

// Map the model to a Workflow object.
var workflowDefinitionMapper = serviceProvider.GetRequiredService<WorkflowDefinitionMapper>();
var workflow = workflowDefinitionMapper.Map(workflowDefinitionModel);

// Get a workflow runner to run the workflow.
var workflowRunner = serviceProvider.GetRequiredService<IWorkflowRunner>();

// Run the workflow.
await workflowRunner.RunAsync(workflow);
```
{% endcode %}
{% endstep %}

{% step %}
#### 创建Workflow JSON文件

在项目根目录下新建名为HelloWorld.json的文件，并确保其配置为复制到输出目录。

{% code title="HelloWorld.json" %}
```json
{
  "id": "HelloWorld-v1",
  "definitionId": "HelloWorld",
  "name": "Hello World",
  "isLatest": true,
  "isPublished": true,
  "root": {
    "id": "Flowchart1",
    "type": "Elsa.Flowchart",
    "activities": [
      {
        "id": "WriteLine1",
        "type": "Elsa.WriteLine",
        "text": {
          "typeName": "String",
          "expression": {
            "type": "Literal",
            "value": "Hello World!"
          }
        }
      }
    ]
  }
}
```
{% endcode %}
{% endstep %}

{% step %}
#### 运行程序

运行程序：
```bash
dotnet run
```
控制台应输出以下内容：
```
Hello World!
```
## Elsa 服务器

当您托管 [Elsa 服务器](../application-types/elsa-server.md) 时，从 JSON 文件提供工作流变得更加简单。

您只需创建一个名为 _Workflows_ 的文件夹，并向其中添加任意数量的工作流 JSON 文件即可。

让我们来尝试一下：

{% stepper %}
{% step %}
#### 设置 Elsa 服务器

设置一个 [Elsa 服务器](../application-types/elsa-server.md) 项目。
{% endstep %}

{% step %}
#### 创建工作流文件夹

创建一个名为 _Workflows_ 的新文件夹。
{% endstep %}

{% step %}
#### 创建工作流 JSON 文件

在项目根目录下创建一个名为 _HelloWorld.json_ 的新文件，并确保其配置为复制到输出目录。

{% code title="HelloWorld.json" %}
```json
{
  "id": "HelloWorld-v1",
  "definitionId": "HelloWorld",
  "name": "Hello World",
  "isLatest": true,
  "isPublished": true,
  "root": {
    "id": "Flowchart1",
    "type": "Elsa.Flowchart",
    "activities": [
      {
        "id": "WriteLine1",
        "type": "Elsa.WriteLine",
        "text": {
          "typeName": "String",
          "expression": {
            "type": "Literal",
            "value": "Hello World!"
          }
        }
      }
    ]
  }
}
```
{% endcode %}
{% endstep %}

{% step %}
#### 运行程序

运行程序：
```bash
dotnet run --urls "https://localhost:5001"
```
{% endstep %}

{% step %}
#### 运行工作流

使用以下 curl 命令运行工作流：
```bash
curl --location --request POST 'https://localhost:5001/elsa/api/workflow-definitions/HelloWorld/execute' \
--header 'Authorization: ApiKey {your-api-key}'
```
或者，[启动一个 Elsa Studio 容器](../getting-started/containers/docker.md#elsa-studio)并从那里运行工作流。
{% endstep %}
{% endstepper %}

## 总结 <a href="#summary" id="summary"></a>

在本指南中，我们演示了如何配置 Elsa 服务器以托管来自 JSON 文件的工作流。我们涵盖了加载 JSON 文件、将其反序列化为
`Workflow`
类，以及执行工作流。

用心翻译，只为分享。您的打赏将使开源文档的维护更具可持续性。
<img src="../.gitbook/assets/skm.jpg" alt="">
