注意：本页面涉及的资料仅供试用。了解或购买企业版请填写 https://jinshuju.net/f/GyZyxJ

## Windows 版

### 依赖

Analyze 本地桌面版运行需要安装 Podman，并确保 `podman machine start` 已执行，可参考 [https://github.com/containers/podman/blob/main/docs/tutorials/podman-for-windows.md](https://github.com/containers/podman/blob/main/docs/tutorials/podman-for-windows.md)

### 下载桌面版

下载 
[https://enterprise-trial.obs.cn-east-3.myhuaweicloud.com/NaiveSystemsAnalyzeDesktop-win32-x64.zip](https://enterprise-trial.obs.cn-east-3.myhuaweicloud.com/NaiveSystemsAnalyzeDesktop-win32-x64.zip) 并解压

打开 `Code.exe` 即可（第一次打开如果语言未切换到简体中文，可关闭后再次打开，即可完成切换）

### 运行检查

打开需要检查的项目，如 [https://github.com/naivesystems/analyze-demo](https://github.com/naivesystems/analyze-demo)

打开插件面板，点击运行图标（第一次运行需要下载镜像，可能耗时较多）：
![image](https://github.com/naivesystems/analyze/assets/22113324/648b5465-636e-4447-9b83-ddafe4a64f9c)

检查完成后，可在插件面板中查看结果，点击问题可以跳转到相应代码位置：
![643795a365a6895afe668f9b38c2ade](https://github.com/naivesystems/analyze/assets/22113324/087863d0-13e3-4a63-a5cb-8c2a0cf01daf)
