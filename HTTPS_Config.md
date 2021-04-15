## Docker 单机部署配置方法

将含有 SSL 证书和 Key 的目录挂载到容器的 `/ssl` 目录下，修改`docker-compose.yml` 文件的 `web` 部分：

```yaml
web:
  ...
  ports: 
    - "80:80"
    - "443:443"
  volumes:
    - "宿主机SSL证书目录:/ssl"
  environment:
    ...
    ENABLE_HTTPS: "true"
    EXTERNAL_URL: "Domain or IP"    # 用于 http 自动转 https，填写 IP 或域名
    SSL_CERT: "example.pem"         # SSL 证书文件名，pem 或 crt 文件
    SSL_KEY: "example.key"          # SSL Key 文件名
```

> 提示：EXTERNAL_URL 若不设置，那么必须手动加上 https:// 才能打开网站。

## Docker Swarm 部署配置方法

使用 Docker Swarm 部署需要使用 `docker configs`，修改 `docker-stack.yml` 文件，在 `configs` 部署增加以下内容：

```yaml
configs:
  ssl_cert:
    file: .pem 或 .crt 文件的路径
  ssl_key:
    file: .key 文件的路径
```


修改 `web` 部分，增加 `configs`，其它部分与单机部署相同：

```yaml
web:
  ...
  configs:
    - source: ssl_cert
      target: /ssl/example.pem
    - source: ssl_key
      target: /ssl/example.key
  environment:
    ...
    SSL_CERT: "example.pem"
    SSL_KEY: "example.key"
```

## 手动部署配置方法

```nginx
  server {
    listen  80;
    listen  [::]:80;

    server_name ${EXTERNAL_URL};
    return  308 https://${EXTERNAL_URL}$request_uri;
  }

  server {
    listen  443 ssl;
    listen  [::]:443 ssl;

    ssl_certificate ${SSL_CERT};
    ssl_certificate_key ${SSL_KEY};
    ssl_session_timeout 240m;

    access_log  /var/log/nginx/access.log  main;

    server_name ${EXTERNAL_URL};

    location / {
      root   ${WEB_DIR};
      index  index.html index.htm;
      try_files $uri $uri/ /index.html;
    }

    location /api/ {
      proxy_pass http://${API_HOST};
  }

  ...
}
```

- `${EXTERNAL_URL}` 替换为域名或 IP
- `${SSL_CERT}` 替换为 .cert 文件路径
- `${SSL_KEY}` 替换为 .key 文件路径
- `${WEB_DIR}` 替换为前端的目录
- `${API_HOST}` 替换为 gateway 服务的 IP + 端口