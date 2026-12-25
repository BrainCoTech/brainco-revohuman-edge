# RevoHuman 边缘数采系统 · 接收服务文档与部署运维指南（v1.0.5）

RevoHuman 接收服务（`revohuman-ingest`）是部署在采集现场局域网内的轻量级 HTTPS 服务端（如 Linux 服务器或群晖 NAS），用于安全接收多台 RevoHuman 采集板上传的数据，完成逐文件 SHA-256 完整性核对、板钟日期校正与原子只读落盘，并可选提供 **局域网整机 OTA 分发** 与 **下游数据平台采集单中转** 两项扩展能力。

本手册面向现场运维与系统管理员，完整涵盖 **服务架构、安全模型、数据集落盘规范、HTTPS 接口 v1**，以及 **通用 Linux 与群晖 Synology NAS 的从零部署教程、日常运维、自动备份与故障排查**。

> **文档分工与获取说明**
> - **服务端部署与技术规范（本文档）**：负责把接收服务在局域网服务器或 NAS 上搭起来、签发根证书与设备令牌，并做好日常备份与运维。
> - **板端接入配置**：服务端搭好后，请按配套手册 [接收服务配置](receiving-service_zh.md) 在每块采集板网页中录入服务地址、设备令牌与根证书 `ca.pem`。
> - **获取离线部署包**：接收服务镜像与离线部署包（`images-<版本>.tar`、`project-<版本>.tar`、`SHA256SUMS-<版本>`）不托管在公开代码仓库中。**请联系售后获取离线部署包**，部署前务必先做 SHA-256 完整性校验。
> - **示例脱敏说明**：文中出现的 IP（`192.0.2.10`）、网段（`192.0.2.0/24`）、设备编号（`RevoHuman-DEMO0001`）、手套序列号（`BCRH1PL000000001`）与站点名称（`Site-NAS-Ingest`）均为文档脱敏示例，实际部署请替换为现场真实值。

**目录**

