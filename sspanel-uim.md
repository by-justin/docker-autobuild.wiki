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
  -e SSPANEL_APPNAME="SSPanel-UIM" \
  -e SSPANEL_DEBUG="0" `#optional`\
  -e DB_HOST="db" \
  -e DB_PORT="3306" \
  -e DB_DATABASE="sspanel" `#optional`\
  -e DB_USERNAME="root" `#optional`\
  -e DB_PASSWORD="DB_PASSWORD" \
  -d ghcr.io/justin-himself/sspanel-uim:latest
```




