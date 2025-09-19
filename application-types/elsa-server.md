---
描述: >-
  在本主题中，我们将创建一个作为工作流服务器的 ASP.NET Core 应用程序。
---
# Elsa 服务器

Elsa 服务器是一个基于 ASP.NET Core 的 Web 应用程序，允许您通过 REST API 管理和执行工作流。您可以将工作流存储在各种位置，例如数据库、文件系统，甚至云存储中。

## 安装设置 <a href="#setup" id="setup"></a>

以下是设置作为 Elsa 服务器的新 ASP.NET Core Web 应用程序的分步指南。

1.  **创建新的 ASP.NET 项目**

    打开命令行工具并运行以下命令：
```bash
    dotnet new web -n "ElsaServer"
```
2.  **进入项目目录**

    运行以下命令进入项目目录。
```bash
    cd ElsaServer
```
3.  **添加包**

    添加一些常用的 Elsa 包。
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
```
4. 我们需要添加一些代码以使服务器正常工作。请打开
`Program.cs`
请打开项目中的文件，并将以下代码替换原有内容。这段代码实现了多项功能，包括配置数据库连接、启用用户身份验证以及准备服务器处理工作流。

\
**Program.cs**
```csharp
    using Elsa.EntityFrameworkCore.Extensions;
    using Elsa.EntityFrameworkCore.Modules.Management;
    using Elsa.EntityFrameworkCore.Modules.Runtime;
    using Elsa.Extensions;

    var builder = WebApplication.CreateBuilder(args);
    builder.Services.AddElsa(elsa =>
    {
        // Configure Management layer to use EF Core.
        elsa.UseWorkflowManagement(management => management.UseEntityFrameworkCore(ef => ef.UseSqlite()));

        // Configure Runtime layer to use EF Core.
        elsa.UseWorkflowRuntime(runtime => runtime.UseEntityFrameworkCore(ef => ef.UseSqlite()));

        // Default Identity features for authentication/authorization.
        elsa.UseIdentity(identity =>
        {
            identity.TokenOptions = options => options.SigningKey = "sufficiently-large-secret-signing-key"; // This key needs to be at least 256 bits long.
            identity.UseAdminUserProvider();
        });

        // Configure ASP.NET authentication/authorization.
        elsa.UseDefaultAuthentication(auth => auth.UseAdminApiKey());

        // Expose Elsa API endpoints.
        elsa.UseWorkflowsApi();

        // Setup a SignalR hub for real-time updates from the server.
        elsa.UseRealTimeWorkflows();

        // Enable C# workflow expressions
        elsa.UseCSharp();
        
        // Enable JavaScript workflow expressions
        elsa.UseJavaScript(options => options.AllowClrAccess = true);

        // Enable HTTP activities.
        elsa.UseHttp(options => options.ConfigureHttpOptions = httpOptions => httpOptions.BaseUrl = new("https://localhost:5001"));

        // Use timer activities.
        elsa.UseScheduling();

        // Use email activities.
        elsa.UseEmail(email =>
        {
            email.ConfigureOptions = options =>
            {
                options.Host = "localhost";
                options.Port = 2525;
            };
        });

        // Register custom activities from the application, if any.
        elsa.AddActivitiesFrom<Program>();

        // Register custom workflows from the application, if any.
        elsa.AddWorkflowsFrom<Program>();
    });

    // Configure CORS to allow designer app hosted on a different origin to invoke the APIs.
    builder.Services.AddCors(cors => cors
        .AddDefaultPolicy(policy => policy
            .AllowAnyOrigin() // For demo purposes only. Use a specific origin instead.
            .AllowAnyHeader()
            .AllowAnyMethod()
            .WithExposedHeaders("x-elsa-workflow-instance-id"))); // Required for Elsa Studio in order to support running workflows from the designer. Alternatively, you can use the `*` wildcard to expose all headers.

    // Add Health Checks.
    builder.Services.AddHealthChecks();

    // Build the web application.
    var app = builder.Build();

    // Configure web application's middleware pipeline.
    app.UseCors();
    app.UseRouting(); // Required for SignalR.
    app.UseAuthentication();
    app.UseAuthorization();
    app.UseWorkflowsApi(); // Use Elsa API endpoints.
    app.UseWorkflows(); // Use Elsa middleware to handle HTTP requests mapped to HTTP Endpoint activities.
    app.UseWorkflowsSignalRHubs(); // Optional SignalR integration. Elsa Studio uses SignalR to receive real-time updates from the server. 

    app.Run();
```
## 启动应用程序 <a href="#run-application" id="run-application"></a>

要查看实际运行效果，请执行以下命令：
```bash
dotnet run --urls "https://localhost:5001"
```
## 源代码﻿ <a href="#source-code" id="source-code"></a>

本章节的源代码可在[此处](https://github.com/elsa-workflows/elsa-guides/tree/main/src/installation/elsa-server)获取

用心翻译，只为分享。您的打赏将使开源文档的维护更具可持续性。
<img src="../.gitbook/assets/skm.jpg" alt="">
