# 认证机制

## 配置 Elsa HTTP API 的认证方式

### 概述

本节详细说明如何为 Elsa HTTP API 配置不同的认证模式。

## 认证模式

### 无认证模式

必要时可禁用认证功能。

在承载该 API 的应用程序中，必须禁用以下安全要求：
`Program.cs`
正在使用
```
Elsa.EndpointSecurityOptions.DisableSecurity();
```
允许匿名请求。

此外，在使用 Elsa.Studio 时，请添加以下内容至
`Program.cs`
您好！
```
builder.Services.AddShell(x => x.DisableAuthorization = true);
```
### 使用 Elsa 身份认证系统

利用 Elsa 内置的身份认证系统进行身份验证。

### 使用 OIDC（OpenID Connect）

* **功能描述**：通过集成 OIDC 提供商实现身份认证。
* **配置步骤**：
    * 在 OIDC 提供商处注册您的应用程序。
    * 获取客户端 ID 和密钥。
    * 使用 OIDC 提供商提供的信息更新 API 配置。
    * 确保正确设置重定向 URI。

### 总结

根据安全需求选择合适的身份认证模式，并按照上述步骤完成配置。
* 安装与配置
`Elsa.Identity`
包。
* 更新API配置以启用
`Elsa.Identity`
* 设置用户角色与权限。
* 将认证模式设置为
`None`
在配置文件中。

用心翻译，只为分享。您的打赏将使开源文档的维护更具可持续性。
<img src="../.gitbook/assets/skm.jpg" alt="">
