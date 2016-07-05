# 配置镜像源

设置环境变量 `HOMEBREW_BOTTLE_DOMAIN` 即可使用本镜像源加速下载 Homebrew 资源。

## bash

在 `~/.bashrc` 中加入

```sh
export HOMEBREW_BOTTLE_DOMAIN=http://7xkcej.dl1.z0.glb.clouddn.com
```

## fish

在 `~/.config/fish/config.fish` 中加入

```
set -x HOMEBREW_BOTTLE_DOMAIN http://7xkcej.dl1.z0.glb.clouddn.com
```


# 说明

1. 本镜像源使用七牛云存储来加速
1. 本镜像源只镜像了 Homebrew 托管在 Bintray 上的二进制预编译包，所以只对这些二进制包有加速功能（Homebrew 大部分情况下使用该渠道下载安装软件）。
