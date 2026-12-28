# BiliNote 桌面体验补丁

在 BiliNote 上改进桌面工作台、笔记阅读和后台启动体验。补丁基于 Jeffery Huang（JefferyHcool）及贡献者维护的 BiliNote v2.4.5，由个人独立维护。感谢原作者和贡献者提供视频笔记、转写与 Markdown 导出的基础。 [BiliNote 上游仓库](https://github.com/JefferyHcool/BiliNote) · [上游 v2.4.5](https://github.com/JefferyHcool/BiliNote/releases/tag/v2.4.5)

## 桌面改动

- 压缩工作台和设置表单的间距，把采样间隔等选项收进紧凑布局，增加中性灰深色主题，支持跟随系统自动切换。
- 在正文标题上方展示视频封面和原片入口，修正笔记图片路径及显示问题。原片截图可单独开启。
- 从历史笔记归纳频道，支持在本机添加订阅源、搜索频道和按文件夹整理。
- 启动时先显示工作台，再等待后端就绪。重启后通过健康检查确认服务已恢复，避免旧进程的退出通知误报失败。

## 应用补丁

补丁对应上游 `v2.4.5`，提交为 `be3889395afb5346aa4339ae933d3ba2e08f25a8`。将 [补丁文件](bilinote-desktop-v2.4.5.patch) 保存到准备克隆源码的目录，再执行以下命令。

```sh
git clone --depth 1 --branch v2.4.5 https://github.com/JefferyHcool/BiliNote.git BiliNote-v2.4.5
cd BiliNote-v2.4.5
git apply --check ../bilinote-desktop-v2.4.5.patch
git apply ../bilinote-desktop-v2.4.5.patch
```

应用后，从当前源码目录按上游的源码部署说明启动。处理视频前，确认 `ffmpeg` 和 `ffprobe` 可执行。 [v2.4.5 源码部署说明](https://github.com/JefferyHcool/BiliNote/blob/be3889395afb5346aa4339ae933d3ba2e08f25a8/README.md#方式二源码部署) · [FFmpeg 下载页](https://ffmpeg.org/download.html)

此仓库以源码补丁形式发布。补丁已在干净的 v2.4.5 工作树中应用验证。Windows 本机验证过后端重启、历史笔记、视频封面和原片截图显示。欢迎在本仓库反馈补丁相关问题，附上系统版本、复现步骤和脱敏日志。

## 署名与许可

原项目 BiliNote 由 Jeffery Huang（JefferyHcool）及贡献者维护。补丁采用 MIT 许可，并保留原项目版权声明及许可全文。上游的第三方组件适用各自的许可证。 [本仓库 LICENSE](LICENSE) · [上游 LICENSE](https://github.com/JefferyHcool/BiliNote/blob/be3889395afb5346aa4339ae933d3ba2e08f25a8/LICENSE)
