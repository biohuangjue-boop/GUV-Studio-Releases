# GUV Studio · Windows x64

在本地识别和追踪显微图像中的囊泡，逐帧复核单球，查看尺寸、膜区与内部荧光，确认入选组后导出统计。支持 CZI、图片序列和视频等输入。

**[下载最新版 Windows 安装包](https://github.com/biohuangjue-boop/GUV-Studio-Releases/releases/latest/download/GUVStudio-Setup-x64.exe)**　·　[版本说明与校验值](https://github.com/biohuangjue-boop/GUV-Studio-Releases/releases/latest)　·　[报告问题或提建议](https://github.com/biohuangjue-boop/GUV-Studio-Releases/issues/new/choose)

## 第一次使用

1. 下载 `GUVStudio-Setup-x64.exe`，双击后点「安装」。程序装到当前用户目录，自带运行环境。安装和分析不需要另装 Python 或 Git，也不需要 GitHub 账号。
2. 拖入一组数据。先核对定位通道、帧序和像素标定。可以先试跑 3–10 帧，再全跑。
3. 复核轨迹，检查单球曲线和入选名单，确认后生成统计。定量结论请结合原图核对。

## 已经安装

- **1.54.0 起**，在智能分析首页点「检查更新」。发现新版后可看说明，确认后下载、核验并安装，完成后重新打开程序。更新前先保存复核修改，等正在运行的任务结束。
- **1.54.1 起**，如果本机代理在连接时超时或中断，可在网络允许的情况下点击「直连重试」。仅本次更新直连 GitHub，不改系统设置。HTTPS 证书、版本、签名和哈希仍会校验。
- **1.53.x 及以前版本**，关闭软件，下载上面的安装包并覆盖安装一次。无需卸载。便携版用户可以改用安装版，旧便携目录请自行保留。
- 原图和分析项目请保存在程序安装目录外。程序只在主动检查更新时查询 GitHub，分析可离线使用。更新下载完整安装包。

如果能打开项目主页，下载却失败，请检查网络能否访问 GitHub 的附件域名 `release-assets.githubusercontent.com`。也可请同伴将已核验的完整 EXE 发给你，再与发行页上的 SHA-256 对照。1.54.0 遇到连接问题时可手动覆盖升级。

## 校验与反馈

安装包暂未使用 Windows 代码签名证书。请核对浏览器中的仓库地址及 [发行页](https://github.com/biohuangjue-boop/GUV-Studio-Releases/releases) 上的 SHA-256。在下载目录运行 `Get-FileHash .\GUVStudio-Setup-x64.exe -Algorithm SHA256`。如校验不符，请勿运行。软件内更新另行验证发行清单的数字签名和安装包哈希。

先在 [Issues](https://github.com/biohuangjue-boop/GUV-Studio-Releases/issues) 查找相似反馈，有补充可以评论或点赞。新问题请登录 GitHub 后选择「报告问题」或「功能建议」。反馈区对所有人可见，请勿上传实验原图、样本信息、项目、完整日志、账号或凭据。维护者可能使用 AI 辅助归类公开反馈。安全问题见 [安全报告](SECURITY.md)。

此仓库提供 Windows 发行包和反馈入口。GitHub 随版本生成的 Source code 压缩包只含本页与反馈模板。
