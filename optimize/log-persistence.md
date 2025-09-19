# 日志持久化

每当活动执行时，系统会生成一个**活动执行记录**，该记录同时存储活动的输入和输出数据。

但这可能导致数据库快速增长，并可能无意中存储本不应属于工作流持久化数据的敏感信息。为解决这些问题，日志持久化功能提供了对活动执行记录中应保留哪些输入和输出数据的精细化控制。

在下图中，选定的活动执行记录同时存储了输入（"State"）和输出（"Output"）。例如，
`ParsedContent`
该字段包含发布到HTTP端点活动的JSON有效载荷。

<div data-full-width="false"><figure><img src="../.gitbook/assets/activity-input-output-with-state.png" alt=""><figcaption></figcaption></figure></div>

通常，此类输入会绑定到具有独立存储机制的工作流变量。为减小数据库体积并避免冗余存储，将此类字段从活动执行记录中排除可能更为有利。

<figure><img src="../.gitbook/assets/activity-input-output-without-state.png" alt=""><figcaption></figcaption></figure>

接下来我们将探讨如何控制活动执行记录中需持久化存储及需排除的字段。

## 日志持久化范围﻿ <a href="#log-persistence-scope" id="log-persistence-scope"></a>

日志持久化可在不同范围进行配置，实现精细化控制：

* 应用程序全局范围
* 工作流全局范围
* 活动全局范围
* 按输入/输出单独配置

针对每个范围，您可以指定
`LogPersistenceMode`
值，可设置为以下选项之一：

* **包含（Include）**：活动的输入和输出将包含在执行记录中。
* **排除（Exclude）**：活动的输入和输出将**不会**包含在执行记录中。
* **继承（Inherit）**：系统将遵从父级作用域的决定来包含或排除输入和输出。

接下来我们解析每个作用域的具体运作机制。

### 应用全局设置﻿ <a href="#application-wide" id="application-wide"></a>

若需全局控制是否持久化活动输入输出，请在您的
`Program.cs`
文件：
```csharp
services.AddElsa(elsa =>
{
    elsa.UseManagement(management =>
    {
        management.SetDefaultLogPersistenceMode(LogPersistenceMode.Exclude);
    });
});
```
在此配置下，默认情况下所有工作流和活动的执行记录都不会包含活动输入或输出内容。

### 工作流级别设置 <a href="#workflow-wide" id="workflow-wide"></a>

您可以通过工作流定义中的**日志持久化模式**设置，基于每个工作流覆盖全局日志持久化配置：

<figure><img src="../.gitbook/assets/workflow-definition-log-persistence-mode-property.png" alt=""><figcaption></figcaption></figure>

* **继承**：遵循应用程序全局设置
* **包含**：默认持久化此工作流所有活动的输入与输出
* **排除**：默认不持久化此工作流任何活动的输入与输出

### 活动级别设置 <a href="#activity-wide" id="activity-wide"></a>

如需更精细的控制，可通过**持久化**选项卡基于每个活动覆盖工作流级别的设置：

<figure><img src="../.gitbook/assets/activity-log-persistence-mode-property.png" alt=""><figcaption></figcaption></figure>

* **继承**：遵循工作流级别设置
* **包含**：持久化此活动的所有输入与输出
* **排除**：不持久化此活动的任何输入与输出

### 按输入/输出项设置 <a href="#per-input-output" id="per-input-output"></a>

最后，您可以在单个输入或输出项级别覆盖活动级别的设置。通过同一持久化选项卡，您可以选择性包含或排除特定属性（例如
`ParsedPayload`
:

<figure><img src="../.gitbook/assets/input-output-log-persistence-mode-property.png" alt=""><figcaption></figcaption></figure>

* **继承 (Inherit)**：输入/输出继承活动级别的全局设置
* **包含 (Include)**：特定输入/输出将被包含在执行记录中
* **排除 (Exclude)**：特定输入/输出不会包含在执行记录中

## 功能总结 <a href="#conclusion" id="conclusion"></a>

日志持久化功能可有效管理活动输入与输出的存储策略。您可以为整个应用程序、完整工作流、特定活动或单个输入/输出字段设置日志选项。通过这种精细化控制，既能保留关键数据，又能节省存储空间并保护敏感信息，从而提升应用程序的运行效率与安全性。

用心翻译，只为分享。您的打赏将使开源文档的维护更具可持续性。
<img src="../.gitbook/assets/skm.jpg" alt="">
