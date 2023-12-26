### 下载安装包

下载以下 `.deb` 文件：

[https://enterprise-trial.obs.cn-east-3.myhuaweicloud.com/naivesystems-analyze-ubuntu20.04/bear_3.0.18-1_amd64.deb](https://enterprise-trial.obs.cn-east-3.myhuaweicloud.com/naivesystems-analyze-ubuntu20.04/bear_3.0.18-1_amd64.deb)

[https://enterprise-trial.obs.cn-east-3.myhuaweicloud.com/naivesystems-analyze-ubuntu20.04/libabsl20210324_0~20210324.2-2_amd64.deb](https://enterprise-trial.obs.cn-east-3.myhuaweicloud.com/naivesystems-analyze-ubuntu20.04/libabsl20210324_0~20210324.2-2_amd64.deb)

[https://enterprise-trial.obs.cn-east-3.myhuaweicloud.com/naivesystems-analyze-ubuntu20.04/libear_3.0.18-1_amd64.deb](https://enterprise-trial.obs.cn-east-3.myhuaweicloud.com/naivesystems-analyze-ubuntu20.04/libear_3.0.18-1_amd64.deb)

[https://enterprise-trial.obs.cn-east-3.myhuaweicloud.com/naivesystems-analyze-ubuntu20.04/libgrpc%2B%2B1_1.30.2-3build6_amd64.deb](https://enterprise-trial.obs.cn-east-3.myhuaweicloud.com/naivesystems-analyze-ubuntu20.04/libgrpc%2B%2B1_1.30.2-3build6_amd64.deb)

[https://enterprise-trial.obs.cn-east-3.myhuaweicloud.com/naivesystems-analyze-ubuntu20.04/libgrpc10_1.30.2-3build6_amd64.deb](https://enterprise-trial.obs.cn-east-3.myhuaweicloud.com/naivesystems-analyze-ubuntu20.04/libgrpc10_1.30.2-3build6_amd64.deb)

[https://enterprise-trial.obs.cn-east-3.myhuaweicloud.com/naivesystems-analyze-ubuntu20.04/libprotobuf23_3.12.4-1ubuntu7_amd64.deb](https://enterprise-trial.obs.cn-east-3.myhuaweicloud.com/naivesystems-analyze-ubuntu20.04/libprotobuf23_3.12.4-1ubuntu7_amd64.deb)

[https://enterprise-trial.obs.cn-east-3.myhuaweicloud.com/naivesystems-analyze-ubuntu20.04/naivesystems-analyze-ee-s-zh-opt_2023.4.0.0-1_amd64.deb](https://enterprise-trial.obs.cn-east-3.myhuaweicloud.com/naivesystems-analyze-ubuntu20.04/naivesystems-analyze-ee-s-zh-opt_2023.4.0.0-1_amd64.deb)

### 安装

假设安装包下载到 `~/naivesystems-analyze-installer/` 文件夹

（1）本地安装（需要 root 权限）

```
sudo apt-get install ~/naivesystems-analyze-installer/*.deb
```

（2）在镜像中安装

Dockerfile:
```
FROM ubuntu:20.04

ENV DEBIAN_FRONTEND=noninteractive TZ=Etc/UTC

COPY . /tmp/naivesystems-analyze-installer/

RUN apt-get update && apt-get install -y --no-install-recommends /tmp/naivesystems-analyze-installer/*.deb
```

运行：
```
docker build \
-f Dockerfile \
-t naive.systems/analyze:2023.4.0.0 \
~/naivesystems-analyze-installer
```