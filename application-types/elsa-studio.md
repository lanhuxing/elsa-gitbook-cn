---
description: >-
  在本主题中，我们将创建一个独立的 ASP.NET Blazor Webassembly 应用程序，并将其转换为连接到 Elsa 服务器的 Elsa Studio。
---
# Elsa Studio

Elsa Studio 是一款基于 Blazor 的应用程序，允许您通过用户界面管理工作流。该应用本质上是一个单页面应用程序（SPA），后端连接至 Elsa Server 作为其服务支撑。

## 安装设置 <a href="#setup" id="setup"></a>

要设置 Elsa Studio，我们将按照以下步骤进行操作：

{% hint style="warning" %}
**弃用警告**
`blazorwasm-empty`
该模板[自 .NET 8.0 起已停用](https://learn.microsoft.com/en-us/dotnet/core/tools/dotnet-new-sdk-templates)。\
若您正在使用 .NET 8.0 或更高版本，可直接使用
`blazorwasm`
而不是
`blazorwasm-empty`
{% hint %}

1.  **创建新的 Blazor WebAssembly 应用**

    在终端中执行以下命令：
```bash
    dotnet new blazorwasm -n "ElsaStudioBlazorWasm"
```
\

2.  **添加 Elsa Studio 包**

    进入项目根目录并集成以下 Elsa Studio 包：
```
    cd ElsaStudioBlazorWasm
    dotnet add package Elsa.Studio
    dotnet add package Elsa.Studio.Core.BlazorWasm
    dotnet add package Elsa.Studio.Login.BlazorWasm
    dotnet add package Elsa.Api.Client
```
3.  **修改 Program.cs**

    打开
`Program.cs`
请创建或打开以下文件，并使用下面提供的代码替换其现有内容：

    **Program.cs**
```csharp
    using Elsa.Studio.Dashboard.Extensions;
    using Elsa.Studio.Shell;
    using Elsa.Studio.Shell.Extensions;
    using Elsa.Studio.Workflows.Extensions;
    using Elsa.Studio.Contracts;
    using Elsa.Studio.Models;
    using Elsa.Studio.Core.BlazorWasm.Extensions;
    using Elsa.Studio.Extensions;
    using Elsa.Studio.Login.BlazorWasm.Extensions;
    using Elsa.Studio.Login.HttpMessageHandlers;
    using Elsa.Studio.Workflows.Designer.Extensions;
    using Microsoft.AspNetCore.Components.Web;
    using Microsoft.AspNetCore.Components.WebAssembly.Hosting;

    // Build the host.
    var builder = WebAssemblyHostBuilder.CreateDefault(args);
    var configuration = builder.Configuration;

    // Register root components.
    builder.RootComponents.Add<App>("#app");
    builder.RootComponents.Add<HeadOutlet>("head::after");
    builder.RootComponents.RegisterCustomElsaStudioElements();

    // Register shell services and modules.
    var backendApiConfig = new BackendApiConfig
    {
        ConfigureBackendOptions = options => builder.Configuration.GetSection("Backend").Bind(options),
        ConfigureHttpClientBuilder = options => options.AuthenticationHandler = typeof(AuthenticatingApiHttpMessageHandler)
    };

    builder.Services.AddCore();
    builder.Services.AddShell();
    builder.Services.AddRemoteBackend(backendApiConfig);
    builder.Services.AddLoginModule();
    builder.Services.UseElsaIdentity();
    builder.Services.AddDashboardModule();
    builder.Services.AddWorkflowsModule();

    // Build the application.
    var app = builder.Build();

    // Run each startup task.
    var startupTaskRunner = app.Services.GetRequiredService<IStartupTaskRunner>();
    await startupTaskRunner.RunStartupTasksAsync();

    // Run the application.
    await app.RunAsync();
```
4.  **移除不必要的文件**

    为保持项目结构简洁，请删除以下目录和文件：

    * wwwroot/css
    * Pages
    * App.razor
    * MainLayout.razor
    * MainLayout.razor.css
    * \_Imports.razor

5.  **生成 appsettings.json**

    在
`wwwroot`
在目录中，创建一个新的
`appsettings.json`
创建文件并填充以下内容：

    wwwroot/appsettings.json
```json
    {
        "Backend": {
            "Url": "https://localhost:5001/elsa/api"
        }
    }
```
6.  **更新 index.html**

    完成设置的最后一步是打开
`index.html`
请创建或打开 `wwwroot/index.html` 文件，并将其内容替换为以下代码：

    **wwwroot/index.html**
```html
    <!DOCTYPE html>
    <html>

    <head>
        <meta charset="utf-8"/>
        <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no"/>
        <title>Elsa Studio</title>
        <base href="/"/>
        <link rel="apple-touch-icon" sizes="180x180" href="_content/Elsa.Studio.Shell/apple-touch-icon.png">
        <link rel="icon" type="image/png" sizes="32x32" href="_content/Elsa.Studio.Shell/favicon-32x32.png">
        <link rel="icon" type="image/png" sizes="16x16" href="_content/Elsa.Studio.Shell/favicon-16x16.png">
        <link rel="manifest" href="_content/Elsa.Studio.Shell/site.webmanifest">
        <link rel="preconnect" href="https://fonts.googleapis.com">
        <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
        <link href="https://fonts.googleapis.com/css?family=Roboto:300,400,500,700&display=swap" rel="stylesheet" />
        <link href="https://fonts.googleapis.com/css2?family=Ubuntu:wght@300;400;500;700&display=swap" rel="stylesheet">
        <link href="https://fonts.googleapis.com/css2?family=Montserrat:wght@400;500;600;700&display=swap" rel="stylesheet">
        <link href="https://fonts.googleapis.com/css2?family=Grandstander:wght@100&display=swap" rel="stylesheet">
        <link href="_content/MudBlazor/MudBlazor.min.css" rel="stylesheet" />
        <link href="_content/CodeBeam.MudBlazor.Extensions/MudExtensions.min.css" rel="stylesheet" />
        <link href="_content/Radzen.Blazor/css/material-base.css" rel="stylesheet" >
        <link href="_content/Elsa.Studio.Shell/css/shell.css" rel="stylesheet">
        <link href="ElsaStudioBlazorWasm.styles.css" rel="stylesheet">
    </head>

    <body>
    <div id="app">
        <div class="loading-splash mud-container mud-container-maxwidth-false">
            <h5 class="mud-typography mud-typography-h5 mud-primary-text my-6">Loading...</h5>
        </div>
    </div>

    <div id="blazor-error-ui">
        An unhandled error has occurred.
        <a href="" class="reload">Reload</a>
        <a class="dismiss">🗙</a>
    </div>
    <script src="_content/BlazorMonaco/jsInterop.js"></script>
    <script src="_content/BlazorMonaco/lib/monaco-editor/min/vs/loader.js"></script>
    <script src="_content/BlazorMonaco/lib/monaco-editor/min/vs/editor/editor.main.js"></script>
    <script src="_content/MudBlazor/MudBlazor.min.js"></script>
    <script src="_content/CodeBeam.MudBlazor.Extensions/MudExtensions.min.js"></script>
    <script src="_content/Radzen.Blazor/Radzen.Blazor.js"></script>
    <script src="_framework/blazor.webassembly.js"></script>
    </body>

    </html>
```
## 启动应用程序 <a href="#run-application" id="run-application"></a>

要查看实际运行效果，请执行以下命令：
```bash
dotnet run --urls https://locahost:6001
```
您的应用现已可通过 [https://localhost:6001](https://localhost:6001/) 访问。

默认登录凭据为：
```
username: admin
password: password
```
## 源代码 <a href="#source-code" id="source-code"></a>

本章节的源代码可在[此处](https://github.com/elsa-workflows/elsa-guides/tree/main/src/installation/elsa-studio/ElsaStudioBlazorWasm)获取

用心翻译，只为分享。您的打赏将使开源文档的维护更具可持续性。
<img src="../.gitbook/assets/skm.jpg" alt="">
