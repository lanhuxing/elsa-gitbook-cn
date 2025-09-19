# 设计器

## 开始之前 <a href="#before-you-start" id="before-you-start"></a>

本指南需要准备以下内容：

* 一个 [Elsa 服务端](https://elsa-workflows.github.io/elsa-documentation/elsa-server.html?section=Designer)项目
* 一个 [Elsa Studio](https://elsa-workflows.github.io/elsa-documentation/docker.html?section=Designer#elsa-studio) 实例
```bash
    docker pull elsaworkflows/elsa-studio-v3:latest
    docker run -t -i -e ASPNETCORE_ENVIRONMENT='Development' -e HTTP_PORTS=8080 -e ELSASERVER__URL=https://localhost:5001/elsa/api -p 14000:8080 elsaworkflows/elsa-studio-v3:latest
```
{% hint style="info" %}
**端口号**

启动 Elsa Studio 时，请确保为其提供正确的 Elsa Server 应用程序 URL。

例如，若 Elsa Server 运行在 https://localhost:5001，则 Docker 命令应如下所示：
`docker run -t -i -e ASPNETCORE_ENVIRONMENT='Development' -e HTTP_PORTS=8080 -e ELSASERVER__URL=https://localhost:5001/elsa/api -p 14000:8080 elsaworkflows/elsa-studio-v3:latest`
{% endhint %}

请在准备就绪后返回此处。

## 工作流概览 <a href="#workflow-overview" id="workflow-overview"></a>

我们将定义一个名为
`GetUser`
该工作流旨在处理入站HTTP请求，通过从后端API获取指定用户ID对应的用户信息，并以JSON格式将数据写回客户端。

我们将使用[reqres.in](https://reqres.in/)作为后端API，该服务通过真实HTTP响应返回模拟数据。

工作流将解析入站HTTP请求，从路由参数中提取目标用户ID，并使用该值向reqres发起API调用。

以下是一个可立即在浏览器中尝试的HTTP请求示例：[https://reqres.in/api/users/2](https://reqres.in/api/users/2)

响应内容应类似于：
```json
{
    "data": {
        "id": 2,
        "email": "janet.weaver@reqres.in",
        "first_name": "Janet",
        "last_name": "Weaver",
        "avatar": "https://reqres.in/img/faces/2-image.jpg"
    },
    "support": {
        "url": "https://reqres.in/#support-heading",
        "text": "To keep ReqRes free, contributions towards server costs are appreciated!"
    }
}
```
我们的工作流本质上将作为一个代理，位于 reqres API 前端，并返回部分响应内容。

## 设计工作流 <a href="#create-workflow-using-designer" id="create-workflow-using-designer"></a>

请按照以下步骤使用 Elsa Studio 创建工作流。

{% stepper %}
{% step %}
#### 创建获取用户工作流

新建一个名为"获取用户"的工作流
{% endstep %}

{% step %}
#### 添加活动组件

在设计界面添加并连接以下活动组件：

* HTTP 端点
* 设置变量
* HTTP 请求（流程）
* HTTP 响应（200 OK）
* HTTP 响应（404 未找到）
{% endstep %}

{% step %}
#### 创建变量

创建以下变量：

| 变量名    | 类型             | 存储位置        |
| --------- | ---------------- | ----------------- |
| RouteData | 对象字典         | 工作流实例        |
| UserId    | 字符串           | 工作流实例        |
| User      | 对象             | 工作流实例        |
{% endstep %}

{% step %}
#### 配置活动组件

按如下方式配置活动组件：

**HTTP 端点**

{% tabs %}
{% tab title="输入" %}
| 属性              | 值                | 语法    |
| ----------------- | ---------------- | ------- |
| 路径              |
`users/{userid}`
| 默认值 |
| 支持的方法 |
`Get`
| 默认值 |
{% endtab %}

{% tab title="输出" %}
| 属性       | 值        |
| ---------- | --------- |
| 路由数据   | RouteData |
{% endtab %}

{% tab title="通用" %}
| 属性           | 值      |
| -------------- | ------- |
| 触发工作流     | 已勾选  |
{% endtab %}
{% endtabs %}

**设置变量**

{% tabs %}
{% tab title="输入" %}
<table><thead><tr><th width="132">属性</th><th width="423">值</th><th>语法</th></tr></thead><tbody><tr><td>变量</td><td><code>UserId</code></td><td>默认值</td></tr><tr><td>值</td><td><code>return Variables.RouteData["userid"];</code></td><td>C#</td></tr></tbody></table>
{% endtab %}
{% endtabs %}

**HTTP请求（流程）**

{% tabs %}
{% tab title="输入" %}
<table><thead><tr><th width="100">属性</th><th width="458">值</th><th width="100">语法</th></tr></thead><tbody><tr><td>预期状态码</td><td><code>200, 404</code></td><td>默认值</td></tr><tr><td>URL</td><td><code>return $"https://reqres.in/api/users/{Variables.UserId}";</code></td><td>C#</td></tr><tr><td>方法</td><td><code>GET</code></td><td>默认值</td></tr></tbody></table>
{% endtab %}

{% tab title="输出" %}
| 属性         | 值  |
| ------------ | --- |
| 解析后的内容 |
`User`
{% endtab %}
{% endtabs %}

**HTTP 响应 (200)**

{% tabs %}
{% tab title="输入" %}
| 属性        | 值                   | 语法       |
| ----------- | --------------------- | ---------- |
| 状态码      |
`OK`
| 默认值    |
| 内容        |
`variables.User.data`
{% tabs %}
{% tab title="JavaScript" %}
{% endtab %}
{% endtabs %}

**HTTP 响应 (404)**

{% tabs %}
{% tab title="输入" %}
| 属性        | 值               | 语法    |
| ----------- | ---------------- | ------- |
| 状态码      |
`NotFound`
| 默认值 |
| 内容        |
`User not found`
{% 步骤结束 %}

{% 步骤 %}
#### 连接活动节点

将每个活动节点与下一个相连接。请确保正确连接所有
`200`
和
`404`
将HTTP请求（流程）活动的结果传递给相应的HTTP响应活动。
{% endstep %}

{% step %}
#### 发布

发布工作流。
{% endstep %}
{% endstepper %}

最终结果应如下图所示：

<figure><img src="../../.gitbook/assets/workflow.png" alt=""><figcaption></figcaption></figure>

## 运行工作流

由于该工作流使用了HTTP端点活动，当我们向/api/workflows/users/{userId}路径发送HTTP请求时，它将触发。

尝试访问 [http://localhost:13000/api/workflows/users/2](http://localhost:13000/api/workflows/users/2) 进行测试。

响应应类似于以下内容：
```json
{
    "id": 2,
    "email": "janet.weaver@reqres.in",
    "first_name": "Janet",
    "last_name": "Weaver",
    "avatar": "https://reqres.in/img/faces/2-image.jpg"
}
```
## 总结﻿

在本指南中，我们学习了如何使用 Elsa Studio 设计工作流。

我们利用了
`HttpEndpoint`
活动并将其用作启动工作流的触发器。

该工作流能够读取路由参数并将其存储到变量中，随后我们将其作为输入参数向reqres API发送调用请求，从而获取指定用户信息。

我们还学习了如何处理reqres API返回的不同响应状态：200 OK（成功）及404 Not Found（未找到）。

本指南中创建的工作流可在[此处](https://raw.githubusercontent.com/elsa-workflows/elsa-guides/main/src/guides/http-workflows/Workflows/get-user.json)查看。

用心翻译，只为分享。您的打赏将使开源文档的维护更具可持续性。
<img src="../../.gitbook/assets/skm.jpg" alt="">
