---
description: >-
  本指南演示如何使用 Docker Compose 设置 Elsa Server 和 Studio，使您能够通过单个 Docker 镜像运行这两个组件。
---
# Elsa Server + Studio - 单镜像部署

### Docker Compose 配置﻿ <a href="#docker-compose-configuration" id="docker-compose-configuration"></a>

以下是一个用于搭建 Elsa Server + Studio 应用程序的 Docker Compose 配置示例：
```yaml
services:

    # Elsa Studio and Server from a single image.
    elsa-server-and-studio:
        image: elsaworkflows/elsa-server-and-studio-v3-5-0:latest
        pull_policy: always
        environment:
            ASPNETCORE_ENVIRONMENT: Development
            HTTP_PORTS: 8080
            HTTP__BASEURL: http://localhost:14000
        ports:
            - "14000:8080"
```
### 设置步骤﻿ <a href="#steps-to-set-up" id="steps-to-set-up"></a>

* 创建一个
`docker-compose.yml`
在您的项目目录中创建包含上述配置的 `docker-compose.yml` 文件。
* 确保您的机器已安装 Docker 和 Docker Compose。安装指南请参阅[先决条件文档](https://elsa-workflows.github.io/elsa-documentation/prerequisites.html#docker)。
* 在包含该文件的目录中打开终端，
`docker-compose.yml`
文件。
*   运行以下命令以启动容器：
```bash
    docker-compose up
```
### 访问 Elsa﻿ <a href="#accessing-elsa" id="accessing-elsa"></a>

容器运行后，您可以通过浏览器访问 Elsa Studio，地址为：[http://localhost:14000](http://localhost:14000/)。

使用默认管理员凭据登录。
```
username: admin
password: password
```


用心翻译，只为分享。您的打赏将使开源文档的维护更具可持续性。
<img src="../../../.gitbook/assets/skm.jpg" alt="">
