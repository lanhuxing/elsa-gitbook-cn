# Docker

Elsa 项目目前提供三种不同的 Docker 镜像：

* [Elsa Server + Studio](https://hub.docker.com/repository/docker/elsaworkflows/elsa-server-and-studio-v3/general)
* [Elsa Server](https://hub.docker.com/repository/docker/elsaworkflows/elsa-server-v3/general)
* [Elsa Studio](https://hub.docker.com/repository/docker/elsaworkflows/elsa-studio-v3/general)

这些镜像让您无需先创建 ASP.NET 应用程序和设置 Elsa 即可快速体验。在尝试运行镜像前，请确保您已在机器上[安装 Docker](https://elsa-workflows.github.io/elsa-documentation/prerequisites.html#docker)。

### Elsa Server + Studio <a href="#elsa-server-and-studio" id="elsa-server-and-studio"></a>

该镜像托管了一个 ASP.NET Core 应用程序，同时作为 Elsa 服务器和 Elsa Studio 应用程序运行。要运行容器，只需在终端中执行以下命令：
```bash
docker pull elsaworkflows/elsa-server-and-studio-v3-5-0:latest
docker run -t -i -e ASPNETCORE_ENVIRONMENT='Development' -e HTTP_PORTS=8080 -e HOSTING__BASEURL=http://localhost:13000 -p 13000:8080 elsaworkflows/elsa-server-and-studio-v3-5-0:latest
```
当容器启动后，请打开网页浏览器并访问 [http://localhost:13000](http://localhost:13000/)。在登录界面中输入以下凭据：
```shell-session
username: admin
password: password
```
### Elsa 服务器 <a href="#elsa-server" id="elsa-server"></a>

此镜像托管了一个作为 Elsa 服务器运行的 ASP.NET Core 应用程序。要运行该容器，只需在终端中执行以下命令：
```bash
docker pull elsaworkflows/elsa-server-v3-5-0:latest
docker run -t -i -e ASPNETCORE_ENVIRONMENT=Development -e HTTP_PORTS=8080 -e HTTP__BASEURL=http://localhost:13000 -p 13000:8080 elsaworkflows/elsa-server-v3-5-0:latest
```
容器启动后，请打开网页浏览器并访问 [http://localhost:13000](http://localhost:13000/)。

若要查看API端点，请访问 [http://localhost:13000/swagger](http://localhost:13000/swagger)。

### Elsa Studio <a href="#elsa-studio" id="elsa-studio"></a>

本镜像托管了一个运行Elsa Studio的ASP.NET Core应用程序。只需在终端执行以下命令即可运行容器：
```bash
docker pull elsaworkflows/elsa-studio-v3-5-0:latest
docker run -t -i -e ASPNETCORE_ENVIRONMENT='Development' -e HTTP_PORTS=8080 -e ELSASERVER__URL=http://localhost:13000/elsa/api -p 14000:8080 elsaworkflows/elsa-studio-v3-5-0:latest
```
{% hint style="warning" %}
**需要 Elsa 服务器**

请注意，Elsa Studio 需要连接到一个现有的 Elsa 服务器实例，其 URL 通过
`ELSASERVER__URL`
传递给容器的环境变量（在端口上）
`13000`
在本示例中）。要快速启动Elsa Server实例，您可以按照前一章节所述运行Elsa Server Docker镜像。
{% endhint %}

当容器启动后，打开网页浏览器并访问 [http://localhost:14000](http://localhost:14000/)。在登录界面输入以下凭证：
```shell-session
username: admin
password: password
```


用心翻译，只为分享。您的打赏将使开源文档的维护更具可持续性。
<img src="../../.gitbook/assets/skm.jpg" alt="">
