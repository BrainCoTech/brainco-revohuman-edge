# RevoHuman Edge

[中文](#中文) | [English](#english)

## 中文

RevoHuman Edge 是 RevoHuman 边缘数采系统的板端软件。本仓库提供使用手册和各版本的发布说明。

### 使用手册

| 文档 | 内容 |
|---|---|
| [快速上手](docs/SOP_zh.md) | 连接板子、注册、设备页与 OTA 升级、创建任务与采集、质检、回放、导出、上传 |
| [接收服务配置](docs/receiving-service_zh.md) | 把板子接上局域网里的接收服务，每块板子配置一次 |

手册按 **v1.0.4** 编写。v1.0.4 还没有发布，当前最新版本是 [v1.0.3](https://github.com/BrainCoTech/brainco-revohuman-edge/releases/tag/v1.0.3)。以下内容随 v1.0.4 提供，装 v1.0.3 的板子上没有：

- 上传到接收服务：《接收服务配置》整份文档，以及快速上手 4.5 节、4.2 节里的上传按钮、3.6 节里与上传有关的提示；
- 快速上手 3.6 节的「本次开机还没对上时钟」提示。

手册的其余内容同样适用于 v1.0.3。

### 版本与 OTA 升级包

- 各版本的变化和升级包校验值见 [Releases](https://github.com/BrainCoTech/brainco-revohuman-edge/releases)。
- 本仓库不提供 OTA 升级包下载。**OTA 升级包请联系售后获取**，拿到后按对应版本发布说明里的 SHA-256 核对文件。
- 升级步骤见快速上手第 2 节「设备页与 OTA 升级」。

## English

RevoHuman Edge is the on-board software of the RevoHuman edge data collection system. This repository provides the user guides and the release notes for each version.

### User guides

| Guide | Covers |
|---|---|
| [Quick Start](docs/SOP_en.md) | Connecting to the board, registration, the device page and OTA updates, tasks and recording, quality check, replay, export, upload |
| [Receiving Service Setup](docs/receiving-service_en.md) | Connecting a board to the receiving service on the local network; done once per board |

The guides are written for **v1.0.4**. v1.0.4 has not been released yet; the latest version is [v1.0.3](https://github.com/BrainCoTech/brainco-revohuman-edge/releases/tag/v1.0.3). The following come with v1.0.4 and are not on boards running v1.0.3:

- Uploading to the receiving service: the whole *Receiving Service Setup* guide, plus Quick Start section 4.5, the upload button in section 4.2 and the upload-related messages in section 3.6.
- The message *The clock has not been synced since this boot* in Quick Start section 3.6.

The rest of the guides also applies to v1.0.3.

### Versions and OTA packages

- See [Releases](https://github.com/BrainCoTech/brainco-revohuman-edge/releases) for what changed in each version and the package checksums.
- OTA packages are not available for download here. **Contact after-sales support for the OTA package**, then check the file against the SHA-256 in that version's release notes.
- For the update steps, see Quick Start section 2, *Device page and OTA updates*.
