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

Build on official [SSPanel-UIM](https://github.com/Anankke/SSPanel-Uim), modified the dockerfile to let it run on multiple architectures.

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
  -v PATH/TO/YOUR/CONFIG/.config.php:/var/www/config/.config.php \
  -d ghcr.io/justin-himself/sspanel-uim:latest
```




