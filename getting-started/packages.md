# 包

Elsa 以一系列 NuGet 包的形式提供。其中一些包是执行工作流所必需的，而其他包则提供了与系统（如服务总线、云服务）的集成以及额外功能（如电子邮件发送）。

## **主包**

开始使用 Elsa 所需的主要包是
`Elsa`
包。这是一个包含以下核心功能包的集成套件：

* Elsa.Api.Common
* Elsa.Mediator
* Elsa.Workflows.Core
* Elsa.Workflows.Management
* Elsa.Workflows.Runtime

要安装核心
`Elsa`
包，使用
`dotnet`
命令行界面（CLI）：
```
dotnet add package Elsa
```
## **包源分发**

Elsa 包根据其稳定性和发布阶段，通过不同的源进行分发：

<table><thead><tr><th width="228">类型</th><th width="100">源</th><th>URL</th></tr></thead><tbody><tr><td>正式版</td><td>NuGet</td><td>https://api.nuget.org/v3/index.json</td></tr><tr><td>候选版</td><td>NuGet</td><td>https://api.nuget.org/v3/index.json</td></tr><tr><td>预览版</td><td>Feedz</td><td>https://f.feedz.io/elsa-workflows/elsa-3/nuget/index.json</td></tr></tbody></table>

### **正式版** <a href="#releases" id="releases"></a>

Elsa 的稳定版本通过 NuGet.org 分发。

### **候选版 (RC)** <a href="#release-candidates-rc" id="release-candidates-rc"></a>

候选版同样可在 NuGet.org 获取。它们提供了即将发布功能的预览，允许用户在最终版本发布前进行测试并提供反馈。虽然候选版通常较为稳定，但在最终发布前仍可能发生变化。

### **预览版** <a href="#previews" id="previews"></a>

预览版代表了 Elsa 的最前沿开发进展。每当代码变更推送到
`v3`
分支。虽然它们提供了最新的功能和修复，但可能会引入破坏性变更。

要访问预览包，请在使用 dotnet CLI 时包含源 URL，或将其添加到您的
`NuGet.config`
您好！请问有什么我可以帮助您的吗？
```xml
<?xml version="1.0" encoding="utf-8"?>
<configuration>
  <packageSources>
    <clear />
    <add key="NuGet official package source" value="https://api.nuget.org/v3/index.json" />
    <add key="Elsa 3 preview" value="https://f.feedz.io/elsa-workflows/elsa-3/nuget/index.json" />
  </packageSources>
</configuration>
```
{% hint style="warning" %}
**预览版包**

请确保在 NuGet 资源管理器中勾选“预览”复选框，以查看预览包。
{% endhint %}

## **版本控制策略** <a href="#versioning-strategy" id="versioning-strategy"></a>

Elsa 采用以下版本控制策略：

* **已发布**的包：主版本号.次版本号.修订号（例如，
`3.0.1`
* **候选发布版（Release Candidate）** 包：主版本号.次版本号.修订号-rcX（例如：
`3.0.2-rc1`
* **预览版** 包：主版本号.次版本号.修订号-preview.X（例如，
`3.0.2-preview.128`
主版本号在无重大变更时保持不变。新增功能会升级次版本号，而问题修复或小幅改进则提升修订号。

用心翻译，只为分享。您的打赏将使开源文档的维护更具可持续性。
<img src="../.gitbook/assets/skm.jpg" alt="">
