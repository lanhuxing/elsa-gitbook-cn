---
description: >-
  在本主题中，我们将创建一个同时作为 Elsa 服务器和 Elsa Studio 的 ASP.NET Core 应用程序。
---
# Elsa Server + Studio (WASM) 方案

除了将 Elsa Server 和 Elsa Studio 作为独立的 ASP.NET Core 应用程序运行之外，您还可以配置一个同时托管工作流服务器和 UI 界面的 ASP.NET Core 应用程序。虽然 UI 界面仍会像独立部署时一样通过 HTTP 调用后端接口，但区别在于现在它们由同一个应用程序提供服务，因此可以作为一个整体单元进行部署。

对于 Elsa Studio，我们将采用 Blazor WebAssembly 模式来搭建 Blazor 组件，所有静态文件都将通过 ASP.NET Core 宿主应用程序提供。

## 创建解决方案 <a href="#create-solution" id="create-solution"></a>

本章节将指导您搭建包含两个项目的新解决方案：

* 宿主项目 (Host)
* 客户端项目 (Client)

其中宿主项目将同时托管 Elsa Server 和代表 Elsa Studio 的 Blazor WebAssembly 应用程序。

执行以下命令创建包含两个项目的解决方案：
```bash
# Create a new solution
dotnet new sln -n ElsaServerAndStudio

# Create the host project
dotnet new web -n "ElsaServer"

# Add the host project to the solution
dotnet sln add ElsaServer/ElsaServer.csproj

# Create the client project
dotnet new blazorwasm -n "ElsaStudio"

# Add the client project to the solution
dotnet sln add ElsaStudio/ElsaStudio.csproj

# Navigate to the directory where the host project is located
cd ElsaServer

# Add a reference to the client project
dotnet add reference ../ElsaStudio/ElsaStudio.csproj
```
## 设置主机 <a href="#setup-host" id="setup-host"></a>

在本章节中，我们将设置主机，该主机将同时承载 Elsa Server 引擎以及用于向浏览器提供 Elsa Studio 客户端资源的 WebAssembly 文件。

1.  **添加包**

    添加以下包：
```bash
    dotnet add package Elsa
    dotnet add package Elsa.EntityFrameworkCore
    dotnet add package Elsa.EntityFrameworkCore.Sqlite
    dotnet add package Elsa.Http
    dotnet add package Elsa.Identity
    dotnet add package Elsa.Scheduling
    dotnet add package Elsa.Workflows.Api
    dotnet add package Elsa.CSharp
    dotnet add package Elsa.JavaScript
    dotnet add package Elsa.Liquid
    dotnet add package Microsoft.AspNetCore.Components.WebAssembly.Server
```
2.  **更新 Program.cs 文件**

    打开项目中的 _Program.cs_ 文件，将其内容替换为下方提供的代码。这段代码将执行多项操作，包括配置数据库连接、启用用户身份验证以及准备服务器以处理工作流。

    **Program.cs**
```csharp
    using Elsa.EntityFrameworkCore.Extensions;
    using Elsa.EntityFrameworkCore.Modules.Management;
    using Elsa.EntityFrameworkCore.Modules.Runtime;
    using Elsa.Extensions;
    using Microsoft.AspNetCore.Mvc;

    var builder = WebApplication.CreateBuilder(args);
    builder.WebHost.UseStaticWebAssets();

    var services = builder.Services;
    var configuration = builder.Configuration;

    services
        .AddElsa(elsa => elsa
            .UseIdentity(identity =>
            {
                identity.TokenOptions = options => options.SigningKey = "large-signing-key-for-signing-JWT-tokens";
                identity.UseAdminUserProvider();
            })
            .UseDefaultAuthentication()
            .UseWorkflowManagement(management => management.UseEntityFrameworkCore(ef => ef.UseSqlite()))
            .UseWorkflowRuntime(runtime => runtime.UseEntityFrameworkCore(ef => ef.UseSqlite()))
            .UseScheduling()
            .UseJavaScript()
            .UseLiquid()
            .UseCSharp()
            .UseHttp(http => http.ConfigureHttpOptions = options => configuration.GetSection("Http").Bind(options))
            .UseWorkflowsApi()
            .AddActivitiesFrom<Program>()
            .AddWorkflowsFrom<Program>()
        );

    services.AddCors(cors => cors.AddDefaultPolicy(policy => policy.AllowAnyHeader().AllowAnyMethod().AllowAnyOrigin().WithExposedHeaders("*")));
    services.AddRazorPages(options => options.Conventions.ConfigureFilter(new IgnoreAntiforgeryTokenAttribute()));

    var app = builder.Build();

    if (!app.Environment.IsDevelopment())
    {
        app.UseExceptionHandler("/Error");
        app.UseHsts();
    }

    app.UseHttpsRedirection();
    app.UseBlazorFrameworkFiles();
    app.UseRouting();
    app.UseCors();
    app.UseStaticFiles();
    app.UseAuthentication();
    app.UseAuthorization();
    app.UseWorkflowsApi();
    app.UseWorkflows();
    app.MapFallbackToPage("/_Host");
    app.Run();
```
3. **更新 appsettings.json**

    将以下配置节添加到
