---
homepage:
  featured: true
  order: 3
  note: 把每天的行情和自己的操作记在一起。
title: MarketJournal 市场日记搭建
createTime: 2026/12/04 23:00:11
permalink: /self/7ofa14pi/
---



市场日记，主要是自己每天对交易市场的复盘，主要还是 AI 复盘，自己还是接触的少。

还有就是记录自己的交易情况，后面看能不能让 AI 给我分析一下我的操作情况。

项目分为前后端，前后端各自部署，有各自的项目路径、启动命令。

## Market Journal

在 2027的第一天，对 StockReview 进行了重构，这里面也包括部署方式以及 github 仓库位置。

最新的仓库地址：[market-journal](https://github.com/SmartDengC/market-journal)

服务通过 docker compose 提供

```shell
ubuntu@VM-0-8-ubuntu:~/github/market-journal$ docker compose -f compose.yaml ps
NAME                      IMAGE                                                              COMMAND                  SERVICE    CREATED       STATUS                 PORTS
market-journal-api        ccr.ccs.tencentyun.com/smartdengc/market-journal-api:latest        "fastapi run app/mai…"   api        5 hours ago   Up 5 hours (healthy)   8000/tcp
market-journal-frontend   ccr.ccs.tencentyun.com/smartdengc/market-journal-frontend:latest   "/docker-entrypoint.…"   frontend   5 hours ago   Up 5 hours (healthy)   80/tcp, 0.0.0.0:8090->8080/tcp, [::]:8090->8080/tcp
```

使用的镜像是托管在腾讯云的**TCR**个人版，如何操作，详情的话，可以参考仓库的 issue#1， [CI/CD: 改用外部构建并推送 Docker 镜像，避免在服务器上编译前端](https://github.com/SmartDengC/market-journal/issues/1)

为什么会托管到腾讯云的TCR呢？因为服务器的内存太低了， 在服务器上面构建的话需要比较大的内存，满足不了，就换了方式。

后面发布就是需要把代码推送到github，github action 自动构建镜像然后推送到TCR，我只需要从腾讯云的TCR拉取进行。

```shell
cd ~/github/market-journal && git pull \
  && docker compose -f compose.yaml -f compose.tcr.yaml pull \
  && docker compose -f compose.yaml -f compose.tcr.yaml up -d --no-build
```

:::info 

```
▸ 个人版  默认共享实例        运行中        初始化密码
```

按这两步点就行（**不要**点上面的「新建」或「立即新建」）：

1. 先点最右边蓝色的 **「初始化密码」**，设置你的 TCR 登录密码（这就是 GitHub Secret 里的 `TCR_PASSWORD`）。
2. 再点左边蓝色的 **「默认共享实例」** 进去（也可以点左侧菜单 **「命名空间」**）：
   - 新建一个命名空间（记下名字 → 填入 GitHub Variable `TCR_NAMESPACE` 和服务器 [`.env`](#orca-native-chat-file=.env) 的 `TCR_NAMESPACE`）。
   - 新建两个镜像仓库：`market-journal-api`、`market-journal-frontend`（设置为**私有**即可）。
3. 用户名（`TCR_USERNAME`）在「默认共享实例」里的登录指令中会直接给出（一般就是你右上角那个主账号数字 ID）。

配好后把命名空间和密钥填进 GitHub → `Settings` → `Secrets and variables` → `Actions`，然后推送代码就会自动开始构建了。

:::

## 问题

1、网络问题，拉不到 github 的代码：

使用的是 mihomo 作为代理内核，调整订阅链接或者是调整代理节点，参考：

 [Ubuntu 无图形化服务器配置 Mihomo.md](../../blog/backend/linux/Ubuntu 无图形化服务器配置 Mihomo.md) 

