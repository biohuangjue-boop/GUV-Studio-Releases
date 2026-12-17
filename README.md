# GUV Studio · Windows 和 macOS

在本地识别和追踪显微图像中的囊泡，按帧复核单球，查看尺寸、膜区与内部荧光，确认入选组后导出统计。支持 CZI、图片序列和视频等输入。

## 下载安装

| 选择下载 | 适用电脑 | 安装方法 |
| --- | --- | --- |
| **[下载 Windows 版 · EXE](https://github.com/biohuangjue-boop/GUV-Studio-Releases/releases/latest/download/GUVStudio-Setup-x64.exe)** | Windows 64 位（x64） | 双击安装包，点「安装」。 |
| **[下载 Mac 在线安装器 · DMG](https://github.com/biohuangjue-boop/GUV-Studio-Releases/raw/refs/heads/main/mac/GUV-Studio-Mac.dmg)** | Apple 芯片（M 系列），macOS 14 或更新版本 | 打开 DMG，双击「安装 GUV Studio.command」。 |

两个版本都无需 GitHub 账号，也无需手动安装 Python 或 Git。Windows 安装版自带运行环境。Mac 安装器会从 GitHub 下载源码和独立 Python，从 PyPI 下载并校验依赖。首次安装需要联网，请等待终端显示安装成功并打开主窗口。

**Mac 日常启动**　在 Finder 按 ⇧⌘G，输入 `~/Applications/GUV Studio`，双击「启动 GUV Studio.command」。可将这个启动器的替身放在桌面。使用时请保留终端窗口。安装完成后可以推出磁盘映像。

**如何确认 Mac 型号？** 打开苹果菜单 →「关于本机」，[查看芯片和系统版本](https://support.apple.com/zh-cn/116943)。本版不支持 Intel Mac。

[下载页与版本说明](https://github.com/biohuangjue-boop/GUV-Studio-Releases/releases/latest) · [报告问题或提建议](https://github.com/biohuangjue-boop/GUV-Studio-Releases/issues/new/choose)

## 第一次分析

1. 拖入一组数据。核对定位通道、帧序和像素标定。可以先试跑 3–10 帧，再全跑。
2. 复核轨迹，点击轮廓或编号查看单球直径和荧光。检查入选名单后生成统计。
3. 原图和项目请保存在程序目录外。定量结论请结合原图核对。分享复核结果时使用「打包分享」，接收者先完整解压，再打开 `index.html`。

## 更新

更新前请保存复核修改并等待计算结束。分析可离线进行，软件仅在主动检查更新时查询 GitHub。

- **Windows 安装版** 从 1.54.0 起可在「智能分析」首页点「检查更新」。确认后下载完整安装包，校验发行签名及文件哈希后安装并重启。1.54.1 起，本机代理连接中断时可选择「直连重试」，仅本次生效。更早版本请退出软件后覆盖安装一次，无需卸载。便携版目录请自行保留。
- **Mac 在线安装版** 退出软件，在同一目录双击「更新 GUV Studio.command」。它从 [GUV Studio 主分支](https://github.com/biohuangjue-boop/GUV-Studio/tree/main)下载源码，在终端显示提交号。依赖没变时会复用本机环境。新版通过自检后自动切换并启动。主分支可能先于正式发布版更新。

<details>
<summary>从 Python 源码运行或用 Git 更新（可选）</summary>

如果希望自己改代码或使用 Git 更新，请使用 [GUV Studio 源码库](https://github.com/biohuangjue-boop/GUV-Studio)。页面底部 GitHub 自动生成的 `Source code` 只含发布库中的说明和反馈模板。

- **固定版本**　[下载含 Mac 适配的源码 ZIP](https://github.com/biohuangjue-boop/GUV-Studio/archive/f813a6fc2e6ac9590be4ab9ee1e478d411f9fa67.zip)（提交 `f813a6f`）。解压后在含 `requirements.txt` 的目录打开终端，直接进行下面的环境配置。ZIP 不包含 Git 历史。
- **跟随开发进度**　安装 Git 后执行下面的命令。`main` 会继续变化，可能包含尚未发布的功能。

```sh
git clone https://github.com/biohuangjue-boop/GUV-Studio.git
cd GUV-Studio
```

两种方式都需要带 Tcl/Tk 8.6 和 pip 的 64 位 Python 3.13。首次使用时，在源码目录中按系统选择一组命令，创建独立环境并启动。无需安装 PyInstaller。

**Windows x64 · PowerShell**

```powershell
py -3.13 -m venv ../guv-venv
../guv-venv/Scripts/python.exe -m pip install --only-binary=:all: -r requirements.txt
../guv-venv/Scripts/python.exe -m guvstudio
```

**Mac · Apple 芯片，macOS 14 及以上**

```sh
python3.13 -m venv ../guv-venv
../guv-venv/bin/python -m pip install --only-binary=:all: -r requirements.txt tkinterdnd2==0.4.3
../guv-venv/bin/python -m guvstudio
```

以后在同一源码目录执行对应的最后一行即可启动。使用 Git 克隆的同伴可以在退出程序后执行 `git pull --ff-only`，再按最新说明同步依赖并启动。为便于复现分析，建议用 `git rev-parse HEAD` 记录实际使用的提交号。

</details>

## 安装包校验

[Windows 校验文件](https://github.com/biohuangjue-boop/GUV-Studio-Releases/releases/latest/download/GUVStudio-SHA256.txt) · [查看 Mac 安装脚本](https://github.com/biohuangjue-boop/GUV-Studio/tree/main/installer/macos)

请先核对来源和 SHA-256，校验不符请勿运行。Windows 安装包暂无代码签名，软件内更新会另行验证发行清单的数字签名。Mac 在线安装器尚未经过 Apple 公证。若 macOS 阻止运行，请参阅 [Apple 的安全说明](https://support.apple.com/zh-cn/102445)。

在下载目录中校验文件。Windows 用户在 PowerShell 中运行 `Get-FileHash .\GUVStudio-Setup-x64.exe -Algorithm SHA256`。Mac 用户运行 `shasum -a 256 GUV-Studio-Mac.dmg`，结果应为 `5116610962f3d32b7fedd99760e9ecfbe2151407c806530226f3ff01ed217749`。

若能打开本页但无法下载，请检查网络能否访问 GitHub 的附件域名 `release-assets.githubusercontent.com`。也可以请同伴转发已核验的完整安装包，再核对 SHA-256。

## 反馈

Windows 和 Mac 版均可在「智能分析」首页右上角点「反馈」。程序只打开浏览器，如果未能打开，会把链接复制到剪贴板。请在 GitHub 登录后选择[「报告问题」或「功能建议」](https://github.com/biohuangjue-boop/GUV-Studio-Releases/issues/new/choose)，检查内容后再提交。也可以在 [Issues](https://github.com/biohuangjue-boop/GUV-Studio-Releases/issues) 查找相似反馈、补充情况或点赞。

反馈区对所有人可见，请勿上传实验原图、样本信息、项目、完整日志、账号或凭据。维护者可能使用 AI 辅助归类公开反馈。安全问题见 [安全报告](SECURITY.md)。
