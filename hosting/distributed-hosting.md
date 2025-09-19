---
description: >-
  分布式环境下配置Elsa工作流指南，涵盖运行时、锁定机制、缓存及Quartz.NET集群配置。
---
# 分布式托管

在分布式环境中部署 Elsa 工作流时，必须进行正确配置以确保多节点间的可靠性与一致性。需要配置以下四个关键组件：

1. **分布式运行时**
2. **分布式锁定**
3. **分布式缓存**
4. **Quartz.NET 集群模式**

### 1. 分布式运行时

默认情况下，Elsa 使用
`LocalWorkflowRuntime`
，这不适用于在运行多个实例的 Kubernetes 或 Azure 应用服务等分布式环境。请改用以下任一方案：

*
`DistributedWorkflowRuntime`
*
`ProtoActorWorkflowRuntime`
两种选项都能确保工作流实例以同步方式执行，防止多个进程同时操作同一实例。

要启用**分布式工作流运行时**，请按如下方式配置Elsa：
```csharp
elsa.UseWorkflowRuntime(runtime =>
{
   runtime.UseDistributedRuntime();
});
```
启用**分布式运行时**时，必须同时配置分布式锁定提供程序。

### 2. 分布式锁定

为防止多个节点同时执行和更新同一工作流实例，Elsa 采用**分布式锁定**机制。该机制确保各节点对工作流实例的访问保持同步。

分布式锁定通过获取共享资源（如**数据库**、**Redis** 或** blob 存储**）的租约（锁）来实现。

例如，要使用 **PostgreSQL** 配置分布式锁定，请使用：
```csharp
elsa.UseWorkflowRuntime(runtime =>
{
   runtime.UseDistributedRuntime();
   runtime.DistributedLockProvider = serviceProvider => 
      new PostgresDistributedSynchronizationProvider(postgresConnectionString, options =>
      {
         options.KeepaliveCadence(TimeSpan.FromMinutes(5));
         options.UseMultiplexing();
      });
});
```
### 3. 分布式缓存

集群中的每个节点都维护着工作流定义及其他关键数据的本地内存缓存。为确保一致性，当发生变更时，必须将缓存失效信息传播至所有节点。

这一机制通过**事件驱动的发布/订阅消息传递**实现，该功能基于
`DistributedCacheFeature`
示例配置：
```csharp
elsa.UseDistributedCache(distributedCaching =>
{
   distributedCaching.UseMassTransit();
});
```
#### 配置MassTransit

使用 **MassTransit** 实现分布式缓存时，需通过消息代理（如 **RabbitMQ**）进行配置：
```csharp
elsa.UseMassTransit(massTransit =>
{
   massTransit.UseRabbitMq(rabbitMqConnectionString, rabbit => rabbit.ConfigureTransportBus = (context, bus) =>
   {
      bus.PrefetchCount = 50;
      bus.Durable = true;
      bus.AutoDelete = false;
      bus.ConcurrentMessageLimit = 32;
   });
});
```
### 4. Quartz.NET 集群模式

为确保计划任务在集群中仅执行一次，需将 **Quartz.NET** 配置为使用持久化存储并启用集群模式。若使用 Quartz 作为调度提供程序（而非内存调度器或 Hangfire），此配置是必需的。

#### 配置示例：
```csharp
// Set Quartz as the scheduling provider.
elsa.UseScheduling(scheduling =>
{
   scheduling.UseQuartzScheduler();
});

// Configure Quartz with a persistent store.
elsa.UseQuartz(quartz =>
{
   // This extension enables cluster mode automatically.
   quartz.UsePostgreSql(postgresConnectionString);
});
```
### 结论

通过正确配置这四个组件，Elsa工作流能够在分布式环境中可靠运行，确保工作流执行保持同步、缓存更新正确传播，以及定时任务高效运行且无冲突。

用心翻译，只为分享。您的打赏将使开源文档的维护更具可持续性。
<img src="../.gitbook/assets/skm.jpg" alt="">