`appsettings.json`
或
`appsettings.Development.json`
内容如下：
```json
    {
        "Http": {
            "BaseUrl": "https://localhost:5001",
            "BasePath": "/api/workflows"
        }
    }
```
4.  **创建 \_Host.cshtml**

    为完成设置，请新建一个名为
`Pages`
并添加一个名为
`_Host.cshtml`
**Pages/_Host.cshtml**
```cshtml
    @page "/"
    @addTagHelper *, Microsoft.AspNetCore.Mvc.TagHelpers
    @{
        var baseUrl = $"{Request.Scheme}://{Request.Host}";
        var apiUrl = baseUrl + Url.Content("~/elsa/api");
        var basePath = "";
    }

    <!DOCTYPE html>
    <html>

    <head>
        <meta charset="utf-8"/>
        <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no"/>
        <title>Elsa Studio 3.0</title>
        <base href="/"/>
        <link rel="apple-touch-icon" sizes="180x180" href="@basePath/_content/Elsa.Studio.Shell/apple-touch-icon.png">
        <link rel="icon" type="image/png" sizes="32x32" href="@basePath/_content/Elsa.Studio.Shell/favicon-32x32.png">
        <link rel="icon" type="image/png" sizes="16x16" href="@basePath/_content/Elsa.Studio.Shell/favicon-16x16.png">
        <link rel="manifest" href="@basePath/_content/Elsa.Studio.Shell/site.webmanifest">
        <link rel="preconnect" href="https://fonts.googleapis.com">
        <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
        <link href="https://fonts.googleapis.com/css?family=Roboto:300,400,500,700&display=swap" rel="stylesheet"/>
        <link href="https://fonts.googleapis.com/css2?family=Ubuntu:wght@300;400;500;700&display=swap" rel="stylesheet">
        <link href="https://fonts.googleapis.com/css2?family=Montserrat:wght@400;500;600;700&display=swap" rel="stylesheet">
        <link href="https://fonts.googleapis.com/css2?family=Grandstander:wght@100&display=swap" rel="stylesheet">
        <link href="@basePath/_content/MudBlazor/MudBlazor.min.css" rel="stylesheet"/>
        <link href="@basePath/_content/CodeBeam.MudBlazor.Extensions/MudExtensions.min.css" rel="stylesheet"/>
        <link href="@basePath/_content/Radzen.Blazor/css/material-base.css" rel="stylesheet">
        <link href="@basePath/_content/Elsa.Studio.Shell/css/shell.css" rel="stylesheet">
        <link href="ElsaStudio.styles.css" rel="stylesheet">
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
    <script src="@basePath/_content/BlazorMonaco/jsInterop.js"></script>
    <script src="@basePath/_content/BlazorMonaco/lib/monaco-editor/min/vs/loader.js"></script>
    <script src="@basePath/_content/BlazorMonaco/lib/monaco-editor/min/vs/editor/editor.main.js"></script>
    <script src="@basePath/_content/MudBlazor/MudBlazor.min.js"></script>
    <script src="@basePath/_content/CodeBeam.MudBlazor.Extensions/MudExtensions.min.js"></script>
    <script src="@basePath/_content/Radzen.Blazor/Radzen.Blazor.js"></script>
    <script>
        window.getClientConfig = function() { return {
            "apiUrl": "@apiUrl",
            "basePath": "@basePath"
         } };
    </script>
    <script src="_framework/blazor.webassembly.js"></script>
    </body>

    </html>
```
## 设置客户端 <a href="#setup-client" id="setup-client"></a>

