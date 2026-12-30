---
title: Docker：构建 Caddy 容器
createTime: 2026/12/20 12:02:03
permalink: /docker/l9wmyi8s/
tags:
  - docker容器构建
  - caddy

---



在线上使用 caddy 来反向代理，好处就先不说了， 先直接说部署步骤。

下面是 caddy 目录的所有文件

```
$ tree -L 4
.
├── compose.yaml
├── config
│   ├── Caddyfile
│   └── sites.d
│       ├── cognition-gateway.caddy
│       └── supermew.caddy
├── Dockerfile
└── README.md
```

我们先一个文件文件来看

compose.yaml

```
ubuntu@VM-0-8-ubuntu:~/caddy$ cat compose.yaml 
name: shared

services:
  caddy:
    build: .
    network_mode: host
    restart: unless-stopped
    environment:
      COGNITION_GATEWAY_HOST: ${COGNITION_GATEWAY_HOST:?Set the Gateway public hostname}
    volumes:
      - ./config:/etc/caddy:ro
      - caddy_data:/data
      - caddy_config:/config

volumes:
  caddy_data:
  caddy_config:
```

config/Caddyfile

```
ubuntu@VM-0-8-ubuntu:~/caddy$ cat config/Caddyfile 
{
        admin 127.0.0.1:2019
}
import sites.d/*.caddy
```

Dockerfile

```
ubuntu@VM-0-8-ubuntu:~/caddy$ cat Dockerfile       
FROM caddy:2.11.9-alpine
```

