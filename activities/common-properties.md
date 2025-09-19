---
描述: >-
  所有活动都具有一些共同属性，因此我们在此统一介绍，避免在每个活动的介绍中重复说明。
---
# 通用属性

### 名称 <a href="#name" id="name"></a>

为活动命名后，您可以通过表达式在其他活动中引用其输出属性。此时需确保活动名称符合 JavaScript 标识符规范，即不能包含空格、点号、连字符等特殊字符。详见 [JavaScript 表达式](https://v2.elsaworkflows.io/docs/activities/expressions/expressions-javascript.md#activity-output-elsa-20) 与 [Liquid 表达式](https://v2.elsaworkflows.io/docs/activities/expressions/expressions-liquid.md#activity-output) 说明。

### 显示名称 <a href="#display-name" id="display-name"></a>

设置显示名称后，设计器将使用该名称呈现活动。自定义显示名称有助于明确特定活动的用途。

例如，若工作流中包含多个**写入行**活动，当某个活动用于向标准输出写入状态信息时，可将其显示名称设为**写入当前状态**。

### 描述 <a href="#description" id="description"></a>

与[显示名称](https://v2.elsaworkflows.io/docs/activities/common-properties#display-name)类似，通过**描述**属性可自定义说明文本，该内容将显示在设计器活动主体的描述区域，能进一步提升活动功能的可理解性。

多数活动会显示默认描述。当用户自定义描述时，系统将优先显示自定义内容。

### 加载工作流上下文 <a href="#load-workflow-context" id="load-workflow-context"></a>

支持在单个活动层级控制工作流上下文的加载行为。

启用此选项将指示工作流运行器**在执行此活动前**，通过提供程序加载[工作流上下文](https://v2.elsaworkflows.io/docs/activities/concepts/concepts-workflow-context.md)。

此功能适用于需要确保在执行操作前，内存中已载入最新工作流上下文副本的场景。

多数情况下无需启用此选项，因为工作流运行器会在执行前自动加载（已配置的）工作流上下文至内存。

### 保存工作流上下文 <a href="#save-workflow-context" id="save-workflow-context"></a>

支持在单个活动层级控制工作流上下文的保存行为。

启用此选项将指示工作流运行器**在此活动执行完成后**，通过提供程序将[工作流上下文](https://v2.elsaworkflows.io/docs/activities/concepts/concepts-workflow-context.md)保存至存储系统。

此功能适用于需要确保在执行后续活动前，对工作流上下文的所有更改都已持久化存储的场景。

多数情况下无需启用此选项，因为工作流运行器会在执行后自动将（已配置的）工作流上下文保存至存储系统。

### 保存工作流实例 <a href="#save-workflow-instance" id="save-workflow-instance"></a>

支持在单个活动层级控制是否将工作流实例持久化存储。

该功能适用于以下场景：当工作流配置为每次[执行脉冲](https://v2.elsaworkflows.io/docs/activities/concepts/concepts-workflows.md#burst-of-execution)后保存实例时，可通过此属性确保关键活动执行完成后立即持久化工作流。

### 存储 <a href="#storage" id="storage"></a>

许多活动在**存储**类别下包含附加属性。这些属性直接与活动的**输入**和**输出**属性关联，用于控制**这些属性值的持久化存储位置**。

默认情况下，所有活动属性值均持久化存储在工作流实例内部。

但在某些场景下可能需要调整此行为。例如，当配置**发送HTTP请求**活动下载文件时，其输出属性...（内容截断）
`OutputContent`
属性。默认情况下，文件会以 base64 字符串值的形式内联存储在工作流实例中，这意味着每次将工作流实例加载到内存时，整个文件也会被一同加载。

更优的配置方案是根据工作流后续是否需要访问该文件，将存储提供程序更改为**瞬时存储（Transient）**或**Blob 存储（Blob Storage）**。

例如，若需要立即（在当前执行周期内）将下载的文件作为电子邮件附件发送，采用**瞬时存储**可能更为合适。而若后续仍需访问该文件，则**Blob 存储**提供程序可能更适用。

在大多数场景中，您无需为特定活动的属性配置存储提供程序，但如有需要也可以进行自定义配置。

用心翻译，只为分享。您的打赏将使开源文档的维护更具可持续性。
<img src="../.gitbook/assets/skm.jpg" alt="">
