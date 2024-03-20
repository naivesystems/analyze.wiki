注意：本页面涉及的资料仅供试用。了解或购买企业版请填写 https://jinshuju.net/f/GyZyxJ

## Windows 版

### 依赖

Analyze 本地桌面版运行需要安装 Podman，可参考 [在 Windows 系统中使用 Podman 代替 Docker](https://docs.naivesystems.com/analyze/replace-docker-with-podman)


### 下载桌面版

下载 
[https://enterprise-trial.obs.cn-east-3.myhuaweicloud.com/NaiveSystemsAnalyzeDesktop-win32-x64.zip](https://enterprise-trial.obs.cn-east-3.myhuaweicloud.com/NaiveSystemsAnalyzeDesktop-win32-x64.zip) 并解压

打开 `Code.exe` 即可（第一次打开如果语言未切换到简体中文，可关闭后再次打开，即可完成切换）。

### 配置镜像

默认使用 `ghcr.io/naivesystems/analyze:latest`，如果下载镜像有困难，可打开设置页面，搜索 `naivesystems`，将 `Image Name` 修改为 `ccr.ccs.tencentyun.com/naivesystems/analyze:2024.1.0.0`：
![image](https://github.com/naivesystems/analyze/assets/22113324/a26a2a89-a8ef-4d23-be4b-632905b99ced)

### 运行检查

打开需要检查的项目，如 [https://github.com/naivesystems/analyze-demo](https://github.com/naivesystems/analyze-demo)

打开插件面板，点击运行图标（第一次运行需要下载镜像，可能耗时较多）：
![image](https://github.com/naivesystems/analyze/assets/22113324/648b5465-636e-4447-9b83-ddafe4a64f9c)

检查完成后，可在插件面板中查看结果，点击问题可以跳转到相应代码位置：
![643795a365a6895afe668f9b38c2ade](https://github.com/naivesystems/analyze/assets/22113324/087863d0-13e3-4a63-a5cb-8c2a0cf01daf)
