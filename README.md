---
描述：Elsa Workflows 3 介绍
---
# Elsa Workflows 3

Elsa Workflows 是一套开源的 .NET 库，旨在为 .NET 应用程序增强工作流能力。可以将其视为在 .NET 中构建工作流引擎的乐高积木。

在 Elsa 中，可以通过以下不同方式定义工作流：

* 通过编写 .NET 代码以编程方式定义。
* 使用内置设计器进行可视化定义，非开发人员或偏好可视化操作的用户可以轻松创建和修改工作流。
* 使用 JSON 以声明式方式定义。

## 定义工作流

使用 .NET 代码以编程方式定义工作流：
```csharp
// Define workflows directly from code.
var workflow = new Sequence
{
    Activities =
    {
        new WriteLine("Hello World!"),
        new Delay(TimeSpan.FromSeconds(1)),
        new WriteLine("It is nice to meet you!")
    }
};
```
并且/或者，通过 [Elsa Studio](application-types/elsa-studio.md) 可视化定义工作流：

<div data-full-width="false"><figure><img src=".gitbook/assets/sample-workflow-hello-world.png" alt=""><figcaption><p><kbd>可视化设计工作流</kbd></p></figcaption></figure></div>

并且/或者，使用 JSON 以声明式方式定义工作流：
```json
{
  "id": "1",
  "definitionId": "1",
  "name": "Hello World",
  "version": 1,
  "root": {
    "id": "Flowchart1",
    "type": "Elsa.Flowchart",
    "activities": [
      {
        "id": "WriteLine1",
        "type": "Elsa.WriteLine",
        "text": {
          "typeName": "String",
          "expression": {
            "type": "Literal",
            "value": "Hello World!"
          }
        }
      }
    ]
  }
}
```
## 使用场景

1. **在 .NET 应用程序中集成工作流执行**：为现有应用程序添加工作流执行能力。
2. **独立工作流服务器**：将 Elsa 部署为独立工作流服务器，用于管理组织内的各类业务流程。
3. **预构建 Docker 容器**：无需构建自定义工作流服务器，可选择托管预构建的 Docker 镜像作为独立工作流服务器，通过 REST API 与引擎交互。

## 核心特性

1. **长时与短时工作流**：工作流既可以是毫秒级完成的短时任务，也可以是持续数小时、数天、数周、数月甚至数年的长时任务。
2. **活动库**：Elsa 提供丰富的开箱即用活动组件，为构建符合业务需求的灵活高效工作流提供基础模块。
3. **触发器机制**：工作流可根据特定事件或条件自动触发，实现与现有流程的无缝自动化集成。
4. **动态表达式**：支持使用 C#、JavaScript 或 Liquid 表达式在运行时进行动态值计算，增强工作流逻辑。基于高度模块化和可扩展的架构，可进行自定义扩展。
5. **可扩展性**：采用可扩展架构设计，可轻松添加自定义活动并与其他系统集成。
6. **可复用 Web 设计器**：通过 Elsa Studio 提供的基于 Web 的拖放式设计器，用户可依托模块化可扩展框架可视化创建工作流。
7. **弹性扩展能力**：专为高性能设计，支持跨集群多节点部署实现水平扩展。

## 已知限制

Elsa 持续演进中，虽然提供强大功能，但仍存在以下已知限制及待完善事项：

* 文档体系仍在持续完善中
* 当前设计器仅支持无需输入且不包含触发器的工作流启动，该功能将在未来版本提供
* 设计器目前仅支持流程图活动，序列图和状态机活动支持计划于未来版本实现
* 尚未实现用户界面输入验证功能

用心翻译，只为分享。您的打赏将使开源文档的维护更具可持续性。
<img src=".gitbook/assets/skm.jpg" alt="">
