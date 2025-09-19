# 本地化支持

## Elsa Studio 本地化功能

Elsa Studio 本地化功能支持将工作室用户界面适配为多种语言显示。
`ILocalizationProvider`
是需要实现的接口，用于为Studio用户界面提供本地化字符串。

创建您自己的本地化文件（使用资源文件或任何替代方法）并实现该接口。
`ILocalizationProvider`
接口。

之后，在依赖注入（DI）容器中注册您的实现。
```csharp
builder.Services.AddSingleton<ILocalizationProvider, MyLocalizationProvider>();
```
## 启用本地化的步骤

### 对于 Blazor Server

1. 添加对
`Elsa.Studio.Localization.BlazorServer`
包。
2. 将以下内容添加到您的
`Program.cs`

```csharp
    // Define the Localization Configuration
    var localizationConfig = new LocalizationConfig
    {
        ConfigureLocalizationOptions = options =>
        {
            configuration.GetSection(LocalizationOptions.LocalizationSection).Bind(options);
            options.SupportedCultures = new[] { options?.DefaultCulture ?? new LocalizationOptions().DefaultCulture }
                .Concat(options?.SupportedCultures.Where(culture => culture != options?.DefaultCulture) ?? []) .ToArray();
        }
    };

    // Register the Localization Module
    builder.Services.AddLocalizationModule(localizationConfig);

    // If using your own, register your locallization provider
    builder.Services.AddSingleton<ILocalizationProvider, MyLocalizationProvider>();

    // Add The localization Middleware. Making Sure that Controllers are also mapped.
    app.UseElsaLocalization();
    app.MapControllers();
```
3. 在配置文件中添加以下配置：
`appsettings.json`
文件，指定支持的区域文化。
```json
    "Localization": {
      "DefaultCulture": "en-US",
      "SupportedCultures": [
        "en-GB",
        "nl-NL"
      ]
    }
```
### 针对 Blazor WebAssembly

1. 添加对 的引用
`Elsa.Studio.Localization.BlazorWasm`
包。
2. 定义本地化配置
```csharp
    // Define the Localization Configuration
    var localizationConfig = new LocalizationConfig
    {
        ConfigureLocalizationOptions = options =>
        {
            configuration.GetSection(LocalizationOptions.LocalizationSection).Bind(options);
            options.SupportedCultures = new[] { options?.DefaultCulture ?? new LocalizationOptions().DefaultCulture }
                .Concat(options?.SupportedCultures.Where(culture => culture != options?.DefaultCulture) ?? []) .ToArray();
        }
    };

    // Register the Localization Module
    builder.Services.AddLocalizationModule(localizationConfig);

    // If using your own, register your locallization provider
    builder.Services.AddSingleton<ILocalizationProvider, MyLocalizationProvider>();

    // Use the localization Middleware
    await app.UseElsaLocalization();
```
3. 在配置文件中添加以下配置：
`appsettings.json`
文件，指定支持的区域文化。
```json
    "Localization": {
      "DefaultCulture": "en-US",
      "SupportedCultures": [
        "en-GB",
        "nl-NL"
      ]
    }
```


用心翻译，只为分享。您的打赏将使开源文档的维护更具可持续性。
<img src="../.gitbook/assets/skm.jpg" alt="">
