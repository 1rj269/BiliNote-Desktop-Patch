# BiliNote 桌面整合版

在 BiliNote v2.4.5 上改进桌面工作台、笔记阅读和启动体验。这里的前后端源码已经包含桌面补丁，[下载整合源码 ZIP](https://github.com/1rj269/BiliNote-Desktop-Patch/raw/refs/heads/main/BiliNote-Desktop-Source-v2.4.5.zip)，解压后即可按下方步骤部署。项目由个人独立维护，感谢 Jeffery Huang（JefferyHcool）及上游贡献者提供视频笔记、转写和 Markdown 导出的基础。 [上游 BiliNote](https://github.com/JefferyHcool/BiliNote) · [上游 v2.4.5](https://github.com/JefferyHcool/BiliNote/releases/tag/v2.4.5)

## 改动

- 紧凑的工作台和设置、中性灰深色主题、跟随系统切换。
- 视频封面置于笔记正文标题上方，支持单独开启原片截图。
- 可按频道整理历史笔记，在本机保存订阅源并用文件夹分类。
- 启动时优先显示工作台，后端重启后按健康检查恢复生成控件。

整合版保留哔哩哔哩、YouTube、快手和本地视频的入口。抖音和 TikTok 下载所用的模块涉及单独的授权声明，已从整合源码中移除。源码包提供应用代码、构建文件、配置模板和许可证。解压后可在源码包内查看两份许可证。模型供应商与登录配置在部署后由使用者填写。

## 从源码启动

以下命令适用于 Windows PowerShell。准备 Python 3.11、Node.js 及 pnpm 9，并让终端能调用 `ffmpeg` 和 `ffprobe`。启动后端和前端时分别使用两个终端。

### 后端

从解压后的项目根目录开始。

```powershell
Copy-Item .env.example .env
Set-Location backend
py -3.11 -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
$env:BACKEND_HOST = '127.0.0.1'
.\.venv\Scripts\python.exe main.py
```

### 前端

在第二个终端从同一个项目根目录开始。

```powershell
Set-Location BillNote_frontend
pnpm install --frozen-lockfile
pnpm dev --host 127.0.0.1
```

打开 [本地工作台](http://127.0.0.1:3015)，在「设置」中配置模型供应商与转写方式。首次使用 B 站视频时，按需要在「下载配置」中填写自己的登录配置。

## 署名与许可

本版以 Jeffery Huang 和贡献者维护的 BiliNote v2.4.5（`be3889395afb5346aa4339ae933d3ba2e08f25a8`）为基础。根目录保留原项目 MIT 许可证，浏览器扩展保留其 MIT 许可证和 Anthony Fu 的署名。 [根目录许可证](LICENSE) · [浏览器扩展许可证](https://github.com/JefferyHcool/BiliNote/blob/be3889395afb5346aa4339ae933d3ba2e08f25a8/BillNote_extension/LICENSE) · [上游版本说明](https://github.com/JefferyHcool/BiliNote/blob/be3889395afb5346aa4339ae933d3ba2e08f25a8/README.md)
