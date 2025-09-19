---
description: >-
  本节将介绍 JavaScript 表达式语法中可用的一些内置变量和函数。
---
# JavaScript

在创建工作流时，您经常需要编写动态表达式。本文概述了如何启用 JavaScript 表达式，以及您可以使用的函数和对象。

## 安装 JavaScript 功能

JavaScript 表达式功能由以下包提供：
```bash
dotnet package add Elsa.JavaScript
```
您可以通过以下方式启用该功能：

{% code title="Program.cs" %}
```csharp
services.AddElsa(elsa =>
{
   elsa.UseJavaScript();
});
```
### 配置

该
`UseJavaScript`
该扩展提供了一个重载方法，它接受一个委托，允许您进行配置。
`JintOptions`
这些选项允许您配置底层的 [Jint](https://github.com/sebastienros/jint) 引擎。

例如：

{% code title="Program.cs" %}
```csharp
services.AddElsa(elsa =>
{
   elsa.UseJavaScript(options =>
   {
      options.AllowClrAccess = true;
      options.RegisterType<Order>();
      options.ConfigureEngine(engine =>
      {
         engine.Execute("function greet(name) { return `Hello ${name}!`; }");
         engine.SetValue("echo", (Func<string, string>)(s => "Echo: " + s));
      });
   });
});
```
{% endcode %}

{% hint style="info" %}
Elsa 使用 [Jint](https://github.com/sebastienros/jint) 来实现 JavaScript 表达式求值器。
{% endhint %}

## 全局对象

以下函数和对象作为全局变量可用于所有 JavaScript 表达式：

* [JSON](javascript.md#json)
* [variables](javascript.md#variables)
* [getWorkflowDefinitionId](javascript.md#getworkflowdefinitionid)
* [getWorkflowDefinitionVersionId](javascript.md#getworkflowdefinitionversionid)
* [getWorkflowDefinitionVersion](javascript.md#getworkflowdefinitionversion)
* [getWorkflowInstanceId](javascript.md#getworkflowinstanceid)
* [setCorrelationId](javascript.md#setcorrelationid)
* [getCorrelationId](javascript.md#getcorrelationid)
* [setVariable](javascript.md#setvariable)
* [getVariable](javascript.md#getvariable)
* [getInput](javascript.md#getinput)
* [getOutputFrom](javascript.md#getoutputfrom)
* [getLastResult](javascript.md#getlastresult)
* [isNullOrWhiteSpace](javascript.md#isnullorwhitespace)
* [isNullOrEmpty](javascript.md#isnullorempty)
* [parseGuid](javascript.md#parseguid)
* [newGuid](javascript.md#newguid)
* [newGuidString](javascript.md#newguidstring)
* [newShortGuid](javascript.md#newshortguid)
* [bytesToString](javascript.md#bytestostring)
* [bytesFromString](javascript.md#bytesfromstring)
* [bytesToBase64](javascript.md#bytestobase64)
* [bytesFromBase64](javascript.md#bytesfrombase64)
* [stringToBase64](javascript.md#stringtobase64)
* [stringFromBase64](javascript.md#stringfrombase64)
* [streamToBytes](javascript.md#streamToBytes)
* [streamToBase64](javascript.md#streamToBase64)
* get{输入名称}
* get{变量名称}
* set{变量名称}

### JSON

该
`JSON`
JSON 类型提供静态方法，用于将 JSON 字符串解析为 JavaScript 对象，以及将 JavaScript 对象序列化为 JSON 字符串。
```javascript
// Serialize the specified value as a JSON string.
JSON.stringify(object value);

// Deserialize the specified JSON string into a JavaScript object.
JSON.parse(string json);
```
### 变量
`variables`
该对象提供对工作流变量的静态访问。例如，若您的工作流中有一个名为 OrderId 的变量，您可以通过以下 JavaScript 表达式来获取和设置该工作流变量：
```javascript
// Set the OrderId workflow variable.
variables.OrderId = newGuid();

// Get the OrderId workflow variable.
const orderId = variables.OrderId;
```
### getWorkflowDefinitionId

返回当前执行工作流的工作流定义ID。
```javascript
getWorkflowDefinitionId(): string;
```
### getWorkflowDefinitionVersionId

返回当前正在执行的工作流的工作流定义版本ID。
```javascript
getWorkflowDefinitionVersionId(): string;
```
### getWorkflowDefinitionVersion

返回当前正在执行的工作流的工作流定义版本。
```javascript
getWorkflowDefinitionVersion(): number;
```
### getWorkflowInstanceId

返回当前正在执行的工作流实例ID。
```javascript
getWorkflowInstanceId(): string;
```
### setCorrelationId

将当前执行工作流的关联ID设置为指定值。
```javascript
setCorrelationId(value: string);
```
### getCorrelationId

获取当前执行工作流程的关联ID。
```javascript
getCorrelationId(): string?;
```
### setVariable

将指定名称的工作流变量设置为指定值。
```javascript
setVariable(name: string, value: any);
```
### getVariable

根据名称获取指定工作流变量的值。
```javascript
getVariable(name: string): any;
```
### getInput

通过名称获取指定的工作流输入。
```javascript
getInput(name: string): any;
```
### getOutputFrom

根据指定活动的名称获取该活动中按名称指定的输出内容。
```javascript
getOutputFrom(activityIdOrName: string, outputName?: string): any;
```
### getLastResult

获取最后执行的活动输出。
```javascript
getLastResult(): any;
```
### isNullOrWhiteSpace

返回
`true`
如果指定的字符串为空、空字符串或仅由空白字符组成，
`false`
否则。
```javascript
isNullOrWhiteSpace(string? value): boolean;
```
### isNullOrEmpty

返回
`true`
如果指定的字符串为空或为null，
`false`
否则。
```javascript
isNullOrEmpty(string? value): boolean;
```
### parseGuid

将指定字符串解析为
`Guid`
您好！请问有什么可以帮您的吗？
```javascript
parseGuid(string value): Guid;
```
### newGuid

创建一个新的全局唯一标识符（GUID）。
`Guid`
您好！请问有什么可以帮您的吗？
```javascript
newGuid(): Guid;
```
### newGuidString

创建一个新的
`Guid`
作为一名
`string`
表示法。
```javascript
newGuidString(): string;
```
### newShortGuid

创建一个新的短GUID作为
`string`
表示法。
```javascript
newShortGuid(): string;
```
### bytesToString

将字节数组转换为字符串。
```javascript
bytesToString(buffer: byte[]): string;
```
### bytesFromString

将字符串转换为字节数组。
```javascript
bytesFromString(value: string): byte[];
```
### bytesToBase64

将字节数组转换为 base64 字符串。
```javascript
bytesToBase64(buffer: byte[]): string;
```
### bytesFromBase64

将 base64 字符串转换为字节数组。
```javascript
bytesFromBase64(base64: string): byte[];
```
### stringToBase64

将字符串转换为 base64 字符串。
```javascript
stringToBase64(value: string): string;
```
### stringFromBase64

将 base64 字符串转换为字符串。
```javascript
stringFromBase64(base64: string): string;
```
### streamToBytes

将流字符串转换为字节数组。
```javascript
streamToBytes(value: Stream): byte[];
```
### streamToBase64

将流转换为 base64 字符串。
```javascript
streamToBase64(value: Stream): string;
```


用心翻译，只为分享。您的打赏将使开源文档的维护更具可持续性。
<img src="../.gitbook/assets/skm.jpg" alt="">
