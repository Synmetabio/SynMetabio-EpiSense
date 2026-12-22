# SynMetabio-EpiSense 软件与使用手册

当前版本：**V1.0.0**（2026-12-21）

本页面及 SynMetabio-EpiSense 应用由贻如科技（杭州）有限公司开发并维护。

SynMetabio-EpiSense 是面向 EpiSense 8×8 柔性电容触觉阵列的实时监测软件。它通过串口接收阵列数据，实时显示每个感应单元的电容变化 ΔC、接触位置、接触强度、接触面积和峰值，并支持 2D 热力图、3D 曲面/点云、实时动作识别、数据录制与回放。

本版本固定为 **8×8、921600 baud、正常测量模式**，不包含矩阵规格切换、模拟数据源、固件自检、温度显示或双板拼接功能。

扫码打开本下载页：

<img src="./assets/SynMetabio-EpiSense-home-QR.png" alt="SynMetabio-EpiSense GitHub 下载页二维码" width="180">

## 功能演示

以下视频展示 EpiSense 柔性电子皮肤的实际演示效果（1 分 45 秒）。

<video controls muted loop playsinline preload="metadata" width="100%">
  <source src="https://github.com/user-attachments/assets/ad998e8f-3b0e-4e96-a709-ed331b89f208" type="video/mp4">
  您的浏览器不支持内嵌视频，请<a href="https://github.com/user-attachments/assets/ad998e8f-3b0e-4e96-a709-ed331b89f208">打开演示视频</a>。
</video>

[无法播放？打开或下载演示视频](https://github.com/user-attachments/assets/ad998e8f-3b0e-4e96-a709-ed331b89f208)

扫码在手机上观看演示视频：

<img src="./assets/EPISENSE-video-QR.png" alt="EpiSense 功能演示视频二维码" width="180">

## 下载软件

请选择与操作系统对应的最终发布包。每个平台的文件均为 x64 版本，下载文件位于 GitHub Releases。

| 平台 | 版本 | 下载 |
|---|---|---|
| Windows 10/11 | V1.0.0 | [Windows x64 压缩包](https://github.com/Synmetabio/SynMetabio-EpiSense/releases/download/v1.0.0/SynMetabio-EpiSense-1.0.0-windows-x64.zip) |
| macOS | V1.0.0 | [macOS x64 压缩包](https://github.com/Synmetabio/SynMetabio-EpiSense/releases/download/v1.0.0/SynMetabio-EpiSense-1.0.0-macos-x64.zip) |
| Linux | V1.0.0 | [Linux x64 压缩包](https://github.com/Synmetabio/SynMetabio-EpiSense/releases/download/v1.0.0/SynMetabio-EpiSense-1.0.0-linux-x64.tar.gz) |

下载后请完整解压对应压缩包，并按操作系统的说明启动软件。Windows 版运行所需的 Qt 库已随包提供；请勿只复制 `.exe`，也不要删除解压目录中的运行库、资源文件和子目录。

本仓库及 Releases 提供最终确认的编译版软件安装包、使用手册与校验文件，不包含应用程序源代码。

## 用户手册

- 中文使用说明 V1.0.0：[预览](./manual-cn.md) · [下载 PDF](https://github.com/Synmetabio/SynMetabio-EpiSense/releases/download/v1.0.0/User-Manual_SynMetabio_EpiSense_v1.0_CN.pdf)
- User Manual V1.0.0（English）：[Preview](./manual-en.md) · [Download PDF](https://github.com/Synmetabio/SynMetabio-EpiSense/releases/download/v1.0.0/User_Manual_SynMetabio_EpiSense_v1.0_EN.pdf)

使用手册包含软件功能、设备连接、基线标定、实时监测、动作识别、数据录制与回放及常见问题说明。

## 文件校验

发布包附带的 [SHA256SUMS](https://github.com/Synmetabio/SynMetabio-EpiSense/releases/download/v1.0.0/SHA256SUMS) 列出了三个平台安装包和两份手册的 SHA-256。Windows 可用 `certutil -hashfile <文件名> SHA256` 核对；macOS/Linux 可在发布包目录执行 `shasum -a 256 -c SHA256SUMS`。

> GitHub Release 中中文手册附件的下载文件名为 `User-Manual_SynMetabio_EpiSense_v1.0_CN.pdf`，对应 `SHA256SUMS` 中的 `使用说明_SynMetabio_EpiSense_v1.0_CN.pdf`。整包校验时请保留发布包原始文件名；单独校验下载附件前请先重命名，或直接按对应 SHA-256 值核对。

## 版本说明

软件包和手册均在文件名中标明版本。发布新版本时会在仓库根目录新增对应版本文件，并更新此页链接；旧版本文件可保留供用户下载。

> 演示视频中的示例仅用于功能展示，不是真实测量记录，不能用于科研、质检或验收结论。

## 许可证

本项目采用 [Apache License 2.0](./LICENSE)。
