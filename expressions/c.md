---
描述: >-
  在本节中，我们将介绍C#表达式语法中可用的一些内置变量和函数。
---
# C\#

创建工作流时，经常需要编写动态表达式。本文概述了如何启用 C# 表达式以及可使用的对象。

## 安装 C# 功能

C# 表达式功能由以下包提供：
```bash
dotnet package add Elsa.CSharp
```
您可以通过以下方式启用该功能：

{% code title="Program.cs" %}
```csharp
services.AddElsa(elsa =>
{
   elsa.UseCSharp();
});
```
### 配置

该
`UseCSharp`
该扩展提供了一个重载方法，它接受一个委托，允许您进行配置。
`CSharpOptions`
这些选项允许您配置可供 C# 表达式使用的程序集和命名空间，并提供注册额外可重用全局方法的方式。

例如：

{% code title="Program.cs" %}
```csharp
services.AddElsa(elsa =>
{
   elsa.UseCSharp(options =>
   {
      // Make available additional assemblies.
      options.Assemblies.Add(GetType().Assembly);
      
      // Make available additional assemblies.
      options.Namespaces.Add(typeof(MyEntity).Namespace!);
   
      // Register a global method called 'Greet'.
      options.AppendScript("string Greet(string name) => $\"Hello {name}!\";");
   });
});
```
{% endcode %}

{% hint style="info" %}
Elsa 使用 [Roslyn](https://github.com/dotnet/roslyn) 来实现 C# 表达式求值器。

开箱即用，以下命名空间可用：

* System
* System.Collections.Generic
* System.Linq
* System.Text.Json
* System.Text.Json.Serialization
* System.Text.Nodes
{% endhint %}

## 全局对象

以下成员作为全局对象对所有 C# 表达式可用：

* [WorkflowInstanceId](c.md#workflowinstanceid)
* [CorrelationId](c.md#correlationid)
* [Variable](c.md#variable)
* [Output](c.md#output)
* [Input](c.md#input)

### WorkflowInstanceId

类型：字符串。

该
`WorkflowInstanceId`
该属性返回当前执行工作流实例的ID。

使用示例：
```csharp
return WorkflowInstanceId;
```
### CorrelationId（关联标识符）

类型：字符串。

CorrelationId 属性用于获取或设置当前正在执行的工作流程的关联标识符。

使用示例：
```csharp
CorrelationId = Guid.New().ToString();
```
### 变量对象

变量对象提供以下与访问工作流变量相关的方法和属性：
```csharp
/// <summary>
/// Gets the value of the workflow variable as specified by name.
/// </summary>
T? Get<T>(string name);

/// <summary>
/// Gets the value of the workflow variable as specified by name.
/// </summary>
object? Get(string name);

/// <summary>
/// Sets the value of the workflow variable as specified by name.
/// </summary>
void Set(string name, object? value);
```
此外，
`Variable`
该对象提供对所有工作流程变量的强类型访问。例如，如果工作流程定义了一个名为
`OrderId`
类型为
`Guid`
以下属性将在该对象上可用：
`Variable`
对象：
```csharp
Guid OrderId { get; set; }
```
### 输出
`Output`
该对象提供以下与访问活动输出相关的方法和属性：
```csharp
/// <summary>
/// Gets the value of the specified output from the specified activity.
/// </summary>
/// <param name="activityIdOrName">The ID or name of the activity that produced the output.</param>
/// <param name="outputName">The name of the output.</param>
/// <returns>The value of the output.</returns>
object? From(string activityIdOrName, string? outputName = null);

/// <summary>
/// Gets the value of the specified output from the specified activity.
/// </summary>
/// <param name="activityIdOrName">The ID or name of the activity that produced the output.</param>
/// <param name="outputName">The name of the output.</param>
/// <returns>The value of the output.</returns>
T? From<T>(string activityIdOrName, string? outputName = null);

/// <summary>
/// Gets the result of the last activity that executed.
/// </summary>
object? LastResult { get; }
```
### 输入
`Input`
该对象提供以下与访问工作流输入相关的方法：
```csharp
/// <summary>
/// Gets the value of the specified input.
/// </summary>
object? Get(string name);

/// <summary>
/// Gets the value of the specified input.
/// </summary>
T? Get<T>(string name);
```
此外，
`Input`
`inputs` 对象提供对工作流定义的所有输入进行强类型访问的功能。例如，若您的工作流定义了一个名为
`OrderNumber`
类型为
`string`
以下属性将在该对象上可用：
`Input`
对象：
```csharp
string Ordernumber { get; }
```
## 添加程序集与命名空间

您可以通过在应用程序启动代码中配置 C# 表达式功能，为 C# 表达式提供额外的程序集和命名空间。例如：

用心翻译，只为分享。您的打赏将使开源文档的维护更具可持续性。
<img src="../.gitbook/assets/skm.jpg" alt="">