- [第一部分：接收服务架构与技术规范](#第一部分接收服务架构与技术规范)
  - [1.1 系统定位、运行时与安全架构](#11-系统定位运行时与安全架构)
  - [1.2 断点续传与原子落盘全流程](#12-断点续传与原子落盘全流程)
  - [1.3 数据集落盘规范与核心文件格式](#13-数据集落盘规范与核心文件格式)
  - [1.4 HTTPS 接口规范（Interface v1）](#14-https-接口规范interface-v1)
- [第二部分：从零部署与板端通车教程](#第二部分从零部署与板端通车教程)
  - [2.1 环境要求与离线部署包校验](#21-环境要求与离线部署包校验)
  - [2.2 方案 A：通用 Linux（Ubuntu / Debian 等）Docker Compose 部署](#22-方案-a通用-linuxubuntu--debian-等docker-compose-部署)
  - [2.3 方案 B：群晖 Synology NAS（DSM 7.2 Container Manager）部署](#23-方案-b群晖-synology-nasdsm-72-container-manager部署)
  - [2.4 完整 `compose.yaml` 模板与环境变量速查表](#24-完整-composeyaml-模板与环境变量速查表)
  - [2.5 导出根证书、签发令牌、冒烟验证与交付现场](#25-导出根证书签发令牌冒烟验证与交付现场)
- [第三部分：可选扩展、日常运维、备份恢复、升级与排障](#第三部分可选扩展日常运维备份恢复升级与排障)
  - [3.1 开启局域网整机 OTA 分发（可选）](#31-开启局域网整机-ota-分发可选)
  - [3.2 开启下游数据平台采集单中转（可选）](#32-开启下游数据平台采集单中转可选)
  - [3.3 日常运维命令（CLI）速查表](#33-日常运维命令cli速查表)
  - [3.4 自动备份与灾备恢复](#34-自动备份与灾备恢复)
  - [3.5 平滑升级、证书轮换与版本回退](#35-平滑升级证书轮换与版本回退)
  - [3.6 常见故障排查对照表](#36-常见故障排查对照表)

---

## 第一部分：接收服务架构与技术规范

### 1.1 系统定位、运行时与安全架构

接收服务打包为单容器离线镜像（`x86_64`，基于 `ubuntu:24.04` + Python 3.10+ 标准库 + 系统 `openssl`，无第三方 Python 运行时依赖），以非特权用户 `UID/GID 1000:1000` 运行，默认监听 `TCP 8444` 端口，内置容器级 TLS 健康检查（`HEALTHCHECK`）。

![RevoHuman 接收服务整体架构与安全隔离拓扑](images/zh/ingest_01_architecture.png)

核心安全与隔离设计如下：

1. **私有根 CA + 服务端叶子证书（HTTPS / TLS 1.2+）**
   - 首次启动自动运行初始化（`ingest init`），在私有状态目录 `state/pki/` 中签发一张 **20 年有效期私有根证书**（`ca.pem` / `ca.key`）和一张 **5 年有效期服务端叶子证书**（绑定 `INGEST_SAN` 指定的 IP / 域名）。
   - 叶子证书生效时间自动前倒 **7 天**，用于容忍采集板在无外网环境下出现的轻微系统时钟偏差。
   - 后续修改服务器 IP 或域名（变更 `INGEST_SAN`）时，只需在服务端用同一根 CA 重签叶子证书（`renew-leaf`）并重启容器，**已接入的所有采集板无需重新导入 `ca.pem`**。
2. **一板一令牌与归属强隔离**
   - 每台采集板拥有唯一的 **本机编号**（取自有线网口 MAC 末 8 位，格式 `RevoHuman-[0-9A-F]{8}`）。
   - 管理员为每台板子单独签发 Bearer 令牌（格式 `rvh_` + 32 字节 URL-safe 随机串）。状态库 `ingest.db` 中 **仅保存令牌的 SHA-256 哈希**，明文只在签发时打印一次。
   - 每台设备同时仅保留 **1 个有效令牌**；重新 `issue` 会自动吊销旧令牌，板端下一次请求即收到 `401 token_revoked`。
   - 一条 `episode_id` 永久绑定首次上报它的设备；任何其他设备提交同一 `episode_id` 都会被立即拒绝（`403 device_mismatch`）。
3. **存储分区强隔离与永不静默删数**
   - 状态目录（`INGEST_STATE`）、备份目录（`INGEST_BACKUP_DIR`）与下游平台凭证（`INGEST_OPS_TOKEN_FILE`）**严禁放在数据集根目录（`INGEST_DATASETS`）内**，服务启动时会强制校验并在违规时拒绝启动，杜绝私钥或数据库被下游同步工具误扫外泄。
   - HTTP 接口 **不提供任何删除接口**。即使管理员通过 CLI 执行 `discard`，也只是把对应目录移入 `<数据集根目录>/.discarded/<UTC时间>_<episode_id>[_final]/`，物理清理始终由运维人员在宿主机上确认执行。

---

### 1.2 断点续传与原子落盘全流程

接收服务采用 **「先写点开头暂存区 → 全量核对 → 原子改名落盘 → 只读锁定」** 的四阶段流水线，确保下游数据平台或人工拷贝 **永远不会读到写了一半的残缺数据**：

![断点续传、完整性核对与原子落盘全流程](images/zh/ingest_02_upload_lifecycle.png)

1. **阶段 1：申报清单与续传协商（`POST /episodes`）**
   - v1.0.5 采集板在上传前先将条目转换为标准导出格式，生成 `episode.json` 与全文件 SHA-256 清单摘要 `sums_sha256`。
   - 服务端先校验磁盘剩余空间（`剩余空间 - 本条总大小 >= INGEST_MIN_FREE_BYTES`，不足返回 `507`），再比对数据库记录：
     - 首次上传：创建 `<数据集根目录>/.partial_<episode_id>/`，返回 `state: "new"` 与全 0 偏移；
     - 中断续传（清单一致）：返回 `state: "resume"` 与各文件在磁盘上的实际已写字节数；
     - 同一板子重新转换导致清单变更且旧条目尚未到齐：将旧 `.partial_` 移入 `.discarded/` 并以新清单重收（事件记 `supersede`）；
     - 已到齐且清单一致：直接返回 `state: "done"` 与原回执，实现完全幂等；
     - 已到齐但清单冲突：标为 `conflict`，绝不覆盖既有正式数据。
2. **阶段 2：分片断点续传（`PUT /episodes/{id}/files/{path}`）**
   - 板子携带 `Upload-Offset` 与 `Content-Length`（单片不超过 `64 MiB`，不接受 `Transfer-Encoding: chunked`）逐片写入。
   - 服务端以磁盘真实大小为偏移基准：若偏移不一致返回 `409 offset_mismatch` 并带回真实 `offset`，板子自动对齐续传；网络中途断链时已落盘的字节全部保留。
   - 支持并发限流保护（默认单板并发 `2`、全局并发 `8`，超限返回 `503 overloaded` + `Retry-After`）。
3. **阶段 3：逐文件 SHA-256 核对与回执生成（`POST /episodes/{id}/commit`）**
   - 先核对每个文件大小与清单完全一致（否则 `409 size_mismatch`）；随后由后台核对线程池（默认 `INGEST_VERIFY_JOBS=2`）逐个重算 SHA-256。
   - 若发现个别文件校验不符，服务端将该文件截断为 0 字节、状态退回 `receiving` 并返回 `422 sha256_mismatch` 及 `bad_files` 列表，板子下次只需重传损坏文件。
   - 全部通过后，按序号规范改名顶层 `.mcap` 并同步更新 `metadata.yaml`，写入改名后的 `SHA256SUMS` 与最终 `receipt.json` 并逐文件 + 目录 `fsync`。
   - 若 30 秒内完成（`INGEST_COMMIT_WAIT_S`）直接返回 `200 done`；大条目仍在核对时返回 `202 verifying`，由板子轮询 `GET /episodes/{id}` 直至完成。
4. **阶段 4：原子改名与只读锁定**
   - 依据条目的采集档、设备名、任务名、可选采集单号与校正后开录日期确定目标数据集目录，在目录锁保护下顺序分配下一个连续整数序号（`0`、`1`、`2`…），执行原子 `rename` 将 `.partial_<id>/` 切入 `<数据集>/<序号>/` 并两端 `fsync`。
   - 将所有文件设为只读 `0444`、目录设为 `0555`，最后重写数据集级别的 `duration.json` 与 `.sources.json`。

---

### 1.3 数据集落盘规范与核心文件格式

#### 数据集目录命名规则

每条已到齐的 Episode 最终落在 `<INGEST_DATASETS>/<数据集目录名>/<序号>/`，目录名固定由 4 段（撞名时加第 5 段后缀）组成：

```text
<前缀>_<采集档>_<设备名>_<任务名>_<MMDD>[_NN]/
```

| 命名段 | 取值规则 | 数据来源与约束 |
|---|---|---|
| `<前缀>` | 默认 `revohuman` | 环境变量 `INGEST_DEVICE_TYPE_PREFIX` |
| `<采集档>` | `hands`（仅双手）/ `hands_ego`（双手 + EGO 头环）/ `hands_head`（双手 + EGO + 头部 Tracker） | 依次取 `episode.json` 的 `collection_mode`、`episode.manifest.json` 对应字段；历史缺失记录按是否含 `ego_e6/` 兜底推断 |
| `<设备名>` | `Revohuman_<正整数>`（无前导零，如 `Revohuman_1`） | 签发令牌时自动顺延编号或通过 `--name` 指定；**设备名与本机编号终身绑定**，一旦收过数据不可改名，历史号不复用 |
| `<任务名>` | 保留中文；空白、控制字符及 `/ \ : * ? " < > \|` 替换为 `_` 并合并连续 `_`；独立的 8 位 `20YYMMDD` 改写为 `YYYY-MM-DD` 以避免与日期后缀混淆；按字符边界截断至 ≤ 120 字节 | 取自 `episode.json` 的 `task_name`（为空时退回 `task_id`） |
| `<MMDD>` | 校正后真实开录日期的月日（按 `INGEST_UTC_OFFSET` 时区，默认 `+08:00`） | 由 `start_time_ms` 叠加同一次开机测得的板钟真偏移算得（见下「时间校正」） |
| `[_NN]` | 平时省略；撞名时顺序追加 `_02`、`_03`… | 当不同 `task_id`（如同名任务删后重建）或不同 `order_code`（不同采集单，或挂单与未挂单混用）落到同一名称时自动拆分，保证 **一个数据集只包含一个任务与一张采集单** |

#### 时间校正、落点锁定与 MCAP 改名约定

- **板钟时间校正**：采集板不带独立 RTC 电池，但同一次开机运行中系统时钟只跳变一次（开机连网对时），随后全程单调递增。服务端读取 `episode.manifest.json` 中 **同一次开机（`same_boot: true`）** 测得的 `true_offset` 换算目录日期 `<MMDD>`，并在 `receipt.json` 的 `clock` 字段中记录详情；原始 `episode.json` 与 `.mcap` 内时间戳原样保留不做篡改。若某条数据在录制当次开机从未对过时，`clock.status` 会标记为 `uncorrected` 并说明 `reason`，管理员可用 `ingest clock-report` 定期巡检。
- **落点锁定（`INGEST_LAYOUT_LOCKED=1`，默认开启）**：面向按「路径 + 大小 + 修改时间」增量归档或推送对象存储的下游数据平台，已落盘的 **数据集名、单元序号与文件名永不改名或搬动**，防止下游出现重复或孤儿对象。只允许更新元数据文件内容（如 `duration.json`、`.sources.json`、`.devices.json`、`receipt.json`）。
- **顶层 MCAP 规范改名**：单条目录顶层的 `.mcap` 文件会在核对通过后自动改名为 `<序号>_ego_rgb_0.mcap`（含 EGO）或 `<序号>_0.mcap`（仅双手），同时同步更新 `metadata.yaml` 中的 `relative_file_paths` 与 `files[].path`。落盘的 `SHA256SUMS` 按改名后的文件名生成，可在宿主机直接执行 `sha256sum -c SHA256SUMS` 校验通过。
- **下游扫描约定**：所有以点（`.`）开头的目录和文件（`.partial_*`、`.discarded`、`.sources.json`、`.devices.json`）均供内部管理使用，下游扫描工具应一律跳过；正式单元仅在 `receipt.json` 存在时视为完整落盘。

#### 核心 JSON 文件格式示例

1. **`episode.json`**（由采集板在定稿阶段生成并随清单上传；v1.0.5 起包含 `glove_serials` 左右手套序列号及可选 `order_code`、`content`）：

```json
{
  "schema": "revohuman.episode/1",
  "episode_id": "6f1c9a2e-4b3d-4c8a-9e12-000000000001",
  "device_id": "RevoHuman-DEMO0001",
  "project_id": "local",
  "task_id": "t_42",
  "task_name": "桌面水杯抓取",
  "order_code": "Revohuman_1_T068_1224",
  "glove_serials": {
    "left": "BCRH1PL000000001",
    "right": "BCRH1PR000000002"
  },
  "collection_mode": "hands_head",
  "operator_id": "E0123",
  "episode_index": 0,
  "episode_dir": "20261224_101500_123__ep000000__6f1c9a2e",
  "start_time_ms": 1798078500123,
  "complete_time_ms": 1798078542456,
  "clock_synced": null,
  "system_version": "1.0.5",
  "finalized_at": "2026-12-24T02:16:00.000Z",
  "files": 46,
  "bytes": 188999544,
  "content": { "format": "export" }
}
```

2. **`receipt.json`**（由接收服务在原子落盘前最后写入，记录完整核对摘要、改名映射与时间校正结果）：

```json
{
  "episode_id": "6f1c9a2e-4b3d-4c8a-9e12-000000000001",
  "device_id": "RevoHuman-DEMO0001",
  "project_id": "local",
  "task_id": "t_42",
  "order_code": "Revohuman_1_T068_1224",
  "files": 47,
  "bytes": 189000120,
  "sums_sha256": "<板端清单 SHA256SUMS 摘要>",
  "stored_sums_sha256": "<落盘改名后 SHA256SUMS 摘要>",
  "received_at": "2026-12-24T02:16:12.345Z",
  "verify_seconds": 2.4,
  "server_version": "1.0.14",
  "path": "revohuman_hands_head_Revohuman_1_桌面水杯抓取_1224/0",
  "dataset": "revohuman_hands_head_Revohuman_1_桌面水杯抓取_1224",
  "index": 0,
  "device_name": "Revohuman_1",
  "device_type": "revohuman_hands_head",
  "collection_mode": "hands_head",
  "task_name": "桌面水杯抓取",
  "renamed": { "ep000000_6f1c9a2e.mcap": "0_ego_rgb_0.mcap" },
  "checks": {},
  "clock": {
    "status": "corrected",
    "source": "ntp",
    "measured_at": "start",
    "same_boot": true,
    "true_minus_board_ms": 12.4,
    "uncertainty_ms": 5.2,
    "board_start_ms": 1798078500123,
    "board_start": "2026-12-24T02:15:00.123Z",
    "corrected_start_ms": 1798078500135,
    "corrected_start": "2026-12-24T02:15:00.135Z"
  }
}
```

3. **`duration.json`**（数据集级统计，每条到齐或丢弃时自动重写；按采集单录制时包含 `order_code`）：

```json
{
  "project_id": "local",
  "task_id": "t_42",
  "task_model_id": "Revohuman_1_桌面水杯抓取_1224",
  "device_type": "revohuman_hands_head",
  "order_code": "Revohuman_1_T068_1224",
  "unit": "hours",
  "valid_episode_count": 2,
  "skipped_episode_count": 0,
  "total_hours": 0.0235,
  "episodes": [
    { "episode": "0", "hours": 0.0118 },
    { "episode": "1", "hours": 0.0117 }
  ],
  "skipped": []
}
```

4. **`.sources.json` 与 `.devices.json`**（点开头内部账本）：
   - `<数据集>/.sources.json`：记录该数据集中 `设备名 → episode_id → 序号` 映射，确保重传沿用原号、已丢弃序号永不回收。
   - `<数据集根目录>/.devices.json`：记录全站 `设备名 ↔ 本机编号` 对照表，供下游平台直接读取，并在极端数据库重建场景下保持编号不冲突、不复用。

---

### 1.4 HTTPS 接口规范（Interface v1）

所有接口均以 `/api/ingest/v1` 为前缀，使用 HTTPS（HTTP/1.1 长连接），请求头必须携带 `Authorization: Bearer <rvh_令牌>`，响应体统一为 UTF-8 JSON（OTA 整包下载除外）。出错时固定返回 `{"error": "<错误码>", "message": "<说明>", ...附加字段}`。

#### 字段校验规则

| 字段 | 校验规则 |
|---|---|
| `device_id` | `^RevoHuman-[0-9A-F]{8}$`，必须与令牌绑定设备完全一致 |
| `episode_id` | `^[A-Za-z0-9_-]{1,64}$` |
| `project_id`、`task_id` | `^[A-Za-z0-9_-]{1,64}$`（无项目时填 `local`） |
| `episode_dir` | `^[A-Za-z0-9_-][A-Za-z0-9._-]{0,127}$` |
| `files[].path` | 相对路径，`/` 分隔，最多 16 层；每段匹配 `^[A-Za-z0-9_-][A-Za-z0-9._-]{0,127}$`（禁止空段、`.`、`..`、点开头及重复路径）；顶层禁止命名为 `SHA256SUMS` 或 `receipt.json` |
| `files[].size` / `sha256` | 非负整数 / 64 位小写十六进制 |
| 单条规模限制 | 文件数 `1–5000`（`INGEST_MAX_FILES`）；总大小 ≤ `64 GiB`（`INGEST_MAX_EPISODE_BYTES`） |

#### 全部接口清单

| 模块 | 方法与路径（前缀 `/api/ingest/v1`） | 功能与关键响应 |
|---|---|---|
| **连通性与对时** | `GET /whoami` | 板端「测试连接」调用；返回 `device_id`、`server_time`、`server_time_ms`、`space_ok`、`server_version`、`name`（`INGEST_NAME`） |
| **数据接收** | `POST /episodes` | 提交文件清单与 `sums_sha256`；返回 `state`（`new` / `resume` / `verifying` / `done` / `conflict`）及对应 `files` 偏移或 `receipt` |
| **数据接收** | `PUT /episodes/{id}/files/{path}` | 携带 `Upload-Offset` 与 `Content-Length`（≤ `64 MiB`，禁 chunked）写入分片；成功返回 `{"offset": n+m}` |
| **数据接收** | `GET /episodes/{id}` | 查询本设备指定条目的当前状态、各文件已落盘偏移、`receipt` 或 `bad_files`（用于板端恢复状态与轮询核对） |
| **数据接收** | `POST /episodes/{id}/commit` | 触发全量 SHA-256 核对、改名与原子落盘；30 秒内完成回 `200 done`，仍在核对回 `202 verifying` |
| **局域网 OTA**（可选） | `GET /ota/latest?current=<版本>` | 开启 `INGEST_OTA_DIR` 时启用；返回 `available` 及最新版包元数据（`version`、`sha256`、`size`、`release_notes` 等） |
| **局域网 OTA**（可选） | `GET / HEAD /ota/packages/{sha256}` | 下载整机 `.hdxota` 包，支持 `Range: bytes=N-` / `bytes=N-M`（`206 Partial Content`）断点续传，带 `X-Package-Sha256` 响应头 |
| **采集单中转**（可选） | `GET /tasks` | 开启 `INGEST_OPS_URL` 时启用；代本板拉取下游数据平台采集单（含 `received` 已收条数），下游断连时自动回退本地缓存并标 `stale: true` |
| **采集单中转**（可选） | `POST /tasks/{code}/target` | 代本板向数据平台提交目标条数修改（带乐观锁 `ver` 与可选工号 `operator`）；非 `200` 均表示未生效 |

#### 常见 HTTP 状态码与错误码

| HTTP | `error` | 触发条件 | 板端与运维处理方式 |
|---|---|---|---|
| `400` | `bad_manifest` / `bad_path` / `bad_range` / `bad_request` | 清单校验不符、非法路径、缺少 `Upload-Offset` 或使用 chunked | 板端标失败并提示原因 |
| `401` | `token_invalid` / `token_revoked` | 令牌缺失、错误或已被吊销/重签 | 管理员重签令牌并在板端「修改」重录 |
| `403` | `device_mismatch` | `device_id` 与令牌不符，或条目已归属其他设备 | 检查是否发串令牌 |
| `404` | `not_found` | 路由或条目不存在，或未开启 OTA / 采集单中转功能 | 检查配置或重新 `POST /episodes` |
| `409` | `offset_mismatch` / `size_mismatch` / `busy` / `bad_state` | 续传偏移不齐、文件未传齐或同文件并发写 | 板端按返回的 `offset` 自动续传 |
| `409` | `no_device_name` | 调用 `/tasks` 时该板在接收服务尚未登记 `Revohuman_N` | 管理员执行 `ingest name` 或 `issue` 补登 |
| `413` | `too_large` | 单片 > `64 MiB`、单条 > 上限或文件数 > `5000` | 检查环境变量上限或数据条目 |
| `422` | `sha256_mismatch` | commit 校验发现损坏文件 | 服务端已将损坏文件清零，板端重试只重传 `bad_files` |
| `502` | `ops_auth` / `ops_config` / `ops_error` | 采集单中转凭证失效、缺证书/令牌或下游拒单 | 用 `ingest tasks <设备名>` 排查中转凭证与设备登记 |
| `503` | `overloaded` / `busy` / `ops_unavailable` | 上传并发超限、OTA 并发下载满额或下游不可达且无缓存 | 板端按 `Retry-After` 自动退避重试 |
| `507` | `insufficient_storage` | 磁盘剩余空间低于 `INGEST_MIN_FREE_BYTES` | 清理或扩容磁盘，或适当调低 `INGEST_MIN_FREE_BYTES` 后重启 |

---

## 第二部分：从零部署与板端通车教程

从拿到离线部署包到第一台采集板测试连通，标准部署流程共 6 步，全程可完全离线完成：

![接收服务从零部署到板端通车 6 步标准流程](images/zh/ingest_03_deploy_workflow.png)

### 2.1 环境要求与离线部署包校验

#### 宿主机与网络要求

| 项目 | 最低要求与建议 |
|---|---|
| **CPU 架构与系统** | `x86_64`（amd64）；支持任意现代 Linux（Ubuntu 22.04/24.04、Debian 12 等，安装 Docker Engine + Docker Compose v2）或 **群晖 Synology NAS（DSM 7.2+，安装 Container Manager）** |
| **内存与 CPU** | 最低 2 核 / 2 GiB 内存；多台板子并发上传并开启 `INGEST_VERIFY_JOBS=2` 时建议 4 核 / 4 GiB 及以上 |
| **存储空间** | 建议使用大容量数据卷或 RAID 阵列；注意 **当前磁盘剩余空间必须大于 `INGEST_MIN_FREE_BYTES`**（默认 `2TiB`；小容量测试机或 4 TB 以下服务器请先调小，例如 `200GiB`），否则首次上传会直接返回 `507` |
| **网络与端口** | 服务器需配置 **静态局域网 IP**（或固定内网域名），与采集板有线网口或 USB Wi-Fi 所在网段三层互通，并放行 **TCP `8444`** 端口 |

#### 离线部署包组成与校验

联系售后领取对应版本的 3 个离线部署文件：

| 文件 | 内容说明 |
|---|---|
| `images-<版本>.tar` | 离线 Docker 镜像归档（`revohuman-ingest:<版本>`，`x86_64`） |
| `project-<版本>.tar` | 项目骨架：`compose.yaml` 与预置属主 `1000:1000` 的空 `state/` 目录 |
| `SHA256SUMS-<版本>` | 以上两个归档文件的 SHA-256 校验清单 |

将 3 个文件拷贝到服务器临时目录（如 `/opt/bundles/` 或群晖 `/volume1/docker/_bundles/`），**部署前务必先校验完整性**：

```bash
cd /opt/bundles    # 群晖示例：cd /volume1/docker/_bundles
sha256sum -c SHA256SUMS-<版本>
```

确认两行均输出 **`OK`** 后，再根据服务器类型选择 **方案 A（通用 Linux）** 或 **方案 B（群晖 DSM 7.2）** 继续部署。

---

### 2.2 方案 A：通用 Linux（Ubuntu / Debian 等）Docker Compose 部署

以下步骤在目标 Linux 服务器上以 `root`（或 `sudo -i`）执行。示例目录统一放在 `/srv/revohuman` 与 `/opt/revohuman-ingest`（可按现场挂载点自行调整，只需保证与 `compose.yaml` 中宿主机路径一致）：

#### 步骤 1：创建持久化目录并设置 `1000:1000` 属主与权限

```bash
mkdir -p /srv/revohuman/datasets \
         /srv/revohuman/backup \
         /srv/revohuman/ota \
         /opt/revohuman-ingest

chown 1000:1000 /srv/revohuman/datasets /srv/revohuman/backup
chmod 0755 /srv/revohuman/datasets /srv/revohuman/ota
chmod 0700 /srv/revohuman/backup
```

> **安全铁律**：`state/` 与 `backup/` 存放根证书私钥 `ca.key` 和设备令牌哈希，**严禁建在 `datasets/` 目录内部**，也不要把 `datasets/` 以外的共享目录整盘挂进容器。

#### 步骤 2：导入离线镜像并解压项目包

```bash
docker load -i /opt/bundles/images-<版本>.tar

# 必须以 root 配合 --numeric-owner 解压，确保 state/ 属主为 uid/gid 1000
tar -xp --numeric-owner -f /opt/bundles/project-<版本>.tar -C /opt/revohuman-ingest
chown 1000:1000 /opt/revohuman-ingest/state
chmod 0750 /opt/revohuman-ingest/state
```

#### 步骤 3：修改 `compose.yaml` 中的宿主机路径与现场参数

编辑 `/opt/revohuman-ingest/compose.yaml`（完整模板与全部字段含义见第 2.4 节），重点修改以下四处：

1. **`volumes` 宿主机左侧路径**：将挂载源改为本机目录（`/srv/revohuman/datasets:/data/datasets`、`./state:/data/state`、`/srv/revohuman/backup:/data/backup`，如启用局域网 OTA 则保留 `/srv/revohuman/ota:/data/ota:ro`）。
2. **`INGEST_SAN`**：改为采集板访问这台服务器的真实静态 IP 或内网域名（多个值用英文逗号分隔，如 `"192.0.2.10,ingest.local"`）。
3. **`INGEST_NAME`**：改为便于现场识别的站点名称（如 `"Site-NAS-Ingest"`），板子点「测试连接」时会展示该名称。
4. **`INGEST_MIN_FREE_BYTES`**：确认为小于当前磁盘可用空间的安全余量（例如大容量盘留 `"2TiB"`，普通 Linux 服务器可改为 `"200GiB"`）。

#### 步骤 4：启动容器并检查首次自动初始化日志

```bash
cd /opt/revohuman-ingest
docker compose up -d
docker logs -f revohuman-ingest
```

首次启动时，容器入口会自动运行 `python3 -m ingest init`（生成 20 年根证书、5 年叶子证书并初始化 `ingest.db`；后续重启不会覆盖已有证书和数据库），随后启动 HTTPS 服务。日志中看到 **监听 `https://0.0.0.0:8444`**、**根证书 SHA-256 指纹** 以及 **`状态已备份到 /data/backup/ingest-…`** 后按 `Ctrl+C` 退出日志跟踪，并用 `docker ps` 确认容器状态变为 `Up ... (healthy)`。

#### 步骤 5：放行宿主机防火墙端口（TCP `8444`）

仅向采集板所在局域网网段开放 `8444/TCP`（以 `ufw` 为例，网段请替换为现场实际子网）：

```bash
ufw allow from 192.0.2.0/24 to any port 8444 proto tcp
ufw status
```

完成后直接跳至 [第 2.5 节](#25-导出根证书签发令牌冒烟验证与交付现场) 导出证书、签发令牌并完成冒烟验证。

---

### 2.3 方案 B：群晖 Synology NAS（DSM 7.2 Container Manager）部署

> **群晖执行 `root` 命令的两种方式**
> - **方式 1（推荐）**：管理员 SSH 登录 NAS 后执行 `sudo -i` 切为 `root`。
> - **方式 2（未开启 SSH 时）**：打开 DSM **「控制面板 → 计划任务 → 新增 → 触发的任务 → 用户定义的脚本」**，用户选择 **`root`**，把命令粘贴进任务设置并将输出重定向到日志，手动点「运行」一次后删除该任务。**注意：DSM 计划任务脚本文本中不要出现 `%` 字符**，否则 DSM 保存接口会返回 502。

#### 步骤 1：创建数据集与备份目录，并清除群晖继承 ACL（关键！）

群晖共享文件夹默认带有 Windows/SMB ACL 继承权限，**如果不清除 ACL，容器内的 `UID 1000` 通常无法写入，且落盘后的 `0444/0555` 只读锁定也会失效**。请仅对以下专用子目录执行 `synoacltool -del`（不要修改顶层共享本身）：

```bash
# 1. 数据集落盘子目录（目录名禁止以 @、.、# 开头）
mkdir -p /volume1/dataset/revohuman
synoacltool -del /volume1/dataset/revohuman
chown 1000:1000 /volume1/dataset/revohuman
chmod 0755 /volume1/dataset/revohuman

# 2. 状态自动备份目录（独立于数据集目录之外）
mkdir -p /volume1/revohuman/ingest-backup
synoacltool -del /volume1/revohuman/ingest-backup
chown 1000:1000 /volume1/revohuman/ingest-backup
chmod 0700 /volume1/revohuman/ingest-backup
```

> 若计划开启局域网 OTA 分发（见第 3.1 节），可顺手创建 `/volume1/revohuman/ota` 并在 DSM File Station 中给 `Everyone` 授予只读「读取」权限（应用到子文件夹和文件），以便通过 SMB 放入 `.hdxota` 后容器可读取。

#### 步骤 2：导入离线镜像并解压项目包

```bash
docker load -i /volume1/docker/_bundles/images-<版本>.tar

mkdir -p /volume1/docker/revohuman-ingest
# 必须以 root + --numeric-owner 解压，保持 state/ 属主为 1000:1000
tar -xp --numeric-owner -f /volume1/docker/_bundles/project-<版本>.tar -C /volume1/docker/revohuman-ingest

# 清除从 docker 共享继承的只读 ACL，防止普通 SMB 用户读到 state/pki/ca.key
synoacltool -del /volume1/docker/revohuman-ingest/state
chown 1000:1000 /volume1/docker/revohuman-ingest/state
chmod 0750 /volume1/docker/revohuman-ingest/state
```

> **私钥访问边界提示**：完成上述权限设置后，`state/` 与 `ingest-backup/` 仅对 Linux `uid 1000` 可读写，普通 NAS 账号通过 SMB 无法列出或读取。仅具有 NAS 最高管理员权限（如 SMB `admin users` 组、等同 `root`）的管理员可以访问，请妥善管理管理员账号权限。

#### 步骤 3：编辑 `compose.yaml`

编辑 `/volume1/docker/revohuman-ingest/compose.yaml`（完整字段见第 2.4 节），重点确认：

- **`INGEST_SAN`**：改为采集板访问这台 NAS 使用的静态 IP（如 `"192.0.2.10"`；多网卡或同时使用主机名时用英文逗号分隔）。
- **`INGEST_NAME`**：改为本站点名称（如 `"Site-NAS-Ingest"`）。
- **`INGEST_MIN_FREE_BYTES`**：确认小于当前存储卷剩余空间（默认 `"2TiB"`）。
- 若暂不开启局域网 OTA，可注释掉 `/data/ota:ro` 挂载与 `INGEST_OTA_DIR`。

#### 步骤 4：在 Container Manager 中启动项目

- **DSM 图形界面**：打开 **「Container Manager → 项目 → 新增」**，项目路径选择 `/volume1/docker/revohuman-ingest`，来源选择 **「使用现有的 docker-compose.yml」**，点击下一步完成后自动启动；
- **或命令行启动**：

```bash
cd /volume1/docker/revohuman-ingest && docker compose up -d
docker logs revohuman-ingest
```

确认日志中出现 **监听 `https://0.0.0.0:8444`**、**根证书 SHA-256 指纹** 与 **`状态已备份到 /data/backup/ingest-…`**。

#### 步骤 5：配置 DSM 防火墙放行 `TCP 8444`

打开 **「控制面板 → 安全性 → 防火墙 → 编辑规则 → 新增」**：

- **端口**：自定义 → 协议 `TCP` → 端口 `8444`；
- **来源 IP**：特定 IP → 填入采集板所在局域网子网（例如 `192.0.2.0 / 255.255.255.0`）；
- **操作**：允许。
- 将该规则拖动到 **「全部拒绝」规则之前** 并保存。

---

### 2.4 完整 `compose.yaml` 模板与环境变量速查表

#### 标准 `compose.yaml` 参考模板（通用 Linux 与群晖通用，按宿主机路径微调即可）

```yaml
services:
  revohuman-ingest:
    image: revohuman-ingest:1.0.14          # 与导入的离线镜像版本保持一致
    container_name: revohuman-ingest
    user: "1000:1000"
    ports:
      - "8444:8444"
    volumes:
      # 宿主机路径示例为通用 Linux；群晖请对应改为 /volume1/dataset/revohuman 等
      - /srv/revohuman/datasets:/data/datasets
      - ./state:/data/state
      - /srv/revohuman/backup:/data/backup
      # 可选：开启局域网整机 OTA 分发时取消注释（只读挂载）
      # - /srv/revohuman/ota:/data/ota:ro
    environment:
      # --- 存储与落点 ---
      INGEST_DATASETS: /data/datasets
      INGEST_STATE: /data/state
      INGEST_LAYOUT_LOCKED: "1"             # 默认锁定已落盘名称与序号，防下游同步产生重复/孤儿文件
      INGEST_BACKUP_DIR: /data/backup
      INGEST_BACKUP_KEEP: "14"              # 每日自动备份，默认保留最近 14 份
      # --- 网络、证书与站点标识 ---
      INGEST_PORT: "8444"
      INGEST_SAN: "192.0.2.10"              # 必填：板子访问用的服务器 IP / 域名（多个逗号分隔）
      INGEST_NAME: "Site-NAS-Ingest"        # 板端「测试连接」时显示的接收服务名称
      INGEST_DEVICE_TYPE_PREFIX: "revohuman"
      INGEST_UTC_OFFSET: "+08:00"           # 数据集目录名中 <MMDD> 使用的时区
      # --- 容量与并发限制 ---
      INGEST_MAX_EPISODE_BYTES: "64GiB"
      INGEST_MIN_FREE_BYTES: "2TiB"         # 磁盘剩余低于此阈值返回 507 暂停接收，请按实际容量调整
      INGEST_MAX_PUT_BYTES: "64MiB"
      INGEST_MAX_FILES: "5000"
      INGEST_PER_DEVICE: "2"
      INGEST_GLOBAL: "8"
      INGEST_COMMIT_WAIT_S: "30"
      # --- 可选扩展 1：局域网整机 OTA 分发（与上方 /data/ota:ro 挂载配对启用） ---
      # INGEST_OTA_DIR: /data/ota
      # INGEST_OTA_DOWNLOADS: "3"
      # INGEST_OTA_SETTLE_S: "60"
      # --- 可选扩展 2：下游数据平台采集单中转（需先在 state/ 放置凭证文件，见第 3.2 节） ---
      # INGEST_OPS_URL: "https://192.0.2.10:8443"
      # INGEST_OPS_TOKEN_FILE: /data/state/ops_edge.token
      # INGEST_OPS_CA: /data/state/ops_ca.crt
      # INGEST_OPS_TIMEOUT_S: "5"
    restart: unless-stopped
```

#### 全部环境变量速查表

> 容量型变量均支持纯字节数字或 `KiB` / `MiB` / `GiB` / `TiB` 单位。

| 环境变量 | 默认值 | 说明与注意事项 |
|---|---|---|
| `INGEST_DATASETS` | `/data/datasets` | 正式数据集落盘根目录（容器内路径，需 `uid 1000` 可读写） |
| `INGEST_STATE` | `/data/state` | 状态库 `ingest.db` 与 `pki/` 目录；**严禁位于 `INGEST_DATASETS` 内** |
| `INGEST_LAYOUT_LOCKED` | `1` | 落点锁定开关：`1` 禁止改名/搬动已落盘数据集与文件；仅全新未对接下游的实验目录可设 `0` |
| `INGEST_BACKUP_DIR` | （空，不开启） | 自动状态备份目录；**严禁位于 `INGEST_DATASETS` 内**，推荐启用 |
| `INGEST_BACKUP_KEEP` | `14` | 自动备份保留份数（启动时先备 1 份，之后按周期自动滚动） |
| `INGEST_BACKUP_EVERY_S` | `86400` | 自动备份间隔（秒），默认 24 小时 |
| `INGEST_BIND` | `0.0.0.0` | 容器内监听地址 |
| `INGEST_PORT` | `8444` | 容器内 HTTPS 监听端口 |
| `INGEST_SAN` | （必填） | 服务端叶子证书 SAN（IP 或域名，多个用英文逗号分隔）；修改后执行 `renew-leaf` 并重启 |
| `INGEST_NAME` | `RevoHuman 接收服务` | `GET /whoami` 返回的站点名称，显示在板端「接收服务」卡片上 |
| `INGEST_DEVICE_TYPE_PREFIX` | `revohuman` | 数据集目录名前缀（`<前缀>_<采集档>_…`） |
| `INGEST_UTC_OFFSET` | `+08:00` | 计算目录日期 `<MMDD>` 所用的时区偏移（`±HH:MM`） |
| `INGEST_MAX_EPISODE_BYTES` | `64GiB` | 单条 Episode 允许上传的最大总字节数 |
| `INGEST_MIN_FREE_BYTES` | `2TiB` | 磁盘最低保留余量；低于该值返回 `507 insufficient_storage` 暂停接收 |
| `INGEST_MAX_PUT_BYTES` | `64MiB` | 单个 `PUT` 请求体最大字节数 |
| `INGEST_MAX_FILES` | `5000` | 单条 Episode 清单允许的最大文件数 |
| `INGEST_PER_DEVICE` | `2` | 单台采集板最大并发 `PUT` 数 |
| `INGEST_GLOBAL` | `8` | 全服务最大并发 `PUT` 总数 |
| `INGEST_COMMIT_WAIT_S` | `30` | `POST /commit` 同步等待核对完成的秒数，超时返回 `202 verifying` |
| `INGEST_IO_TIMEOUT_S` | `120` | 单连接读写超时（秒） |
| `INGEST_VERIFY_JOBS` | `2` | 后台并发执行 SHA-256 核对的线程数 |
| `INGEST_MAX_CONNECTIONS` | `64` | 最大同时保持的 TCP/TLS 连接数 |
| `INGEST_LOG_LEVEL` | `INFO` | 日志级别（`DEBUG` / `INFO` / `WARNING` / `ERROR`） |
| `INGEST_OTA_DIR` | （空，关闭） | 局域网整机 OTA 包目录（建议只读挂载 `/data/ota:ro`） |
| `INGEST_OTA_DOWNLOADS` | `3` | 同时下载 OTA 整机包的最大采集板数 |
| `INGEST_OTA_SETTLE_S` | `60` | 新拷入 `.hdxota` 文件的静默等待秒数，防下发半截文件 |
| `INGEST_OPS_URL` | （空，关闭） | 下游数据平台采集单服务地址（仅接受 `https://`） |
| `INGEST_OPS_TOKEN_FILE` | `<INGEST_STATE>/ops_edge.token` | 下游数据平台采集端令牌路径（`0600`，`1000:1000`）；**严禁位于 `INGEST_DATASETS` 内** |
| `INGEST_OPS_CA` | `<INGEST_STATE>/ops_ca.crt` | 下游数据平台根证书路径（`0644`） |
| `INGEST_OPS_TIMEOUT_S` | `5` | 请求下游数据平台的超时时间（秒） |

---

### 2.5 导出根证书、签发令牌、冒烟验证与交付现场

#### 1. 导出根证书 `ca.pem` 并记下 SHA-256 指纹

```bash
docker exec revohuman-ingest python3 -m ingest ca > ./ca.pem
```

该命令会把公开根证书保存到 `./ca.pem`，同时在终端标准错误输出 **根证书 SHA-256 指纹**。请将该指纹连同 `ca.pem` 一起发给现场，用于板端导入后逐段核对。

#### 2. 为每台采集板签发专属令牌

让现场按 [接收服务配置](receiving-service_zh.md) 第 2.1 节抄录每块板子的 **本机编号**（如 `RevoHuman-DEMO0001`），然后逐台执行：

```bash
# 自动顺延分配下一个未用过的设备名（如 Revohuman_1、Revohuman_2…）
docker exec revohuman-ingest python3 -m ingest issue RevoHuman-DEMO0001

# 或首次接入时显式指定工位编号
docker exec revohuman-ingest python3 -m ingest issue RevoHuman-DEMO0001 --name Revohuman_1

# 查看全部已登记设备与设备名对照表（--json 可直接同步给下游数据平台登记）
docker exec revohuman-ingest python3 -m ingest list
docker exec revohuman-ingest python3 -m ingest list --json
```

> **令牌安全提醒**：`rvh_…` 令牌明文 **只在此刻显示一次**，请立即通过私密渠道交付给对应板子的现场管理员，切勿发在公共群聊或文档中。若遗失或泄露，再次执行 `issue <本机编号>` 即可生成新令牌并即时作废旧令牌。

#### 3. 使用 `curl` 做端到端冒烟验证（无需录制假数据）

在任意可访问局域网的运维电脑上执行：

```bash
curl --cacert ./ca.pem \
     -H "Authorization: Bearer rvh_这里替换为刚签发的令牌" \
     https://192.0.2.10:8444/api/ingest/v1/whoami
```

返回类似如下 `HTTP 200` JSON，且 `space_ok` 为 `true`，即证明 **网络、防火墙、HTTPS 证书链、令牌认证与磁盘空间均已就绪**：

```json
{
  "device_id": "RevoHuman-DEMO0001",
  "server_time": "2026-12-24T02:30:00.123Z",
  "server_time_ms": 1798079400123,
  "space_ok": true,
  "server_version": "1.0.14",
  "name": "Site-NAS-Ingest"
}
```

#### 4. 交付现场清单与板端联调确认

将下表三项资料交付现场管理员，按配套手册 [接收服务配置](receiving-service_zh.md) 在采集板网页完成录入与测试连接：

| 交付项 | 内容示例 | 传递安全级别 |
|---|---|---|
| **接收服务地址** | `https://192.0.2.10:8444`（必须与 `INGEST_SAN` 完全一致） | 内部公开 |
| **根证书与指纹** | `ca.pem` 文件 + `ingest ca` 打印的 SHA-256 指纹 | 内部公开（仅含公钥） |
| **每板专属令牌** | `RevoHuman-DEMO0001 → rvh_…`（严格按本机编号一一对应） | **私密传递，禁止混发或外泄** |

板端配置保存并自动测通后，采集板 **「更多设置 → 数据上传 → 接收服务」** 卡片将呈现如下蓝色 **「已连接」** 状态，并显示站点名称、根证书指纹与板钟偏差：

![采集板成功接入接收服务后的卡片状态示例](images/zh/20_ingest_card.png)

> **切勿录制假数据试传**：只要上述 `curl /whoami` 与板端「测试连接」通过，通道即完全可用；任何正式上传的数据都会直接进入生产数据集目录。

---

## 第三部分：可选扩展、日常运维、备份恢复、升级与排障

### 3.1 开启局域网整机 OTA 分发（可选）

如果采集现场无外网，或希望统一管控多块板子的整机版本，可在接收服务上开启局域网 OTA 货架，让所有已接入板子直接从接收服务下载安装整机升级包（`.hdxota`）。

1. **挂载只读目录并开启环境变量**：
   - 在 `compose.yaml` 中取消注释 `/srv/revohuman/ota:/data/ota:ro`（群晖为 `/volume1/revohuman/ota:/data/ota:ro`）与 `INGEST_OTA_DIR: /data/ota`、`INGEST_OTA_DOWNLOADS: "3"`，然后重建启动容器（`docker compose up -d`）。
   - **群晖权限注意**：通过 SMB 向 `ota/` 拷贝升级包时，确保 `ota/` 目录对 `Everyone` 具有「读取」权限（应用到子文件夹和文件），否则容器内 `uid 1000` 无法读取新放入的文件。
2. **发布与撤回规则**：
   - **发布**：直接将售后提供的整机升级包（原文件名 `humandex-<版本>.hdxota`）拷入宿主机 `ota/` 目录，等待 **60 秒静默期**（`INGEST_OTA_SETTLE_S`，防止拷贝未完即被板子拉取）后自动生效。
   - **撤回**：直接从 `ota/` 目录删除对应 `.hdxota` 文件即可即时撤回。
   - **安全校验**：安装包真伪由采集板使用内置出厂公钥验签；服务端仅解析包内 `manifest.json`（只认整机线 `backend`），自动按版本号取最新版提供给板子，不向更高版本板子推送降级包。
3. **巡检已发布包列表**：

```bash
docker exec revohuman-ingest python3 -m ingest ota
```

该命令会列出当前全部有效整机包（最新版本排第一），以及目录中未被识别的文件及其具体原因。板端每小时自动检查一次，也可在 **「设备诊断 → 软件与外设升级 → 整机系统升级」** 点击 **「检查更新」** 立即拉取。

---

### 3.2 开启下游数据平台采集单中转（可选）

如果现场部署了支持 RevoHuman 采集单协议的下游数据平台，接收服务可作为安全代理，统一代管全部采集板的采集单拉取（`GET /tasks`）与目标条数回写（`POST /tasks/{code}/target`）——**采集板全程只需连接收服务，无需直接暴露下游数据平台给采集网段**。

1. **安装下游凭证至 `state/` 目录**（务必以 `root` 本机拷贝，切勿经 SMB 明文中转，且 **绝不拷贝下游 CA 的私钥**）：

```bash
S=/opt/revohuman-ingest/state   # 群晖示例：/volume1/docker/revohuman-ingest/state
install -o 1000 -g 1000 -m 0600 /path/to/data-platform/ops_edge.token "$S/ops_edge.token"
install -o 1000 -g 1000 -m 0644 /path/to/data-platform/ops_ca.crt     "$S/ops_ca.crt"
ls -l "$S/ops_edge.token" "$S/ops_ca.crt"
```

   - 下游平台若轮换了令牌，只需覆盖更新 `ops_edge.token`，**无需重启接收服务**（每次请求实时读取）。
2. **确认设备登记一致**：在下游数据平台的设备表中，按 `ingest list --json` 登记每台设备的 `Revohuman_N` 名称，确保两边名称完全一致。
3. **启用 `INGEST_OPS_URL` 并重启容器**：
   - 在 `compose.yaml` 中取消注释 `INGEST_OPS_URL: "https://<下游平台地址>:<端口>"`（仅支持 `https://`），重新执行 `docker compose up -d`。
   - **同机部署防火墙提示**：若下游数据平台与接收服务运行在同一台宿主机/NAS 上，需确保宿主机防火墙放行 Docker 网桥网段（如 `172.16.0.0/12`）访问下游平台的 HTTPS 端口，否则会报连接超时。
4. **命令行验证中转链路**：

```bash
docker exec revohuman-ingest python3 -m ingest tasks Revohuman_1
docker exec revohuman-ingest python3 -m ingest tasks Revohuman_1 --json
```

   - 正常输出应带有 **「（实时）」** 标记与该设备当前有效的采集单。
   - 若下游平台临时维护或网络抖动，接收服务会自动向板端返回上次缓存（保存在 `state/orders/<设备号>.json`，并标注 `stale: true`），保障采集现场不断采；但修改目标条数必须实时连通下游平台才允许生效。

---

### 3.3 日常运维命令（CLI）速查表

所有管理操作均通过容器内 CLI 执行，命令前缀统一为：

```bash
docker exec revohuman-ingest python3 -m ingest <子命令>
```

| 分类 | 子命令 | 用途说明 |
|---|---|---|
| **设备与证书** | `ca [--out 文件]` | 导出根证书 `ca.pem` 并在屏幕打印 SHA-256 指纹 |
| **设备与证书** | `issue <本机编号> [--name Revohuman_N] [-q]` | 签发设备令牌（自动吊销旧令牌；新设备省略 `--name` 自动顺延编号；`-q` 仅输出令牌串） |
| **设备与证书** | `name <本机编号> <Revohuman_N>` | 仅登记设备名；收过数据后不可改名，已用名不复用 |
| **设备与证书** | `revoke <本机编号>` | 立即吊销该设备当前令牌（板端下次请求即获 `401`） |
| **设备与证书** | `list [--json]` | 查看所有设备、设备名、令牌前 8 位提示、最后活跃时间与 IP；`--json` 输出纯对照表 |
| **设备与证书** | `renew-leaf` | 使用现有根 CA 重签 5 年叶子证书（修改 `INGEST_SAN` 后执行并重启容器；板端免重导） |
| **状态与审计** | `datasets` | 汇总全部数据集、已分配序号数与已到齐条数 |
| **状态与审计** | `episodes [--state <状态>] [--device <编号>]` | 按状态（如 `conflict`、`receiving`、`done`）或设备检索条目 |
| **状态与审计** | `events [--episode <id>] [--device <编号>]` | 查看新建、续传、commit、冲突、拒绝、OTA 下载与取单等完整审计事件 |
| **状态与审计** | `clock-report [--all]` | 巡检目录日期未经校正（`uncorrected`）的已到齐条目；加 `--all` 查看全部条目校钟情况 |
| **数据维护** | `discard <episode_id> [--final]` | 将半截或冲突目录移入 `.discarded/` 并标记丢弃；加 `--final` 连同正式目录一起移出（不回收序号） |
| **数据维护** | `refresh-stats [--dataset <名>]` | 重新计算并写入 `duration.json` 与 `.sources.json`（日常落盘自动维护，一般仅异常修复时使用） |
| **数据维护** | `archive-root <标签>` | 切换至全新数据集根目录前，将旧根目录记录整体归档，使新根目录序号从 0 重新分配 |
| **数据维护** | `adopt <episode_id>` | 将已归档旧目录中的指定条目先移至 `<新根目录>/.adopt_<id>/`，再由该命令按现行规则原子收回并分配新号 |
| **数据维护** | `relabel [--dry-run]` | 按现行命名规则检查历史条目并补全回执 `clock` 字段（落点锁定时只补回执、不移动目录） |
| **数据维护** | `relayout [--dry-run]` | 迁移早期旧目录布局或规范化旧 `.mcap` 文件名（落点锁定时仅允许 `--dry-run` 预演） |
| **备份与扩展** | `backup` | 立即执行一次状态在线热备到 `INGEST_BACKUP_DIR` |
| **备份与扩展** | `ota` | 检查局域网 OTA 目录中当前可见的整机包、最新排序与被忽略文件原因 |
| **备份与扩展** | `tasks <本机编号或设备名> [--json]` | 实时检查某台板子调用 `GET /tasks` 将拿到的采集单（下游不可达时显示缓存结果） |

---

### 3.4 自动备份与灾备恢复

#### 内置自动备份机制

配置 `INGEST_BACKUP_DIR` 后，服务在 **每次启动时立即备份 1 份，之后每 24 小时自动备份 1 份**，滚动保留最近 `14` 份（`INGEST_BACKUP_KEEP`）。每份备份目录形如 `<备份目录>/ingest-<UTC时间>/`（目录 `0700`、文件 `0600`、属主 `1000:1000`），包含以下三项核心状态：

- `ingest.db`：SQLite 在线一致性快照（含所有设备登记、令牌哈希、条目与事件账本）；
- `pki/`：私有根证书与私钥（`ca.pem`、`ca.key`）及服务端叶子证书；
- `devices.json`：全站设备名 ↔ 本机编号快照。

> **最核心的资产是 `pki/ca.key`**：若同时丢失 `state/pki/ca.key` 与所有备份，只能重新生成新的根证书，**现场全部采集板都必须重新导入新的 `ca.pem`**。
> **防整卷损坏建议**：内置备份与 `state/` 若位于同一块磁盘或存储卷，可防范误删、库损坏与升级失误，但无法抵御整卷硬件损坏。建议定期使用群晖 **Hyper Backup**、Linux `rsync` 或异地备份工具将 `backup/` 加密同步至另一台独立存储设备，并保持同等严格的访问权限。

#### 状态灾难恢复步骤

当发生 `state/` 误删或数据库损坏需要从备份恢复时：

```bash
# 1. 停止接收服务容器
cd /opt/revohuman-ingest && docker compose stop

# 2. 选取最近一份完好备份，恢复 ingest.db 与 pki/（请替换为实际备份时间戳）
BACKUP=/srv/revohuman/backup/ingest-20261224T020000Z
cp -a "$BACKUP/ingest.db" ./state/ingest.db
rm -rf ./state/pki && cp -a "$BACKUP/pki" ./state/pki

# 3. 校正属主与严格权限
chown -R 1000:1000 ./state
chmod 0750 ./state
chmod 0600 ./state/ingest.db ./state/pki/ca.key

# 4. 重新启动容器并检查日志
docker compose up -d
docker logs revohuman-ingest
```

---

### 3.5 平滑升级、证书轮换与版本回退

#### 日常平滑升级（板端零改动）

升级接收服务版本时，`state/`（证书、令牌、数据库）与 `datasets/`（历史数据）均保持原样，**所有已接入采集板无需任何操作**：

```bash
# 1. 校验并载入新版离线镜像
sha256sum -c SHA256SUMS-<新版本>
docker load -i images-<新版本>.tar

# 2. 解出新版 compose.yaml 到临时目录并与现有配置做差异对比
mkdir -p /tmp/ingest-new
tar -xp --numeric-owner -f project-<新版本>.tar -C /tmp/ingest-new compose.yaml
diff -u /opt/revohuman-ingest/compose.yaml /tmp/ingest-new/compose.yaml
```

根据差异将新版 `compose.yaml` 中新增字段合并到现有配置，或更新现有 `compose.yaml` 中的 `image:` 版本号，随后重建启动：

```bash
cd /opt/revohuman-ingest
docker compose up -d
docker logs revohuman-ingest
```

（群晖 Container Manager 用户在更新 `compose.yaml` 后，进入 **「项目 → 停止 → 构建/启动」** 即可。）

#### 变更服务器 IP / 域名（更新 `INGEST_SAN`）

若服务器更换了局域网 IP 或新增内网域名：

1. 修改 `compose.yaml` 中的 `INGEST_SAN`（如 `"192.0.2.10,192.0.2.20"`）并执行 `docker compose up -d` 让新环境变量生效；
2. 用同一根 CA 重签叶子证书并重启容器：

```bash
docker exec revohuman-ingest python3 -m ingest renew-leaf
docker restart revohuman-ingest
```

3. 仅需在采集板 **「接收服务 → 修改」** 中更新为新地址即可，**无需重新导入 `ca.pem`**。

#### 紧急版本回退

建议保留上一个稳定版本的本地 Docker 镜像一段时间不要急着 `docker rmi`。如需回退，只需将 `compose.yaml` 中的 `image:` 改回旧版本号并重启容器（`docker compose up -d`）。若涉及跨版本新增数据结构，回退前请先查看对应版本发布说明，并优先做好一次 `ingest backup`。

---

### 3.6 常见故障排查对照表

| 现象或报错 | 常见原因 | 排查与解决办法 |
|---|---|---|
| 容器启动失败或反复重启 | `INGEST_SAN` 未填写；`state/`、`datasets/` 或 `backup/` 属主不是 `1000:1000`；群晖未清除继承 ACL；或误把 `state/` / `backup/` 放进了 `datasets/` 内部 | 执行 `docker logs revohuman-ingest` 查看首行错误提示；按第 2.2 / 2.3 节检查目录隔离、属主 `1000:1000` 及群晖 `synoacltool -del` |
| 板端测试连接报「连不上 / 超时」 | 宿主机防火墙未放行 `TCP 8444`；采集板仅开了自身热点未接局域网；或跨网段路由不通 | 先在同网段电脑用 `curl --cacert ca.pem .../whoami` 验证服务端与防火墙；再按 [接收服务配置](receiving-service_zh.md) 检查板端有线/USB Wi-Fi 网络 |
| 板端报「服务端证书不是这张根证书签发的」 | 导入了其他服务器的 `ca.pem`，或地址填成了不在 `INGEST_SAN` 中的 IP / 域名 | 用 `ingest ca` 核对指纹；如地址未包含在 `INGEST_SAN` 中，修改 `compose.yaml` 后执行 `renew-leaf` 并重启 |
| 板端报「证书尚未生效或已过期」 | 采集板系统时间慢于服务器 7 天以上（超出了叶子证书前倒 7 天宽限期） | 让采集板接入可对时网络后 **「重启整台设备」** 一次即可自动校准时钟 |
| 板端报 `401 token_invalid` / `token_revoked` | 令牌输错，或管理员已重签/吊销该设备令牌 | 用 `ingest list` 检查设备与令牌前 8 位提示；必要时重新 `issue` 并在板端「修改」录入新令牌 |
| 上传报 `507 insufficient_storage` | 宿主机存储卷剩余空间低于 `INGEST_MIN_FREE_BYTES`（默认 `2TiB`） | 清理或扩容磁盘；若本身为中小容量服务器，调低 `compose.yaml` 中的 `INGEST_MIN_FREE_BYTES` 后重建启动 |
| 条目卡在 `conflict` 无法上传 | 该 `episode_id` 已有正式目录或旧记录与本次清单不一致 | 执行 `ingest episodes --state conflict` 查看 `reason`；确认需重传时执行 `ingest discard <id>`（如正式目录冲突加 `--final`）后由板端重传 |
| 数据集目录名出现 `RevoHuman-XXXXXXXX` 而非 `Revohuman_N` | 该设备只签发了令牌或数据入库前未登记设备名 | 执行 `ingest name <本机编号> Revohuman_N` 后，新数据将使用标准设备名 |
| 采集板更换了主板或有线网卡 | 本机编号绑定有线网口 MAC，换板后视为全新设备 | 对新本机编号执行 `ingest issue <新编号>` 获取新工位号，并同步 `ingest list --json` 给下游平台 |
| 无法修改已落盘的数据集名、序号或文件名 | 处于默认 **落点锁定（`INGEST_LAYOUT_LOCKED=1`）** 状态，防止下游增量同步产生重复/孤儿对象 | 正常保护机制；如需彻底替换单条问题数据，使用 `ingest discard <id> --final` 移出，并通知下游平台清理已同步的旧副本 |
| 数据集目录日期 `<MMDD>` 与实际录制日期不符 | 录制当次开机板子未连网也未开过网页，未测到有效板钟偏移 | 查看对应 `receipt.json` 的 `clock` 字段并用 `ingest clock-report` 核对；确保采集板开机连网对时即可避免 |
| 局域网 OTA 放了新包但板子搜不到 | 刚拷入不足 60 秒静默期；容器对 `ota/` 无读取权限；或包文件名/产品线不符 | 等满 60 秒后执行 `ingest ota` 查看服务端识别状态与报错原因；群晖检查 `ota/` 的读取权限 |
| 板端取不到采集单或显示「缓存」 | `ops_edge.token` / `ops_ca.crt` 缺失或过期（`502 ops_auth`/`ops_config`）；下游设备表未登记 `Revohuman_N`（`502 ops_error`）；或同机 Docker 网桥被防火墙拦截（超时 / `stale`） | 执行 `ingest tasks <设备名>` 直接定位实时原因，并结合 `ingest events --device <本机编号>` 查看最近中转记录 |
