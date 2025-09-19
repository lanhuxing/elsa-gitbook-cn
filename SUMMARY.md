# 目录

* [Elsa Workflows 3](README.md)

## 入门指南

* [核心概念](getting-started/concepts/README.md)
  * [执行结果](getting-started/concepts/outcomes.md)
  * [关联ID](getting-started/concepts/correlation-id.md)
* [Hello World](getting-started/hello-world.md)
* [环境要求](getting-started/prerequisites.md)
* [程序包](getting-started/packages.md)
* [容器部署](getting-started/containers/README.md)
  * [Docker](getting-started/containers/docker.md)
  * [Docker Compose](getting-started/containers/docker-compose/README.md)
    * [Elsa服务端 + Studio](getting-started/containers/docker-compose/elsa-server-+-studio.md)
    * [Elsa服务端 + Studio - 单镜像](getting-started/containers/docker-compose/elsa-server-+-studio-single-image.md)
    * [持久化数据库](getting-started/containers/docker-compose/persistent-database.md)
    * [Traefik网关](getting-started/containers/docker-compose/traefik.md)

## 应用类型

* [Elsa服务端](application-types/elsa-server.md)
* [Elsa Studio](application-types/elsa-studio.md)
* [Elsa服务端 + Studio (WASM模式)](application-types/elsa-server-+-studio-wasm.md)

## 操作指南

* [HTTP工作流](guides/http-workflows/README.md)
  * [编程方式](guides/http-workflows/programmatic.md)
  * [设计器方式](guides/http-workflows/designer.md)
* [外部应用交互](guides/external-application-interaction.md)
* [从JSON加载工作流](guides/loading-workflows-from-json.md)
* [运行工作流](guides/running-workflows/README.md)
  * [使用Elsa Studio](guides/running-workflows/using-elsa-studio.md)
  * [使用触发器](guides/running-workflows/using-a-trigger.md)
  * [调度工作流活动](guides/running-workflows/dispatch-workflow-activity.md)

## 活动组件

* [通用属性](activities/common-properties.md)
* [控制流](activities/control-flow/README.md)
  * [决策分支](activities/control-flow/decision.md)
* [MassTransit集成](activities/masstransit/README.md)
  * [教程](activities/masstransit/tutorial.md)
* [诊断工具](activities/diagnostics/README.md)
  * [日志记录](activities/diagnostics/log.md)

## 表达式

* [C#表达式](expressions/c.md)
* [JavaScript表达式](expressions/javascript.md)
* [Python表达式](expressions/python.md)
* [Liquid模板](expressions/liquid.md)

## 扩展能力

* [自定义活动组件](extensibility/custom-activities.md)
* [可复用触发器](extensibility/reusable-triggers-3.5-preview.md)

## 多租户

* [功能介绍](multitenancy/introduction.md)
* [配置指南](multitenancy/setup.md)

## 运维管理

* [工作流实例变量](operate/workflow-instance-variables.md)
* [工作流激活策略](operate/workflow-activation-strategies.md)
* [异常事件](operate/incidents/README.md)
  * [处理策略](operate/incidents/strategies.md)
  * [配置方法](operate/incidents/configuration.md)

## 性能优化

* [日志持久化](optimize/log-persistence.md)
* [数据保留策略](optimize/retention.md)

## 部署架构

* [分布式部署](hosting/distributed-hosting.md)

## Studio设计器

* [设计功能](studio/design/README.md)
  * [工作流编辑器 (3.5预览版)](studio/design/workflow-editor-3.5-preview.md)
  * [活动选择器 (3.7预览版)](studio/design/activity-pickers-3.7-preview.md)
* [工作流编辑器](studio/workflow-editor/README.md)
  * [UI提示](studio/workflow-editor/ui-hints.md)
  * [内容可视化器 (3.6预览版)](studio/workflow-editor/content-visualisers-3.6-preview.md)
  * [字段扩展](studio/workflow-editor/field-extensions.md)
* [本地化支持](studio/localization.md)

## 认证授权

* [身份验证](authentication/authentication.md)

## 功能特性

* [动态调整](features/alterations/README.md)
  * [调整方案](features/alterations/alteration-plans/README.md)
    * [REST API接口](features/alterations/alteration-plans/rest-api.md)
  * [应用调整](features/alterations/applying-alterations/README.md)
    * [REST API接口](features/alterations/applying-alterations/rest-api.md)
    * [扩展机制](features/alterations/applying-alterations/extensibility.md)
* [日志框架](features/logging-framework.md)

用心翻译，只为分享。您的打赏将使开源文档的维护更具可持续性。
<img src=".gitbook/assets/skm.jpg" alt="">
