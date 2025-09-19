# 引言

## 多租户层级

Elsa 支持在共享数据库内实现多租户架构，同时也支持为每个租户配置独立数据库。

### 共享数据库模式

每个实体均包含一个
`TenantId`
这一属性将它们与特定租户关联起来。这种设置使得数据库能够容纳多个租户及其相关信息，例如工作流以及任何其他派生自（前文提及的基类）的实体。
`Entity`
基类。

### 独立数据库

为确保实现严格的租户隔离，每个连接数据库的模块均可配置为在运行时确定正确的连接字符串。该功能通过工厂委托实现，该委托利用
`IServiceProvider`
要通过以下方式识别当前租户：
`ITenantAccessor`
服务。

## 租户

一个_租户_由
`Tenant`
类：
```csharp
public class Tenant : Entity
{
   public string Name { get; set; }
   public IConfiguration Configuration { get; set; }
}
```
租户拥有名称和配置对象。该配置支持租户特定设置，如连接字符串和主机名。

## 租户解析管道

_租户解析管道_是一组用于从应用程序上下文中识别当前租户的组件。在ASP.NET Core应用中，这些组件通常会检查当前的HTTP请求。例如，
`HostTenantResolver`
它会检查请求的主机，如果发现该主机关联了租户，则选择该租户作为当前租户。

以下包提供了以下解析器：

* Elsa.Identity
  *
`ClaimsTenantResolver`
*
`CurrentUserTenantResolver`
* Elsa.Tenants.AspNetCore
  *
`HeaderTenantResolver`
*
`HostTenantResolver`
*
`RoutePrefixTenantResolver`
## 租户提供程序

_租户提供程序_是一项服务，用于列出应用程序中注册的所有租户。Elsa 提供以下内置实现：

*
`DefaultTenantsProvider`
* 生成一个代表单租户设置中唯一租户的单一租户实例。此为默认提供程序。
`ConfigurationTenantsProvider`
* 从以下来源生成租户
`TenantsOptions`
选项类，可从例如 _appsettings.json_ 进行配置。
`StoreTenantsProvider`
* 该
`ITenantStore`
该服务通过EF Core和MongoDB选项管理租户，支持对租户进行数据库存储、添加、更新和移除操作。

用心翻译，只为分享。您的打赏将使开源文档的维护更具可持续性。
<img src="../.gitbook/assets/skm.jpg" alt="">
