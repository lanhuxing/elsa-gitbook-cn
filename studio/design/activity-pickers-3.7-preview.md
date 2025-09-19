# 活动选择器 (3.7-preview)

## 概述

本节说明如何更改工作流编辑器中使用的活动选择器。目前支持两种活动选择器类型：手风琴式（默认）和树形视图。

## 手风琴式选择器

要使用手风琴式活动选择器，请添加以下配置代码。
```csharp
builder.Services.AddScoped<IActivityPickerComponentProvider, AccordionActivityPickerComponentProvider>();
```
<figure><img src="../../.gitbook/assets/Screenshot 2025-07-06 170218.png" alt="" width="141"><figcaption><p>手风琴控件示例</p></figcaption></figure>

当使用[嵌套活动类别](../../extensibility/custom-activities.md#activity-metadata)时，手风琴选择器默认返回字符串中的第一个类别。您可以通过指定自定义
`CategoryDisplayResolver`
您好！请问有什么可以帮您的吗？
```csharp
builder.Services.AddScoped<IActivityPickerComponentProvider>(sp => new AccordionActivityPickerComponentProvider
{
    // Example - Replace the default category resolver with a custom one.
    CategoryDisplayResolver = category => category.Split('/').Last().Trim()
});
```
## 树状视图

要使用树状视图活动选择器，请添加以下代码行。
```csharp

builder.Services.AddScoped<IActivityPickerComponentProvider, TreeviewActivityPickerComponentProvider>();
```
<figure><img src="../../.gitbook/assets/Screenshot 2025-07-06 165657.png" alt="" width="142"><figcaption><p>树状视图示例</p></figcaption></figure>

用心翻译，只为分享。您的打赏将使开源文档的维护更具可持续性。
<img src="../../.gitbook/assets/skm.jpg" alt="">
