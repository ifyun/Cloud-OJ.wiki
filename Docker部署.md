## 准备

1. 准备 Linux 系统（推荐使用 Ubuntu Server）
1. 安装 docker、docker-compose

为了避免出现问题，请确保：

- **使用最新版的 [docker-compose](https://github.com/docker/compose/releases/)**
- **使用 18.06.0+ 版本的 Docker Engine**

2.下载编排文件:

```bash
git clone https://github.com/imcloudfloating/Cloud-OJ-Deploy.git
```

目录结构：

```bash
│  cloud-oj.sh          # 部署脚本
│  docker-compose.yml   # 单机部署的编排文件
│  docker-stack.yml     # 集群(Swarm)部署的编排文件
│  LICENSE
│  README.md
│
└─mysql
    ├─config
    │      my.cnf       # MySQL 配置文件
    │
    └─sql
           init_cloud_oj.sql   # 数据库初始化脚本
```

## Docker 部署

部署前请将 `./mysql/config/my.cnf` 的权限设置为 644。

### 设置环境变量

以下是编排文件中的环境变量：

| Environment Name    | 说明
| :------------------ | :-------------------------------------------------
| JAVA_OPTS           | JVM 参数，例如设置堆内存大小
| EUREKA_SERVER       | 注册中心，填写注册中心的服务名
| MYSQL_URL           | 数据库的 URL
| MYSQL_USER          | 用于连接数据库的用户
| MYSQL_ROOT_PASSWORD | MySQL root 用户的密码
| MYSQL_PASSWORD      | 数据库的密码
| DB_POOL_SIZE        | 数据库连接池大小
| RABBIT_URL          | RabbitMQ 的 IP
| RABBIT_PORT         | RabbitMQ 的 端口
| RABBIT_USER         | RabbitMQ 的用户名
| RABBIT_PASSWORD     | RabbitMQ 的密码
| JUDGE_POOL_SIZE     | 判题线程池大小（默认值：4）
| COMMIT_QUEUE_LENGTH | 提交队列大小（默认值：4000，仅在第一次创建队列时生效）
| TOKEN_VALID_TIME    | JWT Token 有效时间（单位：小时）

部分环境变量可以保持默认，连接池和线程池可根据 CPU 核心数配置，另外请**务必修改 MySQL 和 RabbitMQ 的密码**。

### 单机部署

一条命令即可：

```bash
./cloud-oj.sh --deploy-single
```

> 提示：单机部署的模式下，也可以进行扩展，只要将扩展的服务连接到注册中心即可。

### 集群部署

#### 准备

1. 搭建 Swarm 集群
2. 搭建 NFS，修改编排文件（docker-stack.yml）：
   
    ```yaml
   volumes:
      ...
      oj-files:
         driver_opts:
         type: "nfs"
         o: "addr=192.168.1.111,rw"    # 改为你自己的 NFS 地址
         device: ":/cloud-oj"          # 改为你自己的 NFS 目录名称
   ```
   > 若以上配置变更，必须删除卷重新部署才会生效。

#### 设置服务的节点和数量

对于 MySQL 和 RabbitMQ，务必指定节点（ `node.hostname` 或者 `node.role`）以避免重新部署时节点发生改变出现数据消失的现象，默认设置为在管理节点部署。

```yaml
deploy:
  replicas: 2                 # 实例数量
  placement:
    constraints:
      - node.role == worker   # 指定部署节点
```

> 也可以使用 `node.hostname` 或者 `node.labels.role` 来更精确指定，具体可参考[官方文档](https://docs.docker.com/compose/compose-file/#placement)。

部署：

```bash
./cloud-oj.sh --deploy
```

### 容器端口

| Service         | Port
| :---------------| :------------
| registry        | 8761
| gateway         | 8080
| monitor         | 5000
| file_service    | 8000
| core_service    | 8001
| judge_service   | 8002
| web             | 80
| mysql           | 3306
| rabbitmq        | 5762, 15672
