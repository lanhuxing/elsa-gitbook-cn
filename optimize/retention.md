---
description: >-
  本节介绍保留功能及其如何用于自动删除已完成的工作流实例。
---
# 数据保留策略

## 配置说明 <a href="#configuration" id="configuration"></a>

要启用数据保留模块，您需要首先开启数据保留功能。
```csharp
elsa.UseRetention(r =>
{
    r.SweepInterval = TimeSpan.FromMinutes(30);
    r.AddDeletePolicy("Delete all finished workflows", _ => new RetentionWorkflowInstanceFilter()
    {
        WorkflowStatus = WorkflowStatus.Finished
    });
});
```
The
`SweepInterval`
保留功能将根据此设置定期检查是否存在符合任何已配置策略的工作流。默认情况下，保留模块会提供一个
`AddDeletePolicy`
方法，用于删除与给定条件匹配的工作流实例。
`RetentionWorkflowInstanceFilter`
请注意，该策略接受一个返回函数的参数
`RetentionWorkflowInstanceFilter`
该函数在每次调用时均会被执行。
`SweepInterval`
## 示例 <a href="#example" id="example"></a>

如果工作流已存在，则将其删除
`Finished`
已经超过一小时：
```csharp
elsa.UseRetention(r =>
{
    r.SweepInterval = TimeSpan.FromSeconds(30);
    r.AddDeletePolicy("Delete all finished workflows", sp =>
    {
        ISystemClock clock = sp.GetRequiredService<ISystemClock>();
        DateTimeOffset threshold = clock.UtcNow.Subtract(TimeSpan.FromHours(1));
        
        return new RetentionWorkflowInstanceFilter()
        {
            TimestampFilters =
            [
                new TimestampFilter()
                {
                    Column = nameof(WorkflowInstance.FinishedAt),
                    Operator = TimestampFilterOperator.LessThanOrEqual,
                    Timestamp = threshold
                }
            ],
            WorkflowStatus = WorkflowStatus.Finished
        };
    });
});
```
在此示例中，我们使用Elsa提供的
`ISystemClock`
要访问当前时间并筛选完成时间超过一小时前的工作流实例。由于过滤器在每次执行时都会被重新创建，
`SweepInterval`
我们可以使用
`clock.UtcNow`
动态计算阈值。

## 扩展功能 <a href="#extending" id="extending"></a>

留存模块支持轻松扩展，既可添加新类型的策略，也能将更多实体纳入现有策略范围。

### 扩展实体 <a href="#extra-entities" id="extra-entities"></a>

假设您有自定义
`WorkflowInstanceData`
每个工作流实例创建时也会生成需要被移除的实体。

#### **实体收集器**

首先，定义一个
`IRelatedEntityCollector<TEntity>`
给定一组工作流实例，返回相关的
`WorkflowInstanceData`
记录。
```csharp
public class WorkflowInstanceDataRecordCollector(WorkflowInstanceDataDbContext store) : IRelatedEntityCollector<WorkflowInstanceData>
{
    public async IAsyncEnumerable<ICollection<WorkflowInstanceData>> GetRelatedEntities(ICollection<WorkflowInstance> workflowInstances)
    {
        // TODO: Get WorkflowInstanceData for the given workflowInstances
    }
}
```
#### **清理策略**

接下来，为您希望支持的每个策略定义清理策略。在本示例中，我们将实现一个删除策略
`WorkflowInstanceData`
记录。
```csharp
public class DeleteWorkflowInstanceDataRecordStrategy(WorkflowInstanceDataDbContext store, ILogger<DeleteWorkflowInstanceDataRecordStrategy> logger) : IDeletionCleanupStrategy<WorkflowInstanceData>
{
    public async Task Cleanup(ICollection<WorkflowInstanceData> collection)
    {
        // TODO: Delete WorkflowInstanceData
    }
}
```
#### **注册依赖项**

最后，请注册
`DeleteWorkflowInstanceDataRecordStrategy`
和
`WorkflowInstanceDataRecordCollector`
在依赖容器中：
```csharp
Services.AddScoped<IDeletionCleanupStrategy<WorkflowInstanceData>, DeleteWorkflowInstanceDataRecordStrategy>();
Services.AddScoped<IRelatedEntityCollector<WorkflowInstanceData>, WorkflowInstanceDataRecordCollector>();
```
### 不同的清理策略 <a href="#different-cleanup-strategies" id="different-cleanup-strategies"></a>

扩展保留功能的另一种方式是采用不同的清理策略。例如，您可以将工作流实例归档至不同的存储提供商。

#### **定义标记接口**

首先，为归档清理策略创建一个标记接口：
```csharp
public interface IArchivingStrategy<TEntity> : ICleanupStrategy<TEntity>
{
}
```
#### **定义策略**

接下来，定义一个策略
```csharp
/// <summary>
/// A policy that archives the workflow instance and its related entities.
/// </summary>
public class ArchivingRetentionPolicy(string name, Func<IServiceProvider, RetentionWorkflowInstanceFilter> filter) : IRetentionPolicy
{
    public string Name { get; } = name;
    public Func<IServiceProvider, RetentionWorkflowInstanceFilter> FilterFactory { get; } = filter;

    public Type CleanupStrategy => typeof(IArchivingStrategy<>);
}
```
**注意：** 在
`CleanupStrategy`
在属性中，我们指定了标记接口（
`IArchivingStrategy`
这使保留模块能够扫描所有实现
`IArchivingStrategy`
当执行
`ArchivingRetentionPolicy`
#### **实施策略**

接下来，实施该
`IArchivingStrategy`
对于每个需要归档的实体，其实现方式类似于
`CleanupStrategy`
在额外实体的示例中，您无需删除实体，而是可以将它们迁移到不同的存储提供商。

在实施新策略时，请确保提供
`ICleanupStrategy<TEntity>`
对于以下实体：

*
`ActivityExecutionRecord`
*
`StoredBookmark`
*
`WorkflowExecutionLogRecord`
*
`WorkflowInstance`


用心翻译，只为分享。您的打赏将使开源文档的维护更具可持续性。
<img src="../.gitbook/assets/skm.jpg" alt="">
