注意：本页面涉及的资料仅供试用。了解或购买企业版请填写 https://jinshuju.net/f/GyZyxJ

## 命令行运行 Analyze

### 下载安装包

下载以下 `.deb` 文件：

* [https://enterprise-trial.obs.cn-east-3.myhuaweicloud.com/naivesystems-analyze-ubuntu20.04/bear_3.0.18-1_amd64.deb](https://enterprise-trial.obs.cn-east-3.myhuaweicloud.com/naivesystems-analyze-ubuntu20.04/bear_3.0.18-1_amd64.deb)
* [https://enterprise-trial.obs.cn-east-3.myhuaweicloud.com/naivesystems-analyze-ubuntu20.04/libabsl20210324_0~20210324.2-2_amd64.deb](https://enterprise-trial.obs.cn-east-3.myhuaweicloud.com/naivesystems-analyze-ubuntu20.04/libabsl20210324_0~20210324.2-2_amd64.deb)
* [https://enterprise-trial.obs.cn-east-3.myhuaweicloud.com/naivesystems-analyze-ubuntu20.04/libear_3.0.18-1_amd64.deb](https://enterprise-trial.obs.cn-east-3.myhuaweicloud.com/naivesystems-analyze-ubuntu20.04/libear_3.0.18-1_amd64.deb)
* [https://enterprise-trial.obs.cn-east-3.myhuaweicloud.com/naivesystems-analyze-ubuntu20.04/libgrpc%2B%2B1_1.30.2-3build6_amd64.deb](https://enterprise-trial.obs.cn-east-3.myhuaweicloud.com/naivesystems-analyze-ubuntu20.04/libgrpc%2B%2B1_1.30.2-3build6_amd64.deb)
* [https://enterprise-trial.obs.cn-east-3.myhuaweicloud.com/naivesystems-analyze-ubuntu20.04/libgrpc10_1.30.2-3build6_amd64.deb](https://enterprise-trial.obs.cn-east-3.myhuaweicloud.com/naivesystems-analyze-ubuntu20.04/libgrpc10_1.30.2-3build6_amd64.deb)
* [https://enterprise-trial.obs.cn-east-3.myhuaweicloud.com/naivesystems-analyze-ubuntu20.04/libprotobuf23_3.12.4-1ubuntu7_amd64.deb](https://enterprise-trial.obs.cn-east-3.myhuaweicloud.com/naivesystems-analyze-ubuntu20.04/libprotobuf23_3.12.4-1ubuntu7_amd64.deb)
* [https://enterprise-trial.obs.cn-east-3.myhuaweicloud.com/naivesystems-analyze-ubuntu20.04/naivesystems-analyze-ee-m-zh-opt_2024.1.0.0-1_amd64.deb](https://enterprise-trial.obs.cn-east-3.myhuaweicloud.com/naivesystems-analyze-ubuntu20.04/naivesystems-analyze-ee-m-zh-opt_2024.1.0.0-1_amd64.deb)

### 安装

假设安装包下载到 `/tmp/naivesystems` 文件夹

#### 本地安装

```bash
sudo apt-get install -y --no-install-recommends /tmp/naivesystems/*.deb
```

#### 在容器中安装

```Dockerfile
FROM ubuntu:20.04
ENV DEBIAN_FRONTEND=noninteractive TZ=Etc/UTC
RUN mkdir -p /tmp/naivesystems
COPY bear_3.0.18-1_amd64.deb                                 /tmp/naivesystems/bear_3.0.18-1_amd64.deb
COPY libabsl20210324_0~20210324.2-2_amd64.deb                /tmp/naivesystems/libabsl20210324_0~20210324.2-2_amd64.deb
COPY libear_3.0.18-1_amd64.deb                               /tmp/naivesystems/libear_3.0.18-1_amd64.deb
COPY libgrpc++1_1.30.2-3build6_amd64.deb                     /tmp/naivesystems/libgrpc++1_1.30.2-3build6_amd64.deb
COPY libgrpc10_1.30.2-3build6_amd64.deb                      /tmp/naivesystems/libgrpc10_1.30.2-3build6_amd64.deb
COPY libprotobuf23_3.12.4-1ubuntu7_amd64.deb                 /tmp/naivesystems/libprotobuf23_3.12.4-1ubuntu7_amd64.deb
COPY naivesystems-analyze-ee-s-zh-opt_2023.4.0.0-1_amd64.deb /tmp/naivesystems/naivesystems-analyze-ee-s-zh-opt_2023.4.0.0-1_amd64.deb
RUN apt-get update -y && apt-get install -y --no-install-recommends /tmp/naivesystems/*.deb
```

### 使用

```
$ git clone https://github.com/naivesystems/analyze-demo.git
Cloning into 'analyze-demo'...
remote: Enumerating objects: 61, done.
remote: Counting objects: 100% (13/13), done.
remote: Compressing objects: 100% (8/8), done.
remote: Total 61 (delta 11), reused 5 (delta 5), pack-reused 48
Unpacking objects: 100% (61/61), 9.10 KiB | 517.00 KiB/s, done.

$ cd analyze-demo/

~/analyze-demo$ mkdir -p output

~/analyze-demo$ /opt/naivesystems/misra_analyzer -src_dir $PWD -config_dir $PWD/.naivesystems -results_dir $PWD/output -show_results
```

## 在桌面版中运行（可选）

### 下载 .deb 文件：

[https://enterprise-trial.obs.cn-east-3.myhuaweicloud.com/naivesystems-analyze-ubuntu20.04/naivesystems-analyze-desktop_2024.2.0.0-1_amd64.deb](https://enterprise-trial.obs.cn-east-3.myhuaweicloud.com/naivesystems-analyze-ubuntu20.04/naivesystems-analyze-desktop_2024.2.0.0-1_amd64.deb)

### 本地安装：

```bash
sudo apt-get install -y ./naivesystems-analyze-desktop_2024.2.0.0-1_amd64.deb
```

安装完成后会在桌面生成快捷方式，右键图标选择 allow launching：

![clipboard-202402281327-gwrhi](https://github.com/naivesystems/analyze/assets/22113324/dab69bad-53bd-44f2-b88f-783207c99864)

### 打开项目

启动快捷方式，并打开需要检查的项目所在文件夹（即上文 `--src_dir` 参数的值）：

![image](https://github.com/naivesystems/analyze/assets/22113324/bc63bf24-e1e8-4505-aeb9-3d04b20e67ba)

### 在桌面版中运行 Analyze

打开插件面板，点击运行图标：

![image](https://github.com/naivesystems/analyze/assets/22113324/053962f5-8c60-4247-a8c6-bc11256407c3)

检查完成后，可在插件面板中查看结果，点击问题可以跳转到相应代码位置：

![image](https://github.com/naivesystems/analyze/assets/22113324/65bd8a69-b83a-4ddf-bd8a-4622c8909ccd)
