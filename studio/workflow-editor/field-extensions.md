# 字段扩展功能

## 概述

字段扩展功能使您能够直接在工作室中为活动元素添加功能，而无需在Elsa服务器端进行操作。扩展可进行排序和筛选，并支持在以下场景中呈现：所有组件、特定组件
`InputUIHints`
组件、具体活动名称或
`InputAttribute.DefaultSyntax`
## 示例

在此示例中，对 **Client** 属性应用了一个简单的字段扩展。该扩展会在所有
`InputUiHint.DropDown`
此外，在查询编辑器顶部还有一个额外的工具栏——仅在语法类型为
`"sql"`
<figure><img src="../../.gitbook/assets/420121687-6f84fbad-5e5e-4e20-ae2d-314a42b05674.png" alt=""><figcaption></figcaption></figure>

## 创建字段扩展

要创建字段扩展，您可以实现
`IFieldExtension`
接口：
```csharp
public interface IUIFieldExtensionHandler
{
    // The order in which the extensions should be displayed.
    int DisplayOrder { get; set; }

    // If set to true and no restricting types are set, either with <c>UIHintComponent</c>, <c>ActivityTypes</c> or <c>Syntaxes</c>, this extension will be rendered for in all field types.
    bool IncludeForAll { get; set; }

    // The position to render the extension within the field.
    FieldExtensionPosition Position { get; set; }

    // The UIHint component this extension should be rendered for.
    string UIHintComponent { get; set; }

    // The activities this extension should be rendered for.
    List<string> ActivityTypes { get; set; }

    // The syntaxes this extension should be rendered for.
    List<string> Syntaxes { get; set; }

    // Returns true if the handler extension the specified or is empty.
    bool GetExtensionForInputComponent(string componentName);

    // Returns a <see cref="RenderFragment"/> of the added extension.
    RenderFragment DisplayExtension(DisplayInputEditorContext context);
}
```
随后通过依赖注入（DI）注册自定义扩展。
```csharp
// Register the field enhancer with DI.
services.AddUIFieldEnhancerHandler<CustomFieldExtension>();
```
所有相关元素现在将自动应用此扩展。

用心翻译，只为分享。您的打赏将使开源文档的维护更具可持续性。
<img src="../../.gitbook/assets/skm.jpg" alt="">
