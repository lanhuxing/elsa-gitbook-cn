# 变更方案

变更方案代表可应用于单个工作流实例或一组工作流实例的变更集合。

### 创建变更方案 <a href="#creating-alteration-plans" id="creating-alteration-plans"></a>

要创建变更方案，请新建一个
`NewAlterationPlan`
类。例如：
```csharp
var plan = new NewAlterationPlan
{
    Alterations = new List<IAlteration>
    {
        new ModifyVariable("MyVariable", "MyValue")
    },
    WorkflowInstanceIds = new[] { "26cf02e60d4a4be7b99a8588b7ac3bb9" } 
};
```
### 提交变更方案 <a href="#submitting-alteration-plans" id="submitting-alteration-plans"></a>

如需提交变更方案，请使用
`IAlterationPlanScheduler`
服务。例如：
```csharp
var scheduler = serviceProvider.GetRequiredService<IAlterationPlanScheduler>();
var planId = await scheduler.SubmitAsync(plan, cancellationToken);
```
当一个计划被提交时，会为每个工作流实例创建一个**变更作业**，每个变更都将应用于这些实例。

变更计划会在后台异步执行。要监控变更计划的执行情况，请使用
`IAlterationPlanStore`
服务。例如：
```csharp
var store = serviceProvider.GetRequiredService<IAlterationPlanStore>();
var plan = await _alterationPlanStore.FindAsync(new AlterationPlanFilter { Id = planId }, cancellationToken);
```
要获取作为计划一部分创建的变更作业，请使用
`IAlterationJobStore`
服务。例如：
```csharp
var store = serviceProvider.GetRequiredService<IAlterationJobStore>();
var jobs = (await _alterationJobStore.FindManyAsync(new AlterationJobFilter { PlanId = planId }, cancellationToken)).ToList();
```


用心翻译，只为分享。您的打赏将使开源文档的维护更具可持续性。
<img src="../../../.gitbook/assets/skm.jpg" alt="">
