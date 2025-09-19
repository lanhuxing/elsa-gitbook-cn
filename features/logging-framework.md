# 日志框架

**Elsa.Logging** 模块提供了一种灵活可扩展的方式来捕获、结构化日志条目并将其路由到不同的接收器。您可以通过编程方式或配置文件配置日志记录，并通过自定义接收器扩展框架以实现完全控制。

## 编程式配置

您可以直接在应用程序代码中配置日志接收器。例如，在您的
`Program.cs`
您好！请问有什么我可以帮助您的吗？
```csharp
// Example 1: Console target via built-in provider.
var consoleLogger = LoggerFactory.Create(lb =>
{
    lb.ClearProviders();
    lb.AddConsole();
    lb.AddFilter("Demo", LogLevel.Debug);
    lb.SetMinimumLevel(LogLevel.Information);
});

// Example 2: Pretty File target via Serilog (text template).
var filePrettyFactory = LoggerFactory.Create(lb =>
{
    var serilogConfig = new LoggerConfiguration()
        .MinimumLevel.Information()
        .WriteTo.File("App_Data/logs/activity-pretty-.log",
            rollingInterval: RollingInterval.Day,
            outputTemplate: "[{Timestamp:HH:mm:ss} {Level:u3}] {Message:lj}{NewLine}{Exception}")
        .CreateLogger();

    lb.ClearProviders();
    lb.AddFilter("Demo", LogLevel.Debug);
    lb.AddSerilog(serilogConfig, dispose: true);
});

// Example 3. JSON File target via Serilog (compact JSON).
var fileJsonFactory = LoggerFactory.Create(lb =>
{
    var serilogJson = new LoggerConfiguration()
        .MinimumLevel.Debug()
        .WriteTo.File(new CompactJsonFormatter(), "App_Data/logs/activity-json-.log",
            rollingInterval: RollingInterval.Day)
        .CreateLogger();

    lb.ClearProviders();
    lb.AddSerilog(serilogJson, dispose: true);
});

// Enable the Logging Framework.
elsa.UseLoggingFramework(logging =>
{
    // Add sinks manually using factories defined in the 3 examples above.
    logging.AddLogSink(new LoggerSink("Console (via code)", consoleLogger));
    logging.AddLogSink(new LoggerSink("File (pretty)", filePrettyFactory));
    logging.AddLogSink(new LoggerSink("File (JSON)", fileJsonFactory));
    
    // Alternative to defining sinks hardcoded as done above, we can get sinks from configuration.
    logging.UseConsole(); // Installs the Console Log Sink Factory.
    logging.UseSerilog(); // Installs the Serilog Log Sink Factory.
    
    // Bind the "LoggingFramework:Defaults" section. Default sinks are used when the Log activity doesn't specify what sinks to write to.
    logging.ConfigureDefaults(options => configuration.GetSection("LoggingFramework").Bind(options));
});
```
本示例演示了如何创建自定义接收器、注册内置接收器工厂、从配置中绑定
`appsettings.json`
，并手动添加接收器。

## 通过 appsettings.json 进行配置

您还可以在您的
`appsettings.json`
文件：
```json
{
  "LoggingFramework": {
    "Defaults": [
      "Console",
      "FilePretty",
      "FileJson"
    ],
    "Sinks": [
      {
        "Type": "Console",
        "Name": "Console",
        "Options": {
          "MinLevel": "Information",
          "CategoryFilters": {
            "Process": "Information",
            "Process.Nested": "Debug",
            "Process.Nested.Inner": "Information"
          },
          "Formatter": "Default",
          "TimestampFormat": "HH:mm:ss ",
          "DisableColors": true
        }
      },
      {
        "Type": "Serilog",
        "Name": "FilePretty",
        "Options": {
          "Path": "App_Data/logs/activity-pretty-.log",
          "RollingInterval": "Day",
          "Template": "[{Timestamp:HH:mm:ss} {Level:u3}] {Message:lj}{NewLine}{Exception}",
          "MinLevel": "Information"
        }
      },
      {
        "Type": "Serilog",
        "Name": "FileJson",
        "Options": {
          "Path": "App_Data/logs/activity-json-.log",
          "RollingInterval": "Day",
          "Formatter": "CompactJson",
          "MinLevel": "Debug"
        }
      }
    ]
  }
}
```
每个接收器都指定了工厂类型、名称和选项。

