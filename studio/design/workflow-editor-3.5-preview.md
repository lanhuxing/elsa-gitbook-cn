# 工作流编辑器 (3.5-preview)

自 3.5.0 版本起，默认工作流编辑器进行了小幅度的界面更新。

<figure><img src="../../.gitbook/assets/new.png" alt=""><figcaption></figcaption></figure>

若您更倾向于旧版界面，请在 Blazor 项目的 Program.cs 文件中进行如下修改：
```csharp
builder.Services.AddServerSideBlazor(options =>
{
    // Comment out the V2 activity wrapper (default).
    //options.RootComponents.RegisterCustomElsaStudioElements();
    
    // To use V1 activity wrapper layout, specify the V1 component instead:
    options.RootComponents.RegisterCustomElsaStudioElements(typeof(Elsa.Studio.Workflows.Designer.Components.ActivityWrappers.V1.EmbeddedActivityWrapper));
    
    options.RootComponents.MaxJSRootComponents = 1000;
});

// Add this for the V1 designer theme (default is V2).
builder.Services.Configure<DesignerOptions>(options =>
{
    options.DesignerCssClass = "elsa-flowchart-diagram-designer-v1";
    options.GraphSettings.Grid.Type = "mesh";
});
```
在 \_Host.cshtml 文件（或 WebAssembly 情况下的 index.html）中，
`<head>`
元素：
```cshtml
@* Comment out the V2 designer.css. *@
@* <link href="_content/Elsa.Studio.Workflows.Designer/designer.css" rel="stylesheet"> *@
    
@* To use designer.v1.css for the old designer. *@
<link href="_content/Elsa.Studio.Workflows.Designer/designer.v1.css" rel="stylesheet">
```
您现在应该已经恢复了旧的设计。

<figure><img src="../../.gitbook/assets/current.png" alt=""><figcaption></figcaption></figure>

用心翻译，只为分享。您的打赏将使开源文档的维护更具可持续性。
<img src="../../.gitbook/assets/skm.jpg" alt="">
