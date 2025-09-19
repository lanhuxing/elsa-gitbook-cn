# 内容可视化工具（3.6 预览版）

## 概述

内容可视化工具是一种可扩展的查看器，支持以格式化、表格或原始格式显示简单及复杂对象。点击放大镜图标或显示全部 <mark style="color:blue;">[...]</mark> 省略号即可启动可视化工具。

<figure><img src="../../.gitbook/assets/Screenshot 2025-07-06 234638.png" alt=""><figcaption></figcaption></figure>

{% hint style="info" %}
当内容超过 300 个字符时才会显示 <mark style="color:blue;">[...]</mark> 标记
{% endhint %}
`DefaultContentVisualizerProvider`
尝试通过调用
`CanVisualize`
每个已注册可视化工具的匹配方法。如果找到匹配的可视化工具，系统会自动选中它——这可以在右上角看到。如果没有可视化工具匹配，则
`DefaultContentVisualizer`
作为备用选项。您可以通过右上角的下拉菜单切换可用的可视化工具。选定可视化工具后，其支持的渲染器将显示在左侧标签页中。

<figure><img src="../../.gitbook/assets/Screenshot 2025-07-07 002030.png" alt=""><figcaption><p>美化渲染器</p></figcaption></figure>

<figure><img src="../../.gitbook/assets/Screenshot 2025-07-07 002508.png" alt=""><figcaption><p>表格渲染器</p></figcaption></figure>

复制图标现在会以美化格式（而非表格视图使用的原始格式）复制内容。

{% hint style="info" %}
小锁图标支持在弹出窗口中同时编辑美化内容和原始内容。虽然修改不会被持久保存，但这对于调试或测试工作流和活动非常有帮助。
{% endhint %}

## 自定义可视化工具

Elsa Studio 内置了 JSON 可视化工具，支持对数组值进行美化格式和表格格式渲染。以下是
`JsonContentVisualizer`
实现：
```csharp
public class JsonContentVisualizer : IContentVisualizer
{
    // The display name of the visualizer
    public string Name => "Json";

    // The Syntax used to render the language in the Monaco Editor
    public string Syntax => "json";

    /// Evaluates the input and returns true if this visualizer can be used
    public bool CanVisualize(object input)
    {
        // Code here...
    }

    /// The method to return prettyfied contents
    /// Note: Return null if this method is not supported in your visualizer
    public string? ToPretty(object input)
    {
        // Code here ...
    }

    /// The method to return tabulated contents
    /// Note: Return null if this method is not supported in your visualizer
    public TabulatedContentVisualizer? ToTable(object input)
    {
        // Code here ...
    }
}
```
随后可以通过以下方式注册可视化工具：

<pre class="language-csharp"><code class="lang-csharp"><strong>// 通过依赖注入注册内容可视化工具
</strong>services.AddContentVisualizer&#x3C;JsonContentVisualizer>();
</code></pre>

注册后的可视化工具将出现在可视化工具下拉列表中，并在评估可用可视化工具时被调用。

用心翻译，只为分享。您的打赏将使开源文档的维护更具可持续性。
<img src="../../.gitbook/assets/skm.jpg" alt="">
