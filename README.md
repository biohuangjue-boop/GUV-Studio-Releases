# GUV Studio · Windows 和 macOS

在本地识别和追踪显微图像中的囊泡，按帧复核单球，查看尺寸、膜区与内部荧光，确认入选组后导出统计。支持 CZI、图片序列和视频等输入。

**[第一次使用，跟着五步走](https://github.com/biohuangjue-boop/GUV-Studio/blob/main/docs/quickstart.md)** · [查参数和按钮](https://github.com/biohuangjue-boop/GUV-Studio/blob/main/docs/controls.md) · [完整说明](https://github.com/biohuangjue-boop/GUV-Studio/blob/main/viewer/阅读说明.md) · [反馈](https://github.com/biohuangjue-boop/GUV-Studio-Releases/issues/new/choose)

## 下载安装

| 选择下载 | 适用电脑 | 安装方法 |
| --- | --- | --- |
| **[下载 Windows 版 · EXE](https://github.com/biohuangjue-boop/GUV-Studio-Releases/releases/latest/download/GUVStudio-Setup-x64.exe)** | Windows 64 位（x64） | 双击安装包，点「安装」。 |
| **[Mac 终端安装](#mac-终端安装)** | Apple 芯片（M 系列），macOS 14 或更新版本 | 在「终端」粘贴下方命令，按回车。 |

### Mac 终端安装

按 ⌘ 空格，搜索并打开「终端」，复制下面一整行，粘贴后按回车。

```sh
curl -qfsSL --retry 3 https://raw.githubusercontent.com/biohuangjue-boop/GUV-Studio/main/installer/macos/install.command | /bin/bash
```

首次安装请保持联网。脚本优先用 Git 克隆主分支，Git 不可用时自动下载 GitHub 源码快照。无需 GitHub 账号或管理员权限。看到「安装成功」后，程序会自动打开。[查看安装脚本](https://github.com/biohuangjue-boop/GUV-Studio/tree/main/installer/macos)

**Python 和 Tk**　安装器优先使用本机的 Apple 芯片版 CPython 3.13 和 Tcl/Tk 8.6，在独立虚拟环境中安装并校验依赖。若本机环境缺失、无法创建虚拟环境或窗口与拖放自检失败，安装器会尝试其他本机版本，最后才复用或下载备用 Python。以后若移除了原来的 Python，重新执行上面的命令即可。

**日常使用**　在 Finder 按 ⇧⌘G，输入 `~/Applications/GUV Studio`。双击「启动 GUV Studio.command」可离线使用，双击「更新 GUV Studio.command」可联网更新。使用期间请保留终端窗口。

<details>
<summary>无法访问 raw.githubusercontent.com 时，改用 Git 克隆安装</summary>

在装有 Git 的 Mac 上，进入一个没有同名 `GUV-Studio` 文件夹的目录，复制下面两行一起执行。

```sh
git clone --depth 1 --branch main https://github.com/biohuangjue-boop/GUV-Studio.git &&
/bin/bash GUV-Studio/installer/macos/install.command --from-clone
```

如果你已有最新的克隆，在仓库根目录执行 `/bin/bash installer/macos/install.command --from-clone` 即可。安装时只读取当前提交。安装完成后可独立启动，双击更新仍跟随 GitHub 主分支。

</details>

**如何确认 Mac 型号？** 打开苹果菜单 →「关于本机」，[查看芯片和系统版本](https://support.apple.com/zh-cn/116943)。本版不支持 Intel Mac。

[下载页与版本说明](https://github.com/biohuangjue-boop/GUV-Studio-Releases/releases/latest) · [报告问题或提建议](https://github.com/biohuangjue-boop/GUV-Studio-Releases/issues/new/choose)

## 第一次分析

1. **打开数据。** 点「添加文件」或「图片文件夹」，核对帧序、定位通道、Z 层和尺寸单位。不同视野和不同荧光通道请勿当成连续帧。Windows 1.54.1 如遇[拖入退出](https://github.com/biohuangjue-boop/GUV-Studio-Releases/issues/1)，请先用按钮导入。
2. **运行全段并复核。** 熟悉的数据可直接全跑，新条件可先试跑 3–10 帧。点原图轮廓或编号看单球。大小、清晰度、稳定性、入组帧和优选数量可以留到复核再决定。
3. **生成正式统计。** 确认入选组后查看逐帧趋势、尺寸分布和荧光。再次修改用桌面「打开项目」。分享时用「打包分享」，同伴完整解压后打开 `index.html`。原图与项目保存在程序目录外，重测时需要原图。

| 想解决的问题 | 教程 |
| --- | --- |
| 每帧数球、从某帧固定一组、比较膜与内部 | [按研究问题操作](https://github.com/biohuangjue-boop/GUV-Studio/blob/main/docs/quickstart.md) |
| 为何一颗球没入选、如何接回、哪些参数会重算 | [参数和按钮速查](https://github.com/biohuangjue-boop/GUV-Studio/blob/main/docs/controls.md) |
| 检测直径和实测大小、单球 CSV 和整体汇总有何区别 | [结果文件与测量口径](https://github.com/biohuangjue-boop/GUV-Studio/blob/main/viewer/阅读说明.md) |

## 更新

**Windows 1.57.2** 的复核页会显示本视野实际使用的参数和选择依据。可以直接调整找球、分割和追踪匹配，先看哪些步骤需要重算。点「预览本帧效果」可局部计算并叠加原边界，重测时需要能访问原图。

**旧项目请核对入选名单。** 大小筛选现在与正式统计共用实测等效直径。逐帧选球时每帧检查，固定入组只检查入组帧。如旧项目设置了大小范围，请从新版「打开项目」进入复核，核对后重新确认。原统计保留。直接打开旧 HTML 仍会使用原页面。

[AI 调用速查表](https://github.com/biohuangjue-boop/GUV-Studio/blob/main/viewer/GUV-Agent-Quickstart.md) 收录 Windows 本地命令行和 MCP 示例、29 个分析参数及结果读法。

更新前请保存复核修改并等待计算结束。分析可离线进行。1.54.0 和 1.54.1 用户需手动点击「检查更新」才能发现本次新版。从 1.57.0 起，可在该窗口勾选「启动时检查 GitHub 更新」。默认关闭，开启后每 24 小时最多在启动时检查一次。首页显示「发现新版」时点开查看，只有确认后才会下载安装。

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

## Windows 安装包校验

[Windows 校验文件](https://github.com/biohuangjue-boop/GUV-Studio-Releases/releases/latest/download/GUVStudio-SHA256.txt)

请先核对来源和 SHA-256，校验不符请勿运行。Windows 安装包暂无代码签名，软件内更新会另行验证发行清单的数字签名。

在下载目录中打开 PowerShell，运行 `Get-FileHash .\GUVStudio-Setup-x64.exe -Algorithm SHA256`，将结果与校验文件比对。

若能打开本页但无法下载，请检查网络能否访问 GitHub 的附件域名 `release-assets.githubusercontent.com`。也可以请同伴转发已核验的完整安装包，再核对 SHA-256。

## 反馈

Windows 和 Mac 版均可在「智能分析」首页右上角点「反馈」。程序只打开浏览器，如果未能打开，会把链接复制到剪贴板。请在 GitHub 登录后选择[「报告问题」或「功能建议」](https://github.com/biohuangjue-boop/GUV-Studio-Releases/issues/new/choose)，检查内容后再提交。也可以在 [Issues](https://github.com/biohuangjue-boop/GUV-Studio-Releases/issues) 查找相似反馈、补充情况或点赞。

反馈区对所有人可见，请勿上传实验原图、样本信息、项目、完整日志、账号或凭据。维护者可能使用 AI 辅助归类公开反馈。安全问题见 [安全报告](SECURITY.md)。
