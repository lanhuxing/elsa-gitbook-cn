# UI 提示

## 使用 UI 提示

UI 提示功能允许您在 Elsa Studio 中指定要渲染的输入编辑器类型。它们通过以下方式设置：
`InputAttribute`
与
`UIHint`
属性。有一个
`InputUIHints`
一个包含设计器中所有可用内置UI提示的类。
```csharp
[Input(
    Description = "Choose to download one file or entire folder",
    DefaultValue = "File",
    Options = new[] { "File", "Folder" },
    UIHint = InputUIHints.RadioList
    )]
public Input<string> SelectedRadioOption { get; set; } = default!;
```
## 示例

### 复选框
```
// Some code
```
### 清单控件类型

public const string Checkbox = "checkbox";\
public const string CheckList = "checklist";\
public const string CodeEditor = "code-editor";\
public const string DateTimePicker = "datetime-picker";\
public const string DropDown = "dropdown";\
public const string DynamicOutcomes = "dynamic-outcomes";\
public const string ExpressionEditor = "expression-editor";\
public const string HttpStatusCodes = "http-status-codes";\
public const string JsonEditor = "json-editor";\
public const string MultiLine = "multiline";\
public const string MultiText = "multitext";\
public const string OutcomePicker = "outcome-picker";\
public const string OutputPicker = "output-picker";\
public const string RadioList = "radiolist";\
public const string SingleLine = "singleline";\
public const string FlowSwitchEditor = "flow-switch-editor";\
public const string SwitchEditor = "switch-editor";\
public const string TypePicker = "type-picker";\
public const string VariablePicker = "variable-picker";\
public const string WorkflowDefinitionPicker = "workflow-definition-picker";

Elsa Studio 默认支持多种界面提示控件类型。

用心翻译，只为分享。您的打赏将使开源文档的维护更具可持续性。
<img src="../../.gitbook/assets/skm.jpg" alt="">
