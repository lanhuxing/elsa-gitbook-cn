---
描述: >-
  使用 Docker Compose，您可以快速设置并运行 Elsa Server 和 Elsa Studio。本指南将引导您创建 docker-compose.yml 文件来部署这些服务。
---
# Elsa Server + Studio

### Docker Compose 文件结构 <a href="#compose-file-structure" id="compose-file-structure"></a>

以下是完整的
`docker-compose.yml`
用于部署 Elsa Server 和 Elsa Studio 的最小配置文件：
```yaml
services:

    # Elsa Server.
    elsa-server:
        image: elsaworkflows/elsa-server-v3-5-0:latest
        pull_policy: always
        environment:
            ASPNETCORE_ENVIRONMENT: Development
            HTTP_PORTS: 8080
            HTTP__BASEURL: http://localhost:12000
        ports:
            - "12000:8080"

    # Elsa Studio connected to Elsa Server.
    elsa-studio:
        image: elsaworkflows/elsa-studio-v3-5-0:latest
        pull_policy: always
        environment:
            ASPNETCORE_ENVIRONMENT: Development
            HTTP_PORTS: 8080
            HTTP__BASEURL: http://localhost:13000
            ELSASERVER__URL: http://localhost:12000/elsa/api
        ports:
            - "13000:8080"
        depends_on:
            - elsa-server
```
请将此文件保存为
`docker-compose.yml`
在你的工作目录中。

### 运行 Docker Compose 文件﻿ <a href="#running-compose" id="running-compose"></a>

要启动定义在
`docker-compose.yml`
要在终端中使用以下命令处理文件：
```
docker-compose up
```
该命令将执行以下操作：

* 拉取必要的 Docker 镜像（elsaworkflows/elsa-server-v3-5-0 和 elsaworkflows/elsa-studio-v3-5-0）
* 启动两个服务（Elsa Server 和 Elsa Studio）

服务启动后，可通过以下地址访问：

* Elsa Server：[http://localhost:12000](http://localhost:12000/)
* Elsa Studio：[http://localhost:13000](http://localhost:13000/)

### 服务配置详情 <a href="#service-configuration" id="service-configuration"></a>

以下是 Docker Compose 文件中定义服务的快速概览：

#### Elsa Server <a href="#elsa-server-details" id="elsa-server-details"></a>

Elsa Server 配置运行于
`http://localhost:12000`
关键环境变量包括：

*
`ASPNETCORE_ENVIRONMENT`
: 指定环境（例如，
`Development`
)。
*
`HTTP_PORTS`
: 指定容器内部的 HTTP 端口。
`HTTP__BASEURL`
设置服务器的基础URL。

#### Elsa Studio﻿ <a href="#elsa-studio-details" id="elsa-studio-details"></a>

Elsa Studio 配置为运行于
`http://localhost:13000`
它连接到Elsa服务器，地址为
`http://localhost:12000/elsa/api`
关键环境变量包括：

*
`ASPNETCORE_ENVIRONMENT`
: 指定环境（例如，
`Development`
)。
*
`HTTP_PORTS`
: 指定容器内部的 HTTP 端口。
`HTTP__BASEURL`
设置 Studio 的基础 URL。
`ELSASERVER__URL`
：配置连接的 Elsa 服务器 URL。

{% hint style="info" %}
**网络配置**

请确保 docker-compose.yml 文件中指定的端口（例如，
`12000:8080`
和
`13000:8080`
{% hint %}
确保这些端口在您的系统上未被占用。如果已被占用，请调整端口映射以避免冲突。
{% endhint %}

用心翻译，只为分享。您的打赏将使开源文档的维护更具可持续性。
<img src="../../../.gitbook/assets/skm.jpg" alt="">
