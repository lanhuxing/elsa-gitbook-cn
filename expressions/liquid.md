# Liquid

在使用 Elsa 时，您经常需要编写动态表达式。本页提供了一个词汇表，列出了您可以使用的各种过滤器和标签，这些内容是对 [Liquid 官方文档](https://shopify.github.io/liquid/)中标准集合的补充。

{% hint style="info" %}
Elsa 使用 [Fluid 库](https://github.com/sebastienros/fluid) 来实现 Liquid 功能。您可以在该库中找到更多标签和过滤器，以及有关自定义标签和过滤器的详细信息。
{% endhint %}

## 安装 Liquid 功能

Liquid 表达式功能由以下包提供：
```bash
dotnet package add Elsa.Liquid
```
您可以通过以下方式启用该功能：

{% code title="Program.cs" %}
```csharp
services.AddElsa(elsa =>
{
   elsa.UseLiquid();
});
```
### 配置

该
`UseLiquid`
扩展提供了一个接受委托的重载，允许您配置
`LiquidFeature`
它本身公开了一个用于配置的委托
`FluidOptions`
{% code title="Program.cs" %}
```csharp
services.AddElsa(elsa =>
{
   elsa.UseLiquid(liquid =>
   {
      liquid.FluidOptionstions += options =>
      {
         options.Encoder = HtmlEncoder.Default;
      }
   });
});
```
{% endcode %}

## 过滤器、标签与对象

Liquid表达式可使用以下过滤器、标签和对象：

* [过滤器](liquid.md#filters)
  * [json](liquid.md#json)
  * [base64](liquid.md#base64)
* [对象](liquid.md#objects)
  * [变量](liquid.md#variables)
  * [输入](liquid.md#input)
  * [工作流实例ID](liquid.md#workflowinstanceid)
  * [工作流定义ID](liquid.md#workflowdefinitionid)
  * [工作流定义版本ID](liquid.md#workflowdefinitionversionid)
  * [工作流定义版本](liquid.md#workflowdefinitionversion)
  * [关联ID](liquid.md#correlationid)

更多过滤器、标签和变量请参阅[Liquid官方文档](https://shopify.github.io/liquid/)。

### 过滤器

#### json
`json`
过滤器将输入值序列化为JSON字符串。示例：
```liquid
{{ some_value | json }}
```
#### base64

base64 过滤器可将输入值转换为 base64 字符串。示例：
```liquid
{{ some_value | base64 }}
```
### 对象

#### 变量

在
`Variables`
该对象提供了对工作流变量的访问权限。例如，若您的工作流中有一个名为 OrderId 的变量，您可以通过以下 Liquid 表达式获取该工作流变量：
```liquid
{{ Variables.OrderId }}
```
#### 输入
`Input`
对象提供对工作流输入的访问。示例：
```liquid
{{ Input.OrderNumber }}
```
#### 工作流实例ID

该
`WorkflowInstanceId`
该对象提供对当前执行工作流实例ID的访问权限。示例：
```
{{ WorkflowInstanceId }}
```
#### WorkflowDefinitionId（工作流定义ID）

该
`WorkflowDefinitionId`
该对象提供对当前执行工作流的工作流定义ID的访问权限。示例：
```
{{ WorkflowDefinitionId }}
```
#### WorkflowDefinitionVersionId

该
`WorkflowDefinitionVersionId`
该对象提供对当前执行工作流的工作流定义版本ID的访问权限。示例：
```
{{ WorkflowDefinitionVersionId }}
```
#### 工作流定义版本

该
`WorkflowDefinitionVersion`
该对象提供了对当前执行工作流的工作流定义版本的访问权限。示例：
```
{{ WorkflowDefinitionVersion }}
```
#### 关联ID (CorrelationId)

该
`CorrelationId`
该对象提供对当前执行工作流的相关ID的访问权限。示例：
```liquid
{{ CorrelationId }}
```


用心翻译，只为分享。您的打赏将使开源文档的维护更具可持续性。
<img src="../.gitbook/assets/skm.jpg" alt="">
