# RevoHuman Edge

[中文](#中文) | [English](#english)

## 中文

RevoHuman Edge 是 RevoHuman 边缘数采系统的板端软件。本仓库提供使用手册和各版本的发布说明。

### 使用手册

| 文档 | 内容 |
|---|---|
| [快速上手](docs/SOP_zh.md) | 连接板子、注册、设备页与网络/重启/OTA 升级、任务与采集单、采集与回看、质检、回放、导出、上传与队列 |
| [接收服务配置](docs/receiving-service_zh.md) | 把板子接上局域网里的接收服务，每块板子配置一次 |

手册按 **[v1.0.4](https://github.com/BrainCoTech/brainco-revohuman-edge/releases/tag/v1.0.4)**（当前最新版本）编写。

### 版本与 OTA 升级包

- 各版本的变化和升级包校验值见 [Releases](https://github.com/BrainCoTech/brainco-revohuman-edge/releases)。
- 本仓库不提供 OTA 升级包下载。**OTA 升级包请联系售后获取**，拿到后按对应版本发布说明里的 SHA-256 核对文件；已配置接收服务的板子也可在系统升级页直接从接收服务下载安装。
- 升级步骤见快速上手第 2 节「设备页与 OTA 升级」。

## English

RevoHuman Edge is the on-board software of the RevoHuman edge data collection system. This repository provides the user guides and the release notes for each version.

### User guides

| Guide | Covers |
|---|---|
| [Quick Start](docs/SOP_en.md) | Connecting to the board, registration, the device page (network, restart, OTA updates), tasks and collection orders, recording and review, quality check, replay, export, upload and queue |
| [Receiving Service Setup](docs/receiving-service_en.md) | Connecting a board to the receiving service on the local network; done once per board |

The guides are written for **[v1.0.4](https://github.com/BrainCoTech/brainco-revohuman-edge/releases/tag/v1.0.4)**, the current latest version.

### Versions and OTA packages

- See [Releases](https://github.com/BrainCoTech/brainco-revohuman-edge/releases) for what changed in each version and the package checksums.
- OTA packages are not available for download here. **Contact after-sales support for the OTA package**, then check the file against the SHA-256 in that version's release notes. Boards configured with a receiving service can also download and install updates directly from it on the update screen.
- For the update steps, see Quick Start section 2, *Device page and OTA updates*.