## 日志级别与类别

日志接收器遵循与内置 ASP.NET Core 日志系统相同的过滤语义。每个接收器定义一个最低日志级别，并可指定特定类别的覆盖规则。当日志活动发出日志条目时，提供给 **Category** 输入的值将用于评估这些过滤器。

例如，以下 .NET 日志配置允许
`Warning`
默认情况下为更高，但仅
`Information`
及以上版本
`Microsoft.Hosting.Lifetime`
您好！请问有什么我可以帮助您的吗？
```
{
  "Logging": {
    "LogLevel": {
      "Default": "Warning",
      "Microsoft.Hosting.Lifetime": "Information"
    }
  }
}
```
您可以通过以下方式实现相同的行为：
`LoggingFramework`
在配置接收器时，section 部分。采用前述配置的接收器仅在启用指定类别的日志级别时才会输出条目。这意味着选择
`Category = "Process.Nested"`
在
`Log`
该活动将使用
`Debug`
来自示例配置的级别覆盖，同时
`Category = "Process.Nested.Inner"`
将删除低于阈值的条目
`Information`
## 日志活动

工作流设计器可将**日志**活动拖放至画布，通过工作流生成结构化日志条目。
`Message`
输入支持[消息模板](https://learn.microsoft.com/en-us/dotnet/core/extensions/logging#log-message-template)，允许使用占位符，例如
`Hello {Name}`
将通过**Arguments**输入提供的运行时值替换。

该活动暴露以下属性：

* **Message**：要输出的日志消息模板。
* **Level**：日志级别（跟踪、调试、信息、警告、错误、严重）。
* **Category**：日志类别（默认为“Process”）。
* **Arguments**：消息模板中命名或索引占位符的值。
* **Attributes**：要包含为属性的附加键/值对。
* **SinkNames**：要写入的目标接收器（显示为可用接收器的复选框列表）。

当应用程序暴露多个接收器时，它们会出现在**Sinks**选择器中，以便工作流作者可以为日志条目选择一个或多个目标。

在工作流中的使用示例：
```csharp
new Log("Workflow started", LogLevel.Information)
```
您也可以指定接收器和属性：
```csharp
new Log
{
    Message = new("Order received: {OrderId}"),
    Arguments = new(new { OrderId = orderId }),
    SinkNames = new(new[] { "FileJson" })
}
```
## 扩展自定义接收器（Sinks）

要完全掌控日志记录，您可以实现自己的
`ILogSinkFactory`
一家工厂可以通过代码和配置（例如通过...）来构建接收器。
`appsettings.json`
)，从而实现可复用且可配置的日志记录目标。Elsa提供了诸如
`ConsoleLogSinkFactory`
和
`SerilogLogSinkFactory`
以下内容可作为参考。

要实现自定义接收器：

1. 创建一个实现
`ILogSinkFactory<TOptions>`
2. 在DI容器中注册您的工厂。
3. 在配置或代码中引用您的接收器类型。

示例：
```csharp
public class MyCustomLogSinkFactory : ILogSinkFactory<MyCustomOptions>
{
    public string Type => "MyCustom";
    public ILogSink Create(string name, MyCustomOptions options)
    {
        // Create and return your custom sink.
    }
}

// Register in DI:
services.AddScoped<ILogSinkFactory, MyCustomLogSinkFactory>();
```
注册后，即可通过配置使用该工厂：
```csharp
{
  "LoggingFramework": {
    "Sinks": [
      {
        "Type": "MyCustom",
        "Name": "MySink",
        "Options": {
          // Custom option values
        }
      }
    ]
  }
}
```
## 参考文献

* 参见
`ConsoleLogSinkFactory`
和
`SerilogLogSinkFactory`
有关实现示例，请参阅：
* 通过代码或配置灵活配置接收器，实现最大程度的灵活性。
* 使用
`Log`
在工作流中活动以发出结构化日志条目。

用心翻译，只为分享。您的打赏将使开源文档的维护更具可持续性。
<img src="../.gitbook/assets/skm.jpg" alt="">
