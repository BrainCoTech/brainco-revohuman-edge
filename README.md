# RevoHuman Edge

[中文](#中文) | [English](#english)

## 中文

RevoHuman Edge 是 RevoHuman 边缘数采系统的板端软件。本仓库提供完整的使用手册与各版本发布说明。

### 使用手册

| 文档 | 内容概览 |
|---|---|
| [快速上手](docs/SOP_zh.md) | 联网与访问（网线 / 5 GHz 热点 / 手机端）、首次注册与登录、设备诊断多视角工作台（含未标定原始追踪、网络设置与 USB Wi-Fi、两档重启、云端/接收服务/离线整机 OTA 与外设固件升级）、任务与数据平台采集单（刷新、并入采集单、调整上限）、一体化基站与 Tracker 工作台（基站管理、手动触发几何标定、自动锁零位）、头环左眼绿框核对与每小时核对、对指自检、触觉去皮、同屏多视角录制与回看、采后质检与异常条目保留/丢弃、数据管理与头环数据拉回、三维回放、并行导出、接收服务上传与上传队列、开发者模式（含每小时定时核对开关） |
| [接收服务配置（板端）](docs/receiving-service_zh.md) | 将单块 RevoHuman 采集板接入局域网接收服务（HTTPS 根证书校验 + 设备令牌认证）的完整管理员配置指南、接入后解锁的能力、日常变更以及报错排查 |
| [接收服务文档与部署运维（服务端）](docs/receiving-service-deploy_zh.md) | 接收服务（`revohuman-ingest`）整体架构、安全与 PKI 模型、断点续传与原子落盘数据集规范、HTTPS 接口 v1、通用 Linux 与群晖 DSM 7.2 Docker 离线部署教程、局域网 OTA 与采集单中转、CLI 运维命令、自动备份恢复、平滑升级与故障排查 |

手册按 **[v1.0.5](https://github.com/BrainCoTech/brainco-revohuman-edge/releases/tag/v1.0.5)**（当前最新版本）编写，配图均来自 v1.0.5 浅色多视角工作台实景界面。

### 版本与 OTA 升级包

- 各版本的完整变更内容与升级包 SHA-256 校验值见 [Releases](https://github.com/BrainCoTech/brainco-revohuman-edge/releases)。
- **云端在线更新（v1.0.5 起）**：已接入外网（网线或支持的 USB 无线网卡）的板子可直接在「软件与外设升级」弹窗顶部通过 **云端在线更新** 检查并下载整机系统、双手手套及 EGO 头环固件更新。
- **接收服务更新**：已配置接收服务的板子也可在「整机系统升级」标签页自动或手动从接收服务下载安装整机更新。
- **离线升级包与接收服务部署包**：本仓库不提供离线升级包或接收服务镜像下载。如需离线系统升级包（`.hdxota`）、外设固件包（`.hdxfw`）或接收服务离线部署包（`images-*.tar` / `project-*.tar`），**请联系售后获取**，拿到后务必按对应 SHA-256 清单核对文件完整性。
- 详细升级与回退步骤见《快速上手》第 2 节「设备诊断工作台、网络、重启与 OTA 升级」。

---

## English

RevoHuman Edge is the on-board software of the RevoHuman edge data collection system. This repository provides the complete user guides and release notes for each version.

### User guides

| Guide | Overview |
|---|---|
| [Quick Start](docs/SOP_en.md) | Connecting to the board (Ethernet / 5 GHz hotspot / mobile browser), first-run registration and sign-in, the Device Diagnostics multi-view workbench (uncalibrated Raw 6DoF tracking, Network Settings & USB Wi-Fi, two-scope Restart, Cloud / Receiving-Service / Offline System OTA & Peripheral Firmware updates), Tasks & data-platform collection orders (refresh, merge into order, adjust limit), the unified Base Station & Tracker Workbench (station management, manual-start geometry calibration, automatic zero lock), headset left-eye green-outline projection check & hourly checks, Finger Check, tactile tare, multi-view recording & review, post-recording quality checks with Keep / Discard handling, Data management & pulling data from headsets, 3D replay, parallel export, receiving-service upload & Upload Queue, and Developer Mode (including the Hourly Scheduled Check toggle) |
| [Receiving Service Setup (Board-Side)](docs/receiving-service_en.md) | Complete administrator guide for connecting a RevoHuman board to the local-network receiving service (HTTPS root CA verification + device token), unlocked capabilities, maintenance changes, and message troubleshooting |
| [Receiving Service Reference & Deployment (Server-Side)](docs/receiving-service-deploy_en.md) | Server-side architecture, PKI & token security model, resumable upload & atomic dataset layout, HTTPS Interface v1 specification, offline Docker Compose deployment tutorials for Linux and Synology DSM 7.2, LAN OTA & order relay extensions, CLI operations, automated backups, upgrades, and troubleshooting |

The guides are written for **[v1.0.5](https://github.com/BrainCoTech/brainco-revohuman-edge/releases/tag/v1.0.5)**, the current latest release, with screenshots captured directly from the v1.0.5 light-theme multi-view workbench.

### Versions and OTA packages

- See [Releases](https://github.com/BrainCoTech/brainco-revohuman-edge/releases) for full version changelogs and SHA-256 package checksums.
- **Cloud Online Updates (from v1.0.5)**: boards with internet access (Ethernet or a supported USB Wi-Fi adapter) can check and download system, glove, and EGO headset updates directly from **Cloud Online Updates** at the top of *Software & peripheral updates*.
- **Updates from the receiving service**: boards configured with a receiving service can also check, download, and install system updates under the *System Upgrade* tab.
- **Offline packages & server bundles**: offline OTA packages and receiving-service container bundles are not hosted for download in this repository. **Contact after-sales support** for an offline system package (`.hdxota`), peripheral firmware package (`.hdxfw`), or receiving-service deployment bundle (`images-*.tar` / `project-*.tar`), and always verify SHA-256 checksums before use.
- For step-by-step update and rollback instructions, see Quick Start Section 2, *Device Diagnostics Workbench, Network, Restart & OTA Updates*.
