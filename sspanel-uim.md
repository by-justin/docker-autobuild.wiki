<img src="https://cdn.jsdelivr.net/npm/skx@0.1.3/img/uim-logo-round.png" alt="logo" width="130" height="130" align="left" />

<h1>SSPanel UIM</h1>

> Across the Great Wall we can reach every corner in the world

<br/>

![](https://img.shields.io/badge/ARCH-x86-9cf) 
![](https://img.shields.io/badge/ARCH-x86_64-red) 
![](https://img.shields.io/badge/ARCH-ARM_64-ff69b4) 
![](https://img.shields.io/badge/ARCH-ARM_v7-yellow) 
![](https://img.shields.io/badge/ARCH-ARM_v6-green) 
![](https://img.shields.io/badge/ARCH-PowerPC_64_le-blueviolet) 
![](https://img.shields.io/badge/ARCH-IBM_Z-blue) 

### Description

构建自 [SSPanel-UIM](https://github.com/Anankke/SSPanel-Uim), 添加了以下功能:
  - 多架构支持
  - 通过 Docker 环境变量来控制基础设置
  - 自动初始化数据库


### Usage


```bash
docker pull ghcr.io/justin-himself/sspanel-uim:latest
```

```bash
docker run \
  --name sspanel-uim \
  --restart always \
  --net=sspanel `#optional`\
  -p 80:80 \
  -v PATH/TO/WEBSITE:/var/www/html \
  -e SSPANEL_KEY="PANEL_KEY"\
  -e SSPANEL_BASEURL="https://www.example.com" \
  -e SSPANEL_MUKEY="PANEL_MUKEY" \
  -e SSPANEL_APPNAME="SSPanel-UIM"  \
  -e SSPANEL_DEBUG="0" `#optional`\
  -e DB_HOST="db" \
  -e DB_PORT="3306" \
  -e DB_DATABASE="sspanel" \
  -e DB_USERNAME="root" `\
  -e DB_PASSWORD="DB_PASSWORD" \
  -d ghcr.io/justin-himself/sspanel-uim:latest
```

### Parameters

| **Parameter**                                  | **Function**                                                 |
| ---------------------------------------------- | ------------------------------------------------------------ |
| `--net=sspanel`                                | 可选, 建议将 SSPanel 和 MariaDB 放在同一网段以便相互通讯     |
| `-p 80:80`                                     | 开放 80 网页端口接受外来连接                                 |
| `-v PATH/TO/WEBSITE:/var/www/html`             | SSPanel 主程序以及静态资源将被放置在这个目录                 |
| `-e SSPANEL_KEY="PANEL_KEY"`                   | 修改此字符串到一随机数值以保证网站安全                       |
| `-e SSPANEL_BASEURL="https://www.example.com"` | 用于外部访问的网站域名                                       |
| `-e SSPANEL_MUKEY="PANEL_MUKEY"`               | 用于校验魔改后端请求，可以随意修改，但请保持前后端一致，否则节点不能工作 |
| `-e SSPANEL_APPNAME="SSPanel-UIM"`             | 站点名称, 默认为 `SSPanel-UIM`                               |
| `-e SSPANEL_DEBUG="0"`                         | 可选, 默认为 0<br />生产环境请保持为 0                       |
| `-e DB_HOST="db"`                              | 数据库地址                                                   |
| `-e DB_PORT="3306"`                            | 数据库端口, 默认为 `3306`                                    |
| `-e DB_DATABASE="sspanel" `                    | 数据库名称, 默认为 `sspanel`<br />建议修改以保证安全         |
| `-e DB_USERNAME="root"`                        | 数据库用户名, 默认为 `root`                                  |
| `-e DB_PASSWORD="DB_PASSWORD"`                 | 数据库密码       








