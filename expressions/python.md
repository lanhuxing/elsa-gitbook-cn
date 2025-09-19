# Python

在创建工作流时，您经常需要编写动态表达式。本文概述了如何启用 Python 表达式以及可使用的函数和对象。

## 安装 Python

在使用 Python 表达式之前，我们首先需要安装 Python 本身。

### Windows 系统

按照以下步骤在 Windows 上安装 Python。

{% stepper %}
{% step %}
下载安装程序

* 访问 [Python 官方下载页面](https://www.python.org/downloads/windows/)
* 点击最新版本的 "Download Windows installer" 链接
{% endstep %}

{% step %}
运行安装程序

* 找到已下载的
`.exe`
{% step %}
验证安装

* 打开命令提示符（
`cmd`
* 类型
`python --version`
{% 步骤 %}
查找Python安装路径

要在Windows上定位Python安装目录：

* 打开命令提示符。
* 输入
`where python`
按回车键。
* 此命令将显示Python可执行文件的路径。

共享库（
`python38.dll`
) 通常位于与 Python 可执行文件相同的目录中。

请记下该文件的完整路径。
`python38.dll`
文件。我们很快会用到它。
{% endstep %}
{% endstepper %}

### MacOS系统

请按照以下步骤在MacOS上安装Python。

{% stepper %}
{% step %}
下载安装程序

* 访问[Python官方下载页面](https://www.python.org/downloads/macos/)
* 点击最新版本的"Download macOS 64-bit installer"下载链接
{% endstep %}

{% step %}
运行安装程序

* 找到已下载的
`.pkg`
{% 步骤 %}
验证安装

* 打开终端。
* 输入
`python3 --version`
{% 步骤 %}
查找Python安装路径

* 打开终端。
* 输入以下命令并按回车键：
```bash
    which python3
```
* 这将显示Python可执行文件的路径。

共享库（
`libpython3.8.dylib`
通常位于
`lib`
Python 安装路径下的目录。

请记下该目录的完整路径。
`libpython3.8.dylib`
文件。我们很快会用到它。
{% endstep %}
{% endstepper %}

### 配置环境变量

请确保配置好
`PYTHONNET_PYDLL`
将环境变量设置为指向上一步中找到的 Python DLL。

同时请确保设置
`PYTHONNET_RUNTIME`
至
`coreclr`
{% hint style="info" %}
详细文档请参考 [Pythonnet GitHub 项目](https://github.com/pythonnet/pythonnet)。
{% endhint %}

## 安装 Python 功能

Python 表达式功能由以下包提供：
```bash
dotnet package add Elsa.Python
```
您可以通过以下方式启用该功能：

{% code title="Program.cs" %}
```csharp
services.AddElsa(elsa =>
{
   elsa.UsePython();
});
```
### 配置

该
`UsePython`
扩展提供了一个接受委托的重载，允许您配置
`PythonFeature`
它本身公开了一个用于配置的委托
`PythonOptions`
{% code title="Program.cs" %}
```csharp
services.AddElsa(elsa =>
{
   elsa.UsePython(python =>
   {
      python.PythonOptions += options =>
      {
         options.AddScript(sb =>
         {
            sb.AppendLine("def greet():");
            sb.AppendLine("    return \"Hello, welcome to Python!\"");
         });
      }
   });
});
```
{% endcode %}

## 全局对象

以下函数和对象在所有Python表达式中可用：

* [output](python.md#output)
* [input](python.md#input)
* [variables](python.md#variables)
* [execution_context](python.md#execution_context)

### output

该
`output`
该对象提供了访问活动输出的方法。
```python
# Get the output of the specified activity, optionally specifying a specific output.
get(string, string?): object?

# Gets the output of the last executed activity.
last_result(): object?
```
### 输入

### 变量
`variables`
该对象提供了对工作流变量的访问权限。例如，若您的工作流中有一个名为 OrderId 的变量，您可以通过以下 Python 表达式来获取和设置该工作流变量：
```python
import uuid

# Set the OrderId workflow variable.
variables.OrderId = uuid.uuid4();

# Get the OrderId workflow variable.
orderId = variables.OrderId;

# Set the OrderId workflow variable using the 'set' method.
variables.set("OrderId", uuid.uuid4())

# Get the OrderId workflow variable using the 'get' method.
orderId = variables.get("OrderId")
```
输入对象提供了对工作流输入的访问权限。
```python
input.get(string): object?
```
### execution\_context（执行上下文）

execution\_context 对象提供对以下信息的访问：
```python
workflow_instance_id: string
correlation_id: string
```


用心翻译，只为分享。您的打赏将使开源文档的维护更具可持续性。
<img src="../.gitbook/assets/skm.jpg" alt="">
