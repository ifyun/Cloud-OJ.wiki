## 搭建数据库和消息队列

安装 RabbitMQ 和 MySQL，使用 `db/init/init-database.sql` 文件建库建表。

## 构建前端和服务

- 安装构建环境：Maven(3.6.x)、jdk(1.8+)、Node.js(v14+)
- 执行 `build.sh`，运行成功后产物在 `build` 目录中。

> Windows 系统可以使用 Git Bash 执行 `build.sh` 脚本

## 配置&部署

### 部署服务

在部署服务的主机上安装 JDK 1.8，按以下步骤设置配置文件：

1. 设置数据目录（file-service、core-service、 judge-service）：

    ```yaml
    project:
      file-dir: <测试数据和其他文件的存放目录>
      code-dir: <临时存放代码和可执行文件的目录>   # 此项在 judge-service 的配置文件中
    ```

    > 若需要部署多个节点，请使用 NFS 存储文件，并在每个节点上挂载

2. 设置数据库（core-service、judge-service、gateway）：

    ```yaml
    spring:
    ...
    # 数据库
    datasource:
      url: jdbc:mysql://127.0.0.1:3306/cloud_oj?serverTimezone=Asia/Shanghai
      username: root
      password: root
      ...
    ```

3. 设置消息队列（judge-service）：

    ```yaml
    spring:
    ...
      rabbitmq:
        host: 127.0.0.1
        port: 5672
        username: admin
        password: admin
    ```

4. 指定判题镜像（judge-service）：

    ```yaml
    project:
      runner-image: registry.cn-hangzhou.aliyuncs.com/cloud_oj/judge-runner
    ```

    judge-service 所在主机需要安装 Docker。

    > 不推荐在 Windows 系统中部署 judge-service。

5. 设置注册中心（每个服务）：

    ```yaml
    eureka:
      instance:
        prefer-ip-address: true
        instance-id: ${spring.cloud.client.ip-address}:${server.port}
      client:
        service-url:
        # 指定注册中心 IP 和端口
        defaultZone: http://127.0.0.1:8761/eureka/
    ```

    如果有多个网卡，`instance-id` 可以直接填写 IP + 端口 。

### 部署前端

使用 Nginx 部署前端，设置 gateway 服务的反向代理：

```nginx
server {
  ...
 
  location / {
    root   ${WEB_DIR};
    index  index.html index.htm;
    try_files $uri $uri/ /index.html;
  }

  location /api/ {
    # gateway 反向代理
    proxy_pass http://${API_HOST};
  }
   
  ...
}
```

- `${WEB_DIR}` 替换为前端的目录
- `${API_HOST}` 替换为 gateway 服务的 IP + 端口。