接下来，我们将修改客户端项目。

1.  **添加 Elsa Studio 包**

    进入客户端项目的根目录，并添加以下 Elsa Studio 包：
```bash
    cd ../ElsaStudio
    dotnet add package Elsa.Studio
    dotnet add package Elsa.Studio.Core.BlazorWasm
    dotnet add package Elsa.Studio.Login.BlazorWasm
    dotnet add package Elsa.Api.Client
```
2.  **修改 Program.cs**

    打开
`Program.cs`
请将以下代码替换其现有内容：

    Program.cs

（注意：由于您未提供具体的代码内容，此处仅作格式示范。实际使用时请将需要替换的代码粘贴在下方）
```csharp
    using System.Text.Json;
    using Elsa.Studio.Contracts;
    using Elsa.Studio.Core.BlazorWasm.Extensions;
    using Elsa.Studio.Dashboard.Extensions;
    using Elsa.Studio.Extensions;
    using Elsa.Studio.Login.BlazorWasm.Extensions;
    using Elsa.Studio.Login.Extensions;
    using Elsa.Studio.Login.HttpMessageHandlers;
    using Elsa.Studio.Options;
    using Elsa.Studio.Shell;
    using Elsa.Studio.Shell.Extensions;
    using Elsa.Studio.Workflows.Designer.Extensions;
    using Elsa.Studio.Workflows.Extensions;
    using Microsoft.AspNetCore.Components.Web;
    using Microsoft.AspNetCore.Components.WebAssembly.Hosting;
    using Microsoft.Extensions.Options;
    using Microsoft.JSInterop;

    // Build the host.
    var builder = WebAssemblyHostBuilder.CreateDefault(args);

    // Register root components.
    builder.RootComponents.Add<App>("#app");
    builder.RootComponents.Add<HeadOutlet>("head::after");
    builder.RootComponents.RegisterCustomElsaStudioElements();

    // Register shell services and modules.
    builder.Services.AddCore();
    builder.Services.AddShell();
    builder.Services.AddRemoteBackend(new()
    {
        ConfigureHttpClientBuilder = options => options.AuthenticationHandler = typeof(AuthenticatingApiHttpMessageHandler)
    });
    builder.Services
        .AddLoginModule()
        .UseElsaIdentity();

    builder.Services.AddDashboardModule();
    builder.Services.AddWorkflowsModule();

    // Build the application.
    var app = builder.Build();

    // Apply client config.
    var js = app.Services.GetRequiredService<IJSRuntime>();
    var clientConfig = await js.InvokeAsync<JsonElement>("getClientConfig");
    var apiUrl = clientConfig.GetProperty("apiUrl").GetString() ?? throw new InvalidOperationException("No API URL configured.");
    app.Services.GetRequiredService<IOptions<BackendOptions>>().Value.Url = new(apiUrl);

    // Run each startup task.
    var startupTaskRunner = app.Services.GetRequiredService<IStartupTaskRunner>();
    await startupTaskRunner.RunStartupTasksAsync();

    // Run the application.
    await app.RunAsync();
```
3.  **修改 MainLayout.razor**

    更新
`Layout/MainLayout.razor`
**MainLayout.razor**
```cshtml
    @inherits LayoutComponentBase

    <main>
        @Body
    </main>
```
## 启动应用程序 <a href="#run-application" id="run-application"></a>

要查看实际运行效果，请返回包含宿主项目文件的根目录：
```bash
cd ../ElsaServer
```
然后执行以下命令：
```bash
dotnet run --urls https://locahost:5001
```
您的应用程序现在可以通过 [https://localhost:5001](https://localhost:5001/) 访问。

默认情况下，您可以使用以下凭据登录：
```
username: admin
password: password
```
## 源代码 <a href="#source-code" id="source-code"></a>

本章节的源代码可在[此处](https://github.com/elsa-workflows/elsa-guides/tree/main/src/installation/elsa-server-and-studio)获取。

用心翻译，只为分享。您的打赏将使开源文档的维护更具可持续性。
<img src="../.gitbook/assets/skm.jpg" alt="">
