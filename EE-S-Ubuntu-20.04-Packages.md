## 下载安装包

下载以下 `.deb` 文件：

* [bear_3.0.18-1_amd64.deb](https://enterprise-trial.obs.cn-east-3.myhuaweicloud.com/naivesystems-analyze-ubuntu20.04/bear_3.0.18-1_amd64.deb)
* [libabsl20210324_0~20210324.2-2_amd64.deb](https://enterprise-trial.obs.cn-east-3.myhuaweicloud.com/naivesystems-analyze-ubuntu20.04/libabsl20210324_0~20210324.2-2_amd64.deb)
* [libear_3.0.18-1_amd64.deb](https://enterprise-trial.obs.cn-east-3.myhuaweicloud.com/naivesystems-analyze-ubuntu20.04/libear_3.0.18-1_amd64.deb)
* [libgrpc++1_1.30.2-3build6_amd64.deb](https://enterprise-trial.obs.cn-east-3.myhuaweicloud.com/naivesystems-analyze-ubuntu20.04/libgrpc%2B%2B1_1.30.2-3build6_amd64.deb)
* [libgrpc10_1.30.2-3build6_amd64.deb](https://enterprise-trial.obs.cn-east-3.myhuaweicloud.com/naivesystems-analyze-ubuntu20.04/libgrpc10_1.30.2-3build6_amd64.deb)
* [libprotobuf23_3.12.4-1ubuntu7_amd64.deb](https://enterprise-trial.obs.cn-east-3.myhuaweicloud.com/naivesystems-analyze-ubuntu20.04/libprotobuf23_3.12.4-1ubuntu7_amd64.deb)
* [naivesystems-analyze-ee-s-zh-opt_2023.4.0.0-1_amd64.deb](https://enterprise-trial.obs.cn-east-3.myhuaweicloud.com/naivesystems-analyze-ubuntu20.04/naivesystems-analyze-ee-s-zh-opt_2023.4.0.0-1_amd64.deb)

## 安装

假设安装包下载到 `/tmp/naivesystems` 文件夹

### 本地安装

```bash
sudo apt-get install /tmp/naivesystems/*.deb
```

### 在容器中安装

```Dockerfile
FROM ubuntu:20.04
ENV DEBIAN_FRONTEND=noninteractive TZ=Etc/UTC
RUN mkdir -p /tmp/naivesystems-analyze-installer
COPY bear_3.0.18-1_amd64.deb                                 /tmp/naivesystems/bear_3.0.18-1_amd64.deb
COPY libabsl20210324_0~20210324.2-2_amd64.deb                /tmp/naivesystems/libabsl20210324_0~20210324.2-2_amd64.deb
COPY libear_3.0.18-1_amd64.deb                               /tmp/naivesystems/libear_3.0.18-1_amd64.deb
COPY libgrpc++1_1.30.2-3build6_amd64.deb                     /tmp/naivesystems/libgrpc++1_1.30.2-3build6_amd64.deb
COPY libgrpc10_1.30.2-3build6_amd64.deb                      /tmp/naivesystems/libgrpc10_1.30.2-3build6_amd64.deb
COPY libprotobuf23_3.12.4-1ubuntu7_amd64.deb                 /tmp/naivesystems/libprotobuf23_3.12.4-1ubuntu7_amd64.deb
COPY naivesystems-analyze-ee-s-zh-opt_2023.4.0.0-1_amd64.deb /tmp/naivesystems/naivesystems-analyze-ee-s-zh-opt_2023.4.0.0-1_amd64.deb
RUN apt-get install -y --no-install-recommends /tmp/naivesystems-analyze-installer/*.deb
```
