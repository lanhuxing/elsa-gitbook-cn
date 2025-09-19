# 持久化数据库

本主题将指导您通过 Docker Compose 配置使用 PostgreSQL 数据库的 Elsa Server 和 Studio。虽然以 PostgreSQL 为例，但系统同样支持其他数据库引擎（包括 MySQL 和 SQL Server）。

### Docker Compose 配置﻿ <a href="#docker-compose-setup" id="docker-compose-setup"></a>

以下是用于配置 Elsa 与 PostgreSQL 的 Docker Compose 文件：
```yaml
services:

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

    elsa-server-and-studio:
        image: elsaworkflows/elsa-server-and-studio-v3-5-0:latest
        pull_policy: always
        environment:
            ASPNETCORE_ENVIRONMENT: Development
            HTTP_PORTS: 8080
            HTTP__BASEURL: http://localhost:14000
            DATABASEPROVIDER: PostgreSql
            CONNECTIONSTRINGS__POSTGRESQL: Server=postgres;Username=elsa;Database=elsa;Port=5432;Password=elsa;SSLMode=Prefer;MaxPoolSize=2000;Timeout=60
        ports:
            - "14000:8080"
        depends_on:
            - postgres

volumes:
    postgres-data:
```
### 配置详情﻿ <a href="#configuration-details" id="configuration-details"></a>

Docker Compose 文件定义了两个服务：

* PostgreSQL 服务：一个配置了以下设置的 PostgreSQL 数据库容器：
  * 用户：
`elsa`
* 密码：
`elsa`
* 数据库：
`elsa`
* 最大连接数：
`2000`
* Elsa Server + Studio：一个运行Elsa Server和Studio的容器，配置为使用PostgreSQL作为数据库提供程序。
  * 环境变量：定义了
`DATABASEPROVIDER`
作为
`PostgreSql`
以及PostgreSQL连接字符串
`CONNECTIONSTRINGS__POSTGRESQL`
.
  * 端口：映射端口
`14000`
在主机上
`8080`
在容器中。

### 支持的数据库提供程序﻿ <a href="#supported-db-providers" id="supported-db-providers"></a>

Elsa 支持多种数据库提供程序，可通过配置使用
`DATABASEPROVIDER`
环境变量：

*
`SqlServer`
*
`Sqlite`
（默认）
`MySql`
*
`PostgreSql`
在此配置中，
`PostgreSql`
使用 作为数据库提供程序。

### 运行服务﻿ <a href="#running-services" id="running-services"></a>

要运行 Docker Compose 文件中定义的服务，请使用以下命令：
```bash
docker-compose up
```
服务启动后，您可以通过访问 [http://localhost:14000](http://localhost:14000/) 来使用 Elsa Studio。

用心翻译，只为分享。您的打赏将使开源文档的维护更具可持续性。
<img src="../../../.gitbook/assets/skm.jpg" alt="">
