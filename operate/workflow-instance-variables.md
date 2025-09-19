---
description: >-
  本主题涵盖可用于列出和管理工作流实例变量的各种服务及API端点。
---
# 工作流实例变量

操作工作流实例变量对于修正工作流或变量值中的缺陷至关重要。这项功能能够在不重启流程的情况下快速修复问题，最大限度地减少停机时间，确保业务连续运行。它使系统能够针对意外变化进行动态调整，从而提升系统鲁棒性和运行效率。

## 编程访问方式﻿ <a href="#programmatic-access" id="programmatic-access"></a>

### 查看变量列表﻿ <a href="#list-variables" id="list-variables"></a>

您可以通过
`IWorkflowInstanceVariableManager`
用于检索工作流实例所有变量的服务。以下示例展示了如何读取变量：
```csharp
var workflowInstanceId = "some-workflow-instance-id";
var variables = await _workflowInstanceVariableManager.GetVariablesAsync(workflowInstanceId,
cancellationToken);

// Print each variable.
foreach (var variable in variables)
{
    Console.WriteLine($"Id: {variable.Id}, Name: {variable.Name}, Value: {variable.Value}");
}
```
{% hint style="info" %}
该
`GetVariablesAsync`
该方法用于检索与指定工作流实例关联的所有变量。请确保
`workflowInstanceId`
提示信息表明该请求有效且工作流实例存在。

每个获取的变量都由唯一ID、名称和值表示。

### 更新变量 <a href="#update-variables" id="update-variables"></a>

您还可以使用
`IWorkflowInstanceVariableManager`
服务用于更新工作流实例的一个或多个变量。以下是执行更新的示例：
```csharp
var variablesToUpdate = [
{
    new VariableUpdateValue("some-variable-id", "Some variable value"),
    new VariableUpdateValue("another-variable-id", 42)
}];

// Update the variables. This returns a complete list of variables, including both unchanged and changed variables.
var variables = await _workflowInstanceVariableManager.SetVariablesAsync(workflowInstanceId, variablesToUpdate, cancellationToken);

// Print each variable.
foreach (var variable in variables)
{
    Console.WriteLine($"Id: {variable.Id}, Name: {variable.Name}, Value: {variable.Value}");
}
```
{% hint style="info" %}
该
`SetVariablesAsync`
该方法用于替换指定变量的值。更新请求中未包含的变量将保持其原始值。请确保提供的变量ID准确无误，以避免意外更新。

{% hint %}  
更新工作流实例中的变量对于根据执行过程中变化的数据输入或条件动态调整工作流行为特别有用。  
{% endhint %}

## API访问﻿ <a href="#api-access" id="api-access"></a>

### 列表查询﻿ <a href="#api-list-variables" id="api-list-variables"></a>

工作流实例API还提供了用于获取指定工作流实例所有变量列表的端点。您可以通过
`GET`
请求以下端点：
```bash
curl --location
'https://localhost:5001/elsa/api/workflow-instances/{your-workflow-instance-id}/variables' \
--header 'Authorization: ApiKey {your-api-key}'
```
API 返回一个包含与工作流实例相关联变量的 JSON 对象。以下是示例响应：
```json
{
    "items": [
        {
            "id": "ff1c0b14864811ea",
            "name": "Message",
            "value": "Hello, World!"
        },
        {
            "id": "ea1bbdf90ea22ca7",
            "name": "Sender",
            "value": "Elsa"
        }
    ],
    "count": 2
}
```
响应中的每一项都包含变量的唯一
`id`
你好！请问有什么可以帮您？
`name`

`value`
，允许您检查工作流实例变量的当前状态。

### 更新变量 <a href="#api-update-variables" id="api-update-variables"></a>

要通过API更新工作流实例中的一个或多个变量，请发送一个
`POST`
请求以下端点：
```bash
curl --location
'https://localhost:5001/elsa/api/workflow-instances/{your-workflow-instance-id}/variables' \
--header 'Content-Type: application/json' \
--header 'Authorization: ApiKey {your-api-key}' \
--data '{
"variables": [
    {
        "id": "ff1c0b14864811ea",
        "value": "Hello, Elsa!"
    },
    {
        "id": "ea1bbdf90ea22ca7",
        "value": "World"
    }
]
}'
```
请求负载指定了
`id`
每个变量需要更新的内容，以及新的
`value`
确保变量ID与工作流实例中的变量ID一致，以防止意外的数据不匹配。

用心翻译，只为分享。您的打赏将使开源文档的维护更具可持续性。
<img src="../.gitbook/assets/skm.jpg" alt="">
