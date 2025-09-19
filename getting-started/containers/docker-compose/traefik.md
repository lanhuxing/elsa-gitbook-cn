# Traefik

本指南将引导您使用 Docker Compose 文件设置和运行 Elsa Server 与 Studio。该配置包含 PostgreSQL 数据库、Traefik 反向代理以及 Elsa 工作流。

### Docker Compose 配置﻿ <a href="#docker-compose-config" id="docker-compose-config"></a>

以下
`docker-compose.yml`
该文件定义了以下服务：

* PostgreSQL 数据库，用于数据持久化存储。
* Elsa Server 和 Studio，配置为使用 PostgreSQL。
* Traefik 反向代理，用于将请求路由至相应服务。
```yaml
services:

    # PostgreSQL database.
    postgres:
        image: postgres:latest
        command: -c 'max_connections=2000'
        environment:
            POSTGRES_USER: elsa
            POSTGRES_PASSWORD: elsa
            POSTGRES_DB: elsa
        volumes:
            - postgres-data:/var/lib/postgresql/data
        ports:
            - "5432:5432"
        networks:
            - elsa-network

    # Elsa Server and Studio behind Traefik and configured with PostgreSQL.
    elsa-server-and-studio:
        image: elsaworkflows/elsa-server-and-studio-v3-5-0:latest
        pull_policy: always
        environment:
            ASPNETCORE_ENVIRONMENT: Development
            HTTP_PORTS: 8080
            HOSTING__BASEURL: http://elsa.localhost:1280
            DATABASEPROVIDER: PostgreSql
            CONNECTIONSTRINGS__POSTGRESQL: Host=postgres;Port=5432;Database=elsa;Username=elsa;Password=elsa
        labels:
            - "traefik.enable=true"
            - "traefik.http.routers.elsa.rule=Host(`elsa.localhost`)"
            - "traefik.http.services.elsa.loadbalancer.server.port=8080"
        networks:
            - elsa-network

    # Traefik reverse proxy.
    traefik:
        image: traefik:2.7.2
        command:
            - "--api.insecure=true" # Enables the Traefik dashboard
            - "--providers.docker=true" # Enables Docker as the configuration source
            - "--entrypoints.web.address=:80" # Sets up the HTTP entry point on port 80
        ports:
            - "1280:80" # Expose HTTP port. Access Elsa Studio at: http://elsa.localhost:1280/
            - "8080:8080" # Expose Traefik dashboard
        volumes:
            - "/var/run/docker.sock:/var/run/docker.sock" # Allows Traefik to communicate with the Docker daemon
        networks:
            - elsa-network
        depends_on:
            - elsa-server-and-studio

networks:
    elsa-network:
        driver: bridge

volumes:
    postgres-data:
```
### 安装说明﻿ <a href="#setup-instructions" id="setup-instructions"></a>

请按以下步骤设置并运行 Docker Compose 配置：

* 确保您的机器已安装 Docker 和 Docker Compose。如有需要，请参阅[先决条件](https://elsa-workflows.github.io/elsa-documentation/prerequisites.html#docker)
* 创建名为
`docker-compose.yml`
*   将提供的配置内容复制并粘贴到该文件中。
*   在包含该文件的目录下运行以下命令：
`docker-compose.yml`
要启动服务，请运行以下文件：
```
    docker-compose up
```
*   编辑您的
`/etc/hosts`
文件（在 Linux/Mac 上）或
`C:\Windows\System32\drivers\etc\hosts`
（在Windows上）包含以下映射条目：
`elsa.localhost`
至
`127.0.0.1`
:

    您好！请问有什么可以帮您的吗？ 😊
```
    127.0.0.1 elsa.localhost
```
* 服务启动后：
  * 访问 [http://elsa.localhost:1280](http://elsa.localhost:1280/) 进入 Elsa Studio。
  * 通过 [http://localhost:8080](http://localhost:8080/) 打开 Traefik 仪表盘。

### 环境配置 <a href="#env-configuration" id="env-configuration"></a>

此 Docker Compose 文件中使用的环境变量和设置：

* PostgreSQL：数据库用户、密码及名称配置为
`elsa`
- Elsa Server与Studio：已配置使用PostgreSQL作为数据库提供程序。
- Traefik：作为反向代理运行，并配置了针对...的路由规则（此处原文不完整）
`elsa.localhost`
### 故障排除 <a href="#troubleshooting" id="troubleshooting"></a>

若遇到问题，请检查以下事项：

* 确保 Docker 和 Docker Compose 已正确安装并运行
* 确认
`/etc/hosts`
文件包含一个条目用于
`elsa.localhost`
映射到
`127.0.0.1`
。
* 使用以下命令检查每个服务的日志：
`docker-compose logs [service-name]`
你好！请问有什么我可以帮助你的吗？

用心翻译，只为分享。您的打赏将使开源文档的维护更具可持续性。
<img src="../../../.gitbook/assets/skm.jpg" alt="">
