# RevoHuman Edge Data Collection · Quick Start (v1.0.5)

This guide is written for field operators and site administrators. It covers the complete **RevoHuman Edge v1.0.5** workflow—from power and network connection, first-run registration, the Device Diagnostics workbench and OTA updates, base-station calibration and pre-flight checks, multi-view recording and review, post-recording QC, 3D replay, parallel export, and receiving-service upload, to Developer Mode and troubleshooting.

> **What's New in v1.0.5 (Must-Read When Upgrading)**
> - **All-new light-theme multi-view workbench**: both *Device Diagnostics* and the *Collection* page use a redesigned light-theme multi-view layout that adapts cleanly to desktop and mobile screens. *Device Diagnostics* now supports live **Raw 6DoF** tracking even before base-station calibration.
> - **Cloud Online Updates (System + Gloves + Headset)**: at the top of *Software & peripheral updates*, boards with internet access can check and download updates directly for the Edge System, Bimanual Gloves, and EGO Headset, paired with dual **System Upgrade** and **Peripheral Firmware** tabs below.
> - **Unified Base Station & Tracker Workbench + manual-start calibration**: station management and calibration are unified into a single workbench modal; base-station calibration **no longer auto-starts after a countdown**—it starts only when all required Trackers are online and you click **Calibrate base stations**, and **automatically locks zero** once geometry calibration finishes. If calibration stalls at 90%, the UI tells you which base station is incomplete and why.
> - **Headset left-eye green-outline check & hourly checks**: on *Hands + head EGO*, a left-eye green-outline check runs after base-station calibration and every hour thereafter (3 consecutive mismatches allow continuing while logging the mismatch); other profiles require hourly recalibration. Admins can toggle **Hourly scheduled check** on/off anytime in **Developer Mode**.
> - **Finger check**: before the first recording after boot—or after a glove reconnects or power-cycles—a 5-step pinch check runs against the live 3D bimanual hand model. If any finger fails to align, you can still continue collecting with episodes flagged as finger-check-not-passed.
> - **Improved recording fault tolerance & headset voice alerts**: during EGO collection, the headset plays voice alerts on Tracker loss, encoder no-reading stops, or invalid poses. Tracker loss during recording no longer aborts the episode; when an episode ends with an invalid pose, encoder stop, or minor write drop, you can **choose to Keep or Delete/Discard** (after reviewing it) instead of forced deletion.
> - **Faster parallel export & richer metadata**: EGO pull, transcoding, and packaging run in parallel (up to 2 episodes concurrently). Exported and uploaded data include **left and right glove serial numbers**; exported data also includes **per-frame alignment and time offset between the head camera and left/right wrist cameras** alongside the updated finger-sleeve 3D hand geometry.

**Contents**

- [0. Power Requirements & Connecting to the Board](#0-power-requirements--connecting-to-the-board)
- [1. First Run: Workstation Registration & Daily Sign-In](#1-first-run-workstation-registration--daily-sign-in)
- [2. Device Diagnostics Workbench, Network, Restart & OTA Updates](#2-device-diagnostics-workbench-network-restart--ota-updates)
  - [2.1 Multi-View Device Diagnostics & Mobile Adaptation](#21-multi-view-device-diagnostics--mobile-adaptation)
  - [2.2 Viewing Uncalibrated Raw 6DoF Tracker Signals](#22-viewing-uncalibrated-raw-6dof-tracker-signals)
  - [2.3 Network Settings (Hotspot Read-Only & USB Wi-Fi Setup)](#23-network-settings-hotspot-read-only--usb-wi-fi-setup)
  - [2.4 Two-Scope Restart (Collection Program vs Whole Device)](#24-two-scope-restart-collection-program-vs-whole-device)
  - [2.5 Software & Peripheral Updates (Cloud / Receiving Service / Offline OTA / Firmware)](#25-software--peripheral-updates-cloud--receiving-service--offline-ota--firmware)
- [3. Tasks, Calibration, Pre-Flight Checks & Multi-View Collection](#3-tasks-calibration-pre-flight-checks--multi-view-collection)
  - [3.1 Local Tasks, Collection Orders, Merge into Order & Adjust Limit](#31-local-tasks-collection-orders-merge-into-order--adjust-limit)
  - [3.2 First Visit to Collection & the Unified Base Station & Tracker Workbench](#32-first-visit-to-collection--the-unified-base-station--tracker-workbench)
  - [3.3 Base Stations (Registering, Blink to Identify & Changing Channels)](#33-base-stations-registering-blink-to-identify--changing-channels)
  - [3.4 Base-Station Geometry Calibration & Automatic Zero Lock](#34-base-station-geometry-calibration--automatic-zero-lock)
  - [3.5 Headset Projection (Green Outline) Check & Hourly Checks](#35-headset-projection-green-outline-check--hourly-checks)
  - [3.6 Finger Check (First Collection After Boot & Glove Reconnect)](#36-finger-check-first-collection-after-boot--glove-reconnect)
  - [3.7 Tactile Tare](#37-tactile-tare)
  - [3.8 Multi-View Collection Ready, Recording, Voice Alerts & Review](#38-multi-view-collection-ready-recording-voice-alerts--review)
  - [3.9 Troubleshooting During Collection](#39-troubleshooting-during-collection)
- [4. Quality Check, Data Management, 3D Replay, Export & Upload](#4-quality-check-data-management-3d-replay-export--upload)
  - [4.1 Automatic Quality Check & Keep / Discard Decisions](#41-automatic-quality-check--keep--discard-decisions)
  - [4.2 Data Management & Pulling Data on Headsets](#42-data-management--pulling-data-on-headsets)
  - [4.3 3D & Multi-View Replay](#43-3d--multi-view-replay)
  - [4.4 Parallel Export & Exported Data Contents](#44-parallel-export--exported-data-contents)
  - [4.5 Uploading to the Receiving Service & Managing the Upload Queue](#45-uploading-to-the-receiving-service--managing-the-upload-queue)
- [5. More Settings, Developer Mode & Features in Development](#5-more-settings-developer-mode--features-in-development)

---

## 0. Power Requirements & Connecting to the Board

> **Power supply requirement**: always power the board with the supplied **official 5V/5A power supply**. Video encoding/decoding runs at full load during export, transcoding, and upload; power banks or low-power adapters can cause sudden power loss, resets, or automatic upload pauses by the power guard.

You can access the board's web console either over **Ethernet** or over the board's **5 GHz Wi-Fi hotspot**. **Always use Ethernet for first-time setup, exporting data, and running system migrations.**

### Option A: Over Ethernet (Recommended for First Setup & Data Export)

1. Connect your computer directly to the board's Ethernet port with a network cable.
2. Configure your computer's wired adapter to a **manual (static) IPv4** address:
   - **IP address**: `192.168.88.10` (or any unused address in `192.168.88.x` other than `.5`)
   - **Subnet mask**: `255.255.255.0`
   - **Gateway and DNS**: leave blank
   - Note: the board's Ethernet port has a fixed IP (`192.168.88.5`) and does not run a DHCP server for directly connected computers.
3. Open `http://192.168.88.5:8010` in a browser.

### Option B: Over the 5 GHz Wi-Fi Hotspot (Convenient for Phones & Laptops)

1. Connect over Ethernet once as above and note the hotspot SSID (starts with `RevoHuman-`, e.g. `RevoHuman-DEMO0001`) and password shown in the console header or under **Device Diagnostics → Network settings**.
2. Join that hotspot from your phone or laptop. From v1.0.4 onward, the hotspot broadcasts on **5 GHz**, so your client device must support 5 GHz Wi-Fi (boards updated from earlier releases keep the same SSID and password).
3. Open `http://192.168.50.1:8010` in a browser.

### Language & Responsive Layout

- Use the **中 / EN** switch in the top-right corner at any time to switch between Chinese and English (UI display only; recorded data and backend logs are unaffected).
- From v1.0.5, the entire console uses a light-theme responsive layout: desktop browsers show a full multi-view workbench with a collapsible sidebar, while phones automatically switch to a compact header and bottom navigation bar (see Sections 2.1 and 3.8).

---

## 1. First Run: Workstation Registration & Daily Sign-In

### 1.1 Workstation Registration

On a factory-fresh or database-purged board, the first visit opens **First run: workstation registration** (after a database purge, the title reads **Re-register the workstation** with the subtitle noting old workstation data was cleared; the steps are identical):

![First run: workstation registration screen](images/en/01_register.png)

Complete the three required fields:

| Field | Purpose & Guidance |
|---|---|
| **Local workstation name** | Identifies this physical station (e.g. `Demo Station` or `Station A-01`); displayed in Device Diagnostics and exported data metadata, and can be renamed later |
| **Operator web access password** | Minimum 6 characters; used by operators for daily web console sign-in (click the eye icon to verify input) |
| **Device admin password** | Minimum 6 characters; **for system administration and upgrades** (OTA install, receiving-service config, Developer Mode, password resets, log download, database purge). Keep it safe |

Click **Register and enter the console** to initialize the board and enter the console.

### 1.2 Daily Sign-In

Whenever you open the console from a new computer, phone, or cleared browser, **RevoHuman Web Console** prompts for operator sign-in:

![RevoHuman Web Console sign-in screen](images/en/02_auth.png)

1. Confirm the workstation name badge under the title so you know you are connected to the intended board.
2. Enter the **Operator web access password** and click **Enter console**.
3. The session token is stored locally on that browser, so closing and reopening the browser does not prompt again unless an administrator resets the access password in Developer Mode.

---

## 2. Device Diagnostics Workbench, Network, Restart & OTA Updates

Click **Device Diagnostics** in the top navigation bar to inspect hardware health, view live multi-sensor streams, configure networking, restart services, or manage software/firmware updates.

### 2.1 Multi-View Device Diagnostics & Mobile Adaptation

![Device Diagnostics light-theme multi-view workbench (desktop)](images/en/03_device.png)

The desktop workbench is organized into four areas:

1. **Top navigation bar**: switch between **Device Diagnostics**, **Collection Task**, **Data**, **Sim Demo**, and **More Settings**, plus the **中 / EN** language toggle on the right.
2. **Workstation status bar**:
   - Left: workstation name (click the pencil icon to rename) and live online status (`● Online` / `Online (warning)` / `Offline`).
   - Center: live **CPU**, **RAM**, **Storage**, and **Temp** meters (e.g. `54°C`; changes colour on high temperature or thermal throttling).
   - Right: quick-action buttons for **Network settings**, **System update** (shows a badge when an update is available), and **Restart**.
3. **Left *Peripherals* panel**:
   - Expand/inspect **RevoHuman bimanual capture device** (8 modules: Left/Right encoders, Left/Right tactile sensors, Left/Right wrist cameras, Left/Right Trackers) and **EGO headset** (2 modules: EGO preview, Head Tracker, plus live **headset battery %, charging status, and temperature**, e.g. `84% · charging · 34°C`).
   - Click **ⓘ** next to any item to inspect hardware details (such as glove serial numbers and firmware versions); click **Manage peripherals** to configure which peripheral groups are managed by this station.
4. **Right multi-view stage**:
   - Toggle individual panes (**EGO preview**, **Left wrist camera**, **Right wrist camera**, **Tracker Diag**, **Bimanual Encoders**, **Left tactile**, **Right tactile**), switch one-click layout presets (**All**, **Cameras Only**, **Hands + Tactile**, **Tracker**), or click **Collapse** to hide the left panel for maximum preview space.
   - **Updated 3D models**: the hand models now include **finger-sleeve geometry**, and both tactile panes render 241-point 3D heatmaps with live **Peak force (N)** readouts. Every pane supports maximize and close controls.

**Mobile adaptation**: when accessed on a phone over the 5 GHz hotspot (`http://192.168.50.1:8010`), Device Diagnostics automatically adapts to a thumb-friendly portrait layout with all live meters, peripheral rail, multi-view panes, and bottom navigation:

![Device Diagnostics light-theme workbench on mobile portrait screen](images/en/32_mobile_device.png)

### 2.2 Viewing Uncalibrated Raw 6DoF Tracker Signals

From v1.0.5, you can diagnose Tracker optical visibility even before base-station calibration. Use the tabs at the top of the Tracker pane:

- **Spatial 3D**: shows full calibrated 3D poses of the headset and bimanual finger-sleeve hands (switchable between *Base station* and *Camera* frames);
- **Raw 6DoF**: **works even before base-station geometry or zero calibration**—displays raw real-time 6DoF pucks for Left (`L`), Right (`R`), and Head (`H`) Trackers along with update rate (`120Hz`) and live base-station visibility dots (`• A • B`), making it immediate to tell optical/hardware issues apart from calibration issues;
- **Stations & Signal**: inspects station geometry status and provides direct access to the **Base Station & Tracker Workbench**.

![Raw 6DoF Tracker diagnostics tab (live even before calibration)](images/en/03b_device_raw_tracker.png)

### 2.3 Network Settings (Hotspot Read-Only & USB Wi-Fi Setup)

Click **Network settings** in the status bar to view board URLs and configure external network access:

![Network settings dialog with USB Wi-Fi scan list](images/en/25_network_wifi.png)

1. **Access URL**: lists the board's **Hotspot** URL (`http://192.168.50.1:8010`) and **LAN** URL (`http://192.168.88.5:8010`).
2. **1. LAN hotspot (AP) settings (read-only)**: shows hotspot status and SSID. The onboard wireless module runs the hotspot exclusively and cannot join external Wi-Fi networks.
3. **2. External network settings (for Cloud OTA, receiving service, and data platform)**:
   - Switch between **Wired** and **Wi-Fi**, enable/disable external networking with the toggle, and click **Network check** to verify connectivity.
   - **Joining Wi-Fi via a USB Wi-Fi adapter**:
     1. Plug a supported USB Wi-Fi adapter into the board: **UGREEN AX300 or CM448** (Tenda USB adapters are no longer supported from v1.0.4).
     2. Switch to **Wi-Fi**, click **Scan nearby Wi-Fi**, pick a network from the scan list (showing signal strength and security type), or type the SSID and password manually.
     3. Click **Save Config** and wait briefly for association and DHCP; the status line at the bottom reports the connected SSID, assigned IP, and interface.
   - **Limitations & notes**:
     - **Enterprise (802.1X)** networks (greyed out as *Enterprise (802.1X), not supported*) and **WEP** are not supported;
     - The target Wi-Fi subnet **must not overlap the hotspot subnet (`192.168.50.x`)**;
     - Boards upgraded from v1.0.3 or earlier using a USB Wi-Fi adapter require one **Restart the whole device** for the adapter to initialize.

### 2.4 Two-Scope Restart (Collection Program vs Whole Device)

Click the red **Restart** button in the status bar to choose the restart scope:

![Two-scope Restart confirmation dialog](images/en/26_restart.png)

| Scope | Duration | Impact | When to use |
|---|---|---|---|
| **Restart the collection program** | ~30 s | Restarts the collection service together with peripherals, headset, and diagnostics; **web page and hotspot stay connected** | **Try this first** when peripherals misbehave or encoders/tactile show *Hands out of sync* |
| **Restart the whole device** | ~1–2 min | Reboots the full OS; web page and hotspot disconnect for 1–2 min and reconnect automatically (phones on the hotspot may need to rejoin manually) | Use if restarting the collection program does not recover, if Bluetooth still cannot find base stations after auto-reset, or once after upgrading from an older version to v1.0.5 |

- **Restart the collection program** confirms in one click (**Confirm restart**); **Restart the whole device** requires two clicks (**Restart the whole device** → **Click again to confirm**) to prevent accidental reboots.
- **Safety gate**: restart is blocked while recording or while data is uploading to the receiving service; stop recording or pause uploads first.

### 2.5 Software & Peripheral Updates (Cloud / Receiving Service / Offline OTA / Firmware)

Click **System update** to open **Software & peripheral updates**. The top displays three unified **Cloud Online Updates** cards, while the bottom uses dual tabs—**System Upgrade** and **Peripheral Firmware**—to manage installation and flashing.

![Software & peripheral updates dialog (Cloud Online Updates cards + System Upgrade tab)](images/en/04_ota.png)

#### Path A: Cloud Online Updates (New in v1.0.5 — System, Gloves & Headset)

When the board has internet access (Ethernet or USB Wi-Fi), the top bar presents three component cards:

- **Edge System** (current version, e.g. `1.0.5`)
- **Bimanual Gloves** (last-read glove firmware version, e.g. `0.21.4`; highlights available updates in amber such as `New version 0.22.0`)
- **EGO headset** (current headset app version, e.g. `1.4.2 (142)`)

Workflow:
1. Keep **Auto check & download (every 6 hr)** checked for automatic background checks, or click **Check for updates** on any card for an immediate check.
2. When a newer release is found, click **Download new version** to download and verify the package from the cloud (supports resume; automatically pauses if collection starts).
3. **Downloads never interrupt work**: verified packages stage into the corresponding tab below and wait until an administrator enters the **Device admin password** to install or flash.

#### Path B: Update from Ingest Server (Receiving Service)

Under **System Upgrade**, if a receiving service is configured (see *Receiving Service Setup*):
1. The board automatically checks the receiving service every hour, or whenever you click **Check for updates**.
2. When a newer version appears with its release notes, click **Download** (can be paused/resumed; starting collection stops downloading).
3. Once verified into *Pending install*, enter the **Device admin password** and click **Upgrade**.

#### Path C: Offline System Package (`.hdxota`) & Rollback

When operating completely offline, scroll down inside **System Upgrade**:
1. Obtain the offline system package (`.hdxota`) from after-sales support and verify its SHA-256 against the release notes.
2. Enter the **Device admin password**, click **Choose package (.hdxota)**, wait for signature verification, and confirm the upgrade.
3. **Post-update steps (system migrations)**: completed or no-op migrations are hidden. Only when a migration needs confirmation or retry does *One more step after the update* appear—verify your computer is connected over **Ethernet**, then click **Confirm and run this migration** → **Confirm and run** (failed migrations undo automatically).
4. **Rollback & reinstall**: under *System Upgrade*, use **Undo the latest update** or select a previous version under **Reinstall a version previously installed on this device**. Note: if any EGO recordings are still on the headset, pull them back on the Data page before rolling back.

#### Path D: Peripheral Firmware Updates (Glove MCU / EGO Headset, `.hdxfw`)

Switch to the **Peripheral Firmware** tab (or click **Local Flash** on a cloud card):

![Software & peripheral updates dialog — Peripheral Firmware tab](images/en/04b_ota_firmware.png)

1. The three status cards show **Left hand**, **Right hand**, and **EGO headset** versions and online status (glove versions are read while the collection service is stopped and display the last-read value while running).
2. Flash a cloud-staged package directly, or upload an offline `.hdxfw` package from after-sales support, choose the target (Left / Right / EGO headset), and authorize with the **Device admin password**.
3. Updating the EGO headset app installs over the existing app without deleting any unpulled recordings on the headset; if the headset already runs the exact package version, flashing is skipped automatically.

> **Upgrade Safety Rules**
> - ⚠️ **Never update while recording, exporting, or uploading, and never cut power during an update.**
> - System upgrades and glove firmware flashing restart the collection service: **verify Tracker zero recovery afterwards, and recalibrate if required** (Section 3.4).
> - **After upgrading from v1.0.4 or earlier to v1.0.5, perform one *Restart the whole device*** so Bluetooth auto-recovery activates (upgrading from v1.0.3 or earlier also switches the hotspot to 5 GHz and requires a full reboot for USB Wi-Fi adapters).

---

## 3. Tasks, Calibration, Pre-Flight Checks & Multi-View Collection

### 3.1 Local Tasks, Collection Orders, Merge into Order & Adjust Limit

Click **Collection Task** in the top bar. Unfinished tasks appear first, and the most recently collected task carries a green **● Recent episodes** badge. Search by name, code, tag, or step, and filter by completion status or tags:

![Tasks page showing a data-platform collection order and a local task](images/en/05_tasks.png)

#### Creating a Local Task

Click **+ New local task** in the top right:

![New local collection task dialog](images/en/06_task_create.png)

1. Fill in the fields:
   - **Task name** (required): clear description of the task;
   - **Fixed device type**: `revo_human`;
   - **Task tags** (required, at least one): type a tag and click **+** to add;
   - **Episode target** (required): total episodes planned (e.g. `20`, `50`);
   - **Action steps** (required): click **+ Add step** to define each phase; pressing **Mark** during recording segments and labels these steps automatically;
   - **QC requirements** (optional): instructions shown on the collection page.
2. Click **Create task**.
3. Click **Start Recording** on a task card to enter the collection workbench, or **View data** to jump straight to that task's recorded episodes.

#### Data-Platform Collection Orders (Enabled When Receiving Service Connects to a Data Platform)

- The header shows the sync summary (e.g. `1 collection order(s) · Last synced 07:39`) and **Refresh orders** (also auto-syncs every 5 minutes).
- Synced orders display an amber **`Collection order · code · date`** badge (e.g. `Collection order · ORD-20261224-008 · 2026-12-24`). Episodes recorded under an order automatically carry the order code when uploaded.
- Order name, action steps, and QC requirements are controlled on the data platform and read-only on the board. Below the progress bar, the card displays **Device X · data platform received Y**, using the larger of the two for progress and limit enforcement.

#### Adjusting the Collection Limit

Click **Adjust limit** next to *Progress* on a task card, or next to `EP #n / M` at the top of the collection page (no admin password required):

![Adjust the collection limit dialog](images/en/05b_adjust_limit.png)

- Type a new target or click a quick-increment chip (`55`, `60`, `70`);
- The limit cannot be set below the already collected count; **raising the limit mid-recording does not disturb the active episode**;
- On a collection-order task, clicking **Save** syncs the new limit back to the data platform (changes are refused if the data platform is unreachable).

#### Merging a Local Task into a Collection Order

If you recorded under a local task before the data platform issued a matching collection order:
- Refreshing orders automatically merges matching same-template local tasks;
- Or click **Merge into order** on a local task card, select the empty target order, and click **Merge**:

![Merge local task into collection order dialog](images/en/05c_merge_order.png)

- The local task disappears and all its episodes and progress move under the collection order (**cannot be undone**). Un-uploaded episodes automatically carry the order code upon upload; already-uploaded ones should be bound on the data platform.

---

### 3.2 First Visit to Collection & the Unified Base Station & Tracker Workbench

When entering the collection page before base stations are registered or calibrated, a yellow banner at the top explains why *Start* is blocked, the left **Stations / Trackers** card offers a blue **Handle it** button, the footer **Start** button stays disabled, and the unified **Base Station & Tracker Workbench** opens automatically:

![Collection page pre-check state awaiting base-station calibration](images/en/07_collect_precheck.png)

First confirm the collection profile in the left **Collection config** panel:
- **Hands only**: records bimanual gloves and wrist cameras without the EGO headset;
- **Hands + head EGO**: records gloves, wrist cameras, stereo EGO headset video, and head Tracker;
- Toggle **Skip head Tracker** if recording EGO video without head tracking;
- Optionally set **Warm-up** and **End trim** seconds (0–10 s integers; at least 1 s of effective data must remain per episode).

Click **Handle it** (or **Base stations…** / **Base Station & Tracker Calibration** under *Quick calibration*) to open the **Base Station & Tracker Workbench** and switch seamlessly between its two tabs.

---

### 3.3 Base Stations (Registering, Blink to Identify & Changing Channels)

Select the **Base stations** tab at the top of the workbench:

![Base Station & Tracker Workbench — Base stations tab and 16-channel occupancy](images/en/08_lighthouse_admin.png)

1. **Header & Rescan**: verify local registered count and Bluetooth status; click **Rescan (about 6 s)** to refresh nearby stations.
2. **Channel Occupancy Preview (Channels 1–16)**:
   - Blue cells (`1 B`, `2 A`) = your registered local stations;
   - Amber cells (`6 外1`) = nearby unregistered stations belonging to other setups;
   - Red cells = **channel clash** (blocks calibration until resolved);
   - Grey cells = free channels.
3. **Register your stations**:
   - Tick **only your own** base stations (e.g. *Base station B*, *Base station A*) and click **Save local base-station list**.
   - Only registered local stations participate in tracking. **Never tick nearby stations from another workstation**, or they will corrupt tracking.
4. **Blink to identify**: unsure which entry maps to which physical unit? Click **Blink to identify** to flash that station's LED for several seconds (also supported for unregistered nearby stations without modifying their configuration).
5. **Change channel**: if one of your stations clashes with a nearby station, click **Change channel…**, pick a free channel, and enter the `FA` serial printed on the back sticker of that physical base station (prevents changing someone else's station). **Always redo base-station geometry calibration after changing your station list or channels.**

---

### 3.4 Base-Station Geometry Calibration & Automatic Zero Lock

Select the **Base Station & Tracker Calibration** tab:

![Base Station & Tracker Workbench — Calibration tab with manual start button](images/en/09_geometry.png)

> **Key v1.0.5 Upgrade: Manual Start + Automatic Zero Lock**
> - Calibration **no longer auto-starts after a 5-second countdown**, giving you time to put on gloves and the headset cleanly;
> - Make sure all Trackers required by the active profile are online, then click **Calibrate base stations** manually;
> - Once geometry calibration finishes, **Tracker zero locks automatically** with no extra click required.

**Step-by-step calibration**:

1. **Gear up**: put on both gloves and the EGO headset (as required by your profile) and verify all required Trackers are online and base-station LEDs are solid green.
2. **Start**: click **Calibrate base stations**. The top progress bar and sub-stepper advance through: **1 Check channels → 2 Enter calibration → 3 Move the Trackers → 4 Back to recording → 5 Lock zero**.

![Base-station geometry calibration in progress with viewpoint coverage bar](images/en/10_calibrating.png)

3. **Sample viewpoints**:
   - Walk through the capture volume moving **both hands and the headset** across diverse positions and orientations (front/back, high/low, turning, looking up/down, raising/lowering hands), **pausing 0.5–1 s** at each pose so every local base station sees the Trackers from multiple angles;
   - Watch **Viewpoint coverage progress** climb (typically **30 s to 2 min**). Recording is blocked meanwhile; stationary Trackers cannot complete calibration and will time out after ~10 min, restoring previous settings. Click **Abort this calibration** to cancel early;
   - **90% stall diagnostics (new in v1.0.5)**: if calibration lingers at 90%, the UI explicitly tells you which base station lacks coverage and why so you can adjust immediately.
4. **Automatic zero lock**: as soon as geometry solves and switches back to runtime mode, the workbench enters **Auto-locking zero**—hold a natural neutral pose for a few seconds and zero locking finishes automatically:

![Geometry calibration complete — Auto-locking Tracker zero](images/en/11_lock_zero.png)

**When to manually recalibrate or re-lock zero**:
- **Recalibrate base-station geometry**: whenever base stations are bumped, moved, or replaced, or hand Trackers jump frequently (the recalibration prompt is streamlined—review the notes and start directly).
- **Re-lock zero only (no geometry recalibration needed)**: if the base stations did not move, but an operator changed or adjusted a glove/headset Tracker, rest both hands naturally with the headset straight and click **Run Zero Calib**.
- **Automatic zero recovery after service restart**: zero restores automatically if ALL three hold: ① within **8 hours** of locking; ② no base stations or Trackers changed; ③ the collection profile did not change. Otherwise recalibrate as prompted.

---

### 3.5 Headset Projection (Green Outline) Check & Hourly Checks

On the **Hands + head EGO** profile, v1.0.5 adds a **left-eye green-outline projection check** to confirm that the headset camera and wrist Trackers align accurately:

![Check headset projection dialog (left-eye view with green Tracker outlines)](images/en/11b_ego_greenbox_check.png)

1. **When it opens**:
   - **Automatically right after base-station calibration and zero lock finish**;
   - **Hourly check**: every 1 hour during collection, the dialog opens with the **Hourly check** badge before starting the next episode (never interrupts an active recording).
2. **How to check**:
   - Wear the headset straight and raise both hands; verify in the **left-eye** live view that the green outlines overlap the physical wrist Trackers (**any overlap counts as aligned**; completely separated by more than a full Tracker width counts as misaligned).
3. **Actions & 3-consecutive-mismatch rule**:
   - **Lines up**: records pass and **lets you collect immediately** (hourly pass skips recalibration!);
   - **Does not line up**: records mismatch and prompts you to recalibrate base stations and check again;
   - **3 consecutive mismatches**: on the 3rd consecutive mismatch (typically a loose headset mount or calibration issue), submitting **allows you to continue collecting while logging the mismatch**, and advises having technical support inspect the headset;
   - **Check later**: closes the modal temporarily (*Start* stays blocked until the check is submitted).
4. **Hourly rule on other profiles**: on profiles without EGO green-outline checks (such as **Hands only**), base-station recalibration is required 1 hour after the last calibration before starting the next episode, with a **10-minute advance reminder**.
5. **Developer Mode toggle**: admins can turn **Hourly scheduled check** on or off under **More Settings → Developer Mode** (enabled by default; takes effect immediately without restart; disabling skips hourly prompts while retaining the initial check right after base-station calibration—see Section 5).
6. **Idle EGO preview toggle**: in the normal collection-page EGO preview, green outlines default to off to save CPU; click **Tracker** in the EGO bar to toggle them on when needed (automatically hidden while recording).

---

### 3.6 Finger Check (First Collection After Boot & Glove Reconnect)

To prevent recording entire sessions with shifted glove encoder zeros, v1.0.5 adds **Finger check**. It opens automatically (without interrupting an active recording) in two situations:
- **Before the first recording after every boot**;
- **Whenever either glove reconnects or is power-cycled**.

![Finger check modal with 5-step guide and live 3D bimanual hand models](images/en/11c_finger_check.png)

**How to perform**:

1. Put on both gloves and watch the live **Left hand / Right hand** 3D models below (click **Change view (now: Facing the palm)** if needed) while performing all 5 motions with both hands together:
   1. Open both hands with all fingers straight and check that the model fingers are straight too;
   2. Pinch thumb tip to index fingertip and check that they touch in the model;
   3. Thumb to middle finger;
   4. Thumb to ring finger;
   5. Thumb to little finger.
2. **Submit result**:
   - If the model follows your real hands and fingertips meet when pinching (a minor offset is fine), click **All line up** to proceed;
   - If any finger remains visibly bent when straight or cannot touch when pinching, click **Some do not line up** → **Confirm: some do not line up**.
3. **When it fails**: you can **still continue collecting**, and subsequent episodes are flagged as finger-check-not-passed until a later Finger check succeeds. Contact technical support to inspect the glove encoder zero.

---

### 3.7 Tactile Tare

Click **Tactile tare** in the left *Quick calibration* panel:

![Tactile tare dialog](images/en/12_tactile_tare.png)

1. Choose **Left hand**, **Right hand**, or **Both hands** (current status is shown on each pill).
2. Have the operator relax both hands completely so nothing presses against the gloves, then click **Start tare**.
3. The gloves light blue—hold still until the light finishes (~4 s).
4. Status updates to **Tared (unconfirmed)** (compact sidebar shows green dots `● L Tared` / `● R Tared`). Because glove firmware does not send back a completion ack, *(unconfirmed)* is completely normal.
5. **Glove hardware shortcut**: long-pressing the physical button on the glove for ~2 s triggers the exact same tare command and updates the web UI.
6. **When to tare again**: whenever a glove reconnects or resets, status changes to *Reconnected after tare* or *Tare not completed*—tare again before continuing.

---

### 3.8 Multi-View Collection Ready, Recording, Voice Alerts & Review

#### Pre-Recording Checklist

Once all gates pass, the top-right status turns green (**Ready**) and the footer **Start** button turns bright blue:

![Collection page ready state (desktop multi-view workbench)](images/en/13_collect_ready.png)

Verify four items before clicking **Start**:
1. Left sidebar shows **Hardware ready 10/10** and the green **✓ Trackers ready** card (including the timestamp of the next hourly green-outline check);
2. **Tactile tare** shows `● L Tared` / `● R Tared` (remember: untared tactile does not block *Start*, so check it yourself);
3. If the page displays *The clock has not been synced since this boot — data recorded now may get the wrong date*, keep the web page open for ~15 s until the banner clears;
4. If Tracker output is momentarily catching up, *Start* is briefly held with a notice and unlocks automatically once caught up.

**Mobile multi-view collection**: provides full access to hardware status, station calibration, tactile tare, EGO preview, wrist cameras, live 3D tactile hands, and the 6-button recording bar:

![Collection page ready state on mobile portrait screen](images/en/31_mobile_collect.png)

#### Common Block: Upload in Progress

If **Start** stays grey, the yellow **Cannot start yet** banner explains why. A frequent cause is an active upload to the receiving service:

![Collection start blocked by active receiving-service upload](images/en/24_collect_upload.png)

- Click **Pause upload** right beside the banner and confirm (or click **View upload queue** to inspect progress);
- Once the banner changes to *Upload paused. You can start collection*, click **Start** (if it says *Pause requested; the transfer has not fully stopped*, wait a few seconds);
- Resume uploads on the Data page or in the Upload queue once your collection session finishes (Section 4.5).

#### Recording State & v1.0.5 Enhancements

Click **Start** (or press the glove hardware button). The top-right badge turns red (**Recording mm:ss**) with a live timer:

![Active recording state (EGO preview auto-collapsed to reduce board load)](images/en/14_recording.png)

- **Auto-collapse EGO preview on recording (new in v1.0.5)**: when recording starts, the live EGO preview pane collapses automatically (`EGO preview` pill greys out) to lower CPU load and board heat—**background EGO recording continues normally** and preview restores on stop.
- **Headset voice alerts (new in v1.0.5)**: during EGO collection, the headset plays spoken alerts if a Tracker loses pose, encoders stop reading and halt recording, or a finished episode contains an invalid pose.
- **Stream end-time alignment & save timeout recovery**: on *Finish* or *Next Episode*, the board aligns sensor end timestamps across streams (this may add a few seconds). If the headset occasionally stalls on *Saving*, a timeout dialog appears after **~1 minute** allowing you to retry or discard cleanly.
- You can click **Adjust limit** next to `EP #n / M` mid-recording without disturbing the active episode.

#### Footer Controls & Inline Review

| Button | Action |
|---|---|
| **Start** | Starts recording the current episode |
| **Discard** | Drops the current (or failed) episode after confirmation; cannot be undone |
| **Next Episode** | Saves this episode and immediately starts the next |
| **Finish** | Saves this episode and returns to idle ready state |
| **Mark** | Inserts an action-step boundary matching the left *Action sequence* list |
| **Review** | When idle, opens an inline replay overlay of the most recent episode of this task without leaving the collection page (on wide screens, the dropdown arrow `▾` next to **Review** at the top right lets you pick earlier episodes) |

- Review is disabled while recording or saving; live previews pause while reviewing and resume automatically when closed.
- Starting collection while Review is open (including via a glove button) closes the overlay automatically.

---

### 3.9 Troubleshooting During Collection

| Symptom | Likely cause | Recommended action |
|---|---|---|
| **Hand Trackers jump or drift frequently** | Base-station geometry mismatch, bumped station, or occlusion | Open the *Base Station & Tracker Workbench* and redo **Base-station geometry calibration** (Section 3.4); zero locks automatically, then confirm the left-eye green outline |
| **Bluetooth cannot find any base stations** | Bluetooth controller stall | From v1.0.5, the board resets Bluetooth automatically (~30 s). If scanning still fails afterwards, follow the prompt to run **Restart the whole device** |
| **Power cut during recording** | Loose cable or weak power adapter | Headset video from power-interrupted episodes is not kept; after rebooting, click **Discard** in the prompt to clean up both local and residual headset files, and verify you are using the official 5V/5A supply |
| **Encoders / tactile keep showing *Hands out of sync*** | Glove stream desync | Stop and save the current episode → open **Device Diagnostics → Restart** and try **Restart the collection program** first (~30 s, web page stays connected). If that fails, run **Restart the whole device** (two clicks) and check Tracker zero afterwards |
| **Start briefly held on Tracker catch-up** | Tracker stream catching up right after switch | Wait 1–2 seconds; *Start* unlocks automatically |
| **Blocked by low EGO battery or board temperature** | Headset low power or board thermal guard active | Charge the EGO headset or verify board airflow and let it cool (thermal guard only blocks starting a new episode and never aborts an active recording) |

---

## 4. Quality Check, Data Management, 3D Replay, Export & Upload

### 4.1 Automatic Quality Check & Keep / Discard Decisions

Every saved episode is checked automatically. If brief occlusions or frame gaps are detected, a dialog lists each issue with its severity (**Warning / Severe**), timestamp from episode start (`+12 s`), and duration:

![Post-recording quality check findings dialog](images/en/15_quality.png)

#### v1.0.5 Fault-Tolerance Upgrade: Choose to Keep or Delete

- **No forced abort on mid-recording Tracker loss**: if a Tracker loses pose during recording, the console warns live (with a headset voice alert when using EGO) and completes the recording instead of aborting.
- **Keep or Discard choice on invalid pose, encoder no-reading, or minor write drops**: when an episode ends with an **invalid Tracker pose** stretch, an **encoder no-reading** stop, or **minor dropped samples**, starting the next episode pauses for your decision instead of forcing deletion:

![Invalid Tracker pose decision dialog (Review / Delete / Keep)](images/en/27_pose_invalid.png)

The three actions:
- **Review this one**: opens the episode overlay right away so you can inspect the affected segment before deciding;
- **Keep / Keep this episode**: keeps the episode in the Data list and upload queue as usual while recording the anomaly metadata;
- **Delete this episode / Discard this episode**: permanently deletes the entire episode folder from disk (**cannot be undone**).
- After resolving an invalid-pose prompt, check whether any base station was bumped or obstructed, and recalibrate if it recurs.

---

### 4.2 Data Management & Pulling Data on Headsets

Open **Data** in the top navigation bar to browse, review, pull, export, or upload recorded episodes:

![Data Management page (task archive, tags, headset banner, and episode cards)](images/en/16_data.png)

Layout overview:
1. **Left *By task* panel**: search by task name/ID/tag, filter by tag chips, or select a task to see its count and total size.
2. **Header**: once a receiving service is configured, **Upload queue** appears at the top right (and turns into a live **`Uploading N · xx% · speed`** pill while transferring).
3. **Batch toolbar**:
   - Left: **Select all (selected/total)**;
   - Right icons: **Mark as viewed** (clears the red *New* badge without altering data), **Delete selected**, **Export selected**, **Send to receiving service** (when configured), and the primary **Upload all to receiving service** button (changes to *Upload this task to receiving service* when a task is selected).
   - ⚠️ **Episodes currently uploading cannot be deleted** until uploads are paused.
4. **Episode cards**:
   - Each card shows timestamped name, task, profile badge (`Hands + head EGO`), size, file count, **Effective duration** (after warm-up/tail trim), EGO state (`Undistorted (offline)` or `EGO on headset …0206`), and the red **New** badge if unviewed;
   - Right controls: upload status / single-item upload, **▶ Replay**, abandon EGO (if needed), and **⬇ Single-item export**.

#### *Data on headsets* Banner & Pulling Back

When episodes still have their EGO video stored on headsets, a yellow **Data on headsets** banner appears above the list:

![Filtering by a connected headset and pulling all episodes on that headset](images/en/28_headset_data.png)

- Groups remaining episodes by headset suffix (`…0206`, `…0140`), showing live connection state (`● Connected` / `○ Not connected`) and task breakdown;
- Click any headset row to filter the list to that headset; click **Show all** to clear the filter;
- **Pull selected headset (N)**: with a connected headset selected, pulls all EGO videos from that headset onto the board without packaging an export so you can unplug it right away;
- **Pull selected back (N)**: select specific episodes in the list (including previously stuck short EGO recordings recoverable after upgrading to v1.0.5) and pull only those back;
- Pulling requires confirming the **official 5V/5A power supply**, and collection cannot start while pulling.

---

### 4.3 3D & Multi-View Replay

Click **▶** on any episode card (or **Review** on the collection page) to open multi-modal replay:

![3D hand & headset pose, multi-camera, 241-point tactile, and quality-timeline replay](images/en/17_replay.png)

- **Left 3D viewport**: plays back the **finger-sleeve bimanual hands** and **EGO headset** poses (blue left hand, amber right hand, purple head); toggle **Base-station frame** vs **Camera frame** at the top right.
- **Top-right camera grid**: synchronized EGO (left/right or undistorted) and wrist camera feeds.
- **Bottom-right tactile grid**: 241-point 3D tactile heatmaps for left and right hands with live **Peak force (N)**.
- **Bottom quality & action timeline**:
  - Yellow ticks on the scrubber mark the **Mark** action-step boundaries from recording;
  - Three quality lanes (*Left hand / Right hand / Head*) visualize steps, velocity warnings, pose-inaccurate spans, pose-invalid spans, and per-frame precision drops;
  - Bottom-left controls provide **step backward / play-pause / step forward** and **playback speed**; **✕** at the top right closes replay.

---

### 4.4 Parallel Export & Exported Data Contents

#### Exporting Steps

1. Select episodes on **Data** (or click ⬇ on a single card) and click **Export selected** in the toolbar:

![Export data dialog (offline undistortion options & official 5V/5A power confirmation)](images/en/18_export.png)

2. If any selected episodes contain raw fisheye images or EGO recordings still on headsets, choose **Keep raw fisheye** or **Undistort offline** per episode or in bulk (headset-resident and raw HEVC items default to offline undistortion; both formats are included in the archive and publishable as datasets).
3. **Confirm official 5V/5A power supply**: verify the official 5V/5A supply is connected, tick the confirmation box (required on every export to prevent power resets under full encoder load), and click **Start export**.
4. Once pulling, transcoding, and packaging complete, the browser starts downloading automatically; if not, click **Download export package**:

![Export complete and package download dialog](images/en/19_export_done.png)

#### v1.0.5 Export Speed & Data Format Enhancements

- **Parallel pipeline**: headset pull, video transcoding, and packaging run in parallel, processing up to **two episodes concurrently** during multi-episode exports.
- **Glove serial numbers included**: exported (and uploaded) data now record **left and right glove serial numbers** for hardware traceability.
- **Head-to-wrist frame alignment & updated calibration geometry**: exported data now includes **per-frame correspondence and time offset between the head camera and left/right wrist cameras**, paired with updated tactile-pad and wrist-camera mounting geometry matching the finger-sleeve hand model.
- **Export rules**:
  - Exporting requires an **Ethernet cable** connected to the board (without one, the Export button is grey and notes *No Ethernet cable connected; export is unavailable*);
  - Recording is blocked during export; you can cancel an export at any time;
  - Episodes are marked **Exported** only after the browser download finishes.

---

### 4.5 Uploading to the Receiving Service & Managing the Upload Queue

The receiving service is a one-time admin setup under **More Settings → Data upload → Receiving service** (see *Receiving Service Setup* for full instructions). Once configured, the card shows **Connected**; if it shows *Not configured* or *Unreachable*, check settings here first:

![Receiving service Connected card under More Settings](images/en/20_ingest_card.png)

Click **Edit** (or **Configure** on first setup) to update the URL, token, or root certificate:

![Configure the receiving service dialog](images/en/21_ingest_config.png)

#### Starting Batch or Single Uploads

1. On **Data**, click **Upload all to receiving service** (or **Upload this task to receiving service** when a task is selected on the left). To send specific episodes, select them and click the *Send to receiving service* icon in the toolbar or on an episode card. Uploaded data preserves left and right glove serial numbers.
2. The **Queue every un-uploaded episode?** confirmation summarizes how many episodes will be added (already uploaded or queued items are skipped), which episodes on the currently connected headset will be pulled first, and which belong to disconnected headsets (*Waiting for headset*). Click **Confirm upload**:

![Confirm batch upload to receiving service dialog](images/en/22_data_ingest_confirm.png)

3. Cards progress through **Queued for the receiving service** → **Receiving service 62% · 26.4 MB/s** → **Sent to the receiving service** (disconnected-headset items show **Waiting for headset**), and an amber **Receiving service N · pause all** button appears in the toolbar:

![Data page showing live receiving-service upload progress](images/en/23_data_ingest.png)

#### Managing Transfers in the Slide-Out *Upload Queue*

Click **Upload queue** (or the live **`Uploading N · xx% · speed`** pill) at the top right of the Data page—or **View upload queue** on the collection page—to open the slide-out **Upload queue** drawer:

![Slide-out Upload Queue management panel](images/en/29_upload_queue.png)

- **Header summary**: displays counts for **Sending**, **Queued**, **Paused**, **Waiting for headset**, **Failed**, and **Done in 24 h**, plus remaining bytes, live speed, ETA, and the connected headset pull progress bar (*Pulling from the headset: 2/2; each one is uploaded as soon as it is pulled (keep the headset plugged in)*).
- **Per-item controls**:
  - Currently sending item: **Pause** (resumes from where it stopped) or **Stop (remove from queue)** (removes from the queue while **keeping local data intact**);
  - Queued, paused, waiting, and failed items can each be paused, retried, or removed individually without deleting local data.
- **Footer bulk actions**: **Pause all**, **Resume all**, and **Cancel all** (two-step confirmation; local data is never deleted).

#### Multi-Headset Swapping & Important Rules

- **Pull first, upload one by one**: episodes on the plugged-in headset are pulled back in one continuous batch while each pulled episode transcodes and uploads immediately. Once all items on that headset are pulled, a toast announces *All N on the headset are pulled back; you can unplug it*, and if another headset has waiting items it tells you which unit to plug in next (*Plug in …0140 next (1)*).
- **Automatic resume for *Waiting for headset***: episodes on disconnected headsets are grouped under *Waiting for headset*. Plugging in the matching headset while uploads are running resumes them automatically; if the queue is idle, plug it in and click **Pull & upload** or **Retry all**.
- **Mutually exclusive with collection & export**:
  - **Recording cannot start during uploads**: pause uploads first from the Data toolbar, Upload queue, or collection banner, and resume afterwards;
  - **Uploading and exporting cannot run concurrently**: pause uploads before exporting, or wait for an active export to finish before uploading.
- **Power guard**: uploads also require the **official 5V/5A power supply**. On insufficient power, uploads pause automatically (*Stopped by the power guard: insufficient power*); connect the official supply and click **Resume all**.
- **Failure / conflict recovery**: retry from the toolbar or Upload queue; if failures persist, test connectivity and server disk space under **More Settings → Data upload**.

---

## 5. More Settings, Developer Mode & Features in Development

### 5.1 More Settings & Developer Mode

Open **More Settings** in the top bar. In addition to language selection and receiving-service settings, click **Developer Mode → Verify identity** and enter the **Device admin password** to access the administrator-only Developer page:

![Developer Mode page (Technical details, Hourly scheduled check toggle, passwords, and logs)](images/en/30_developer_hourly_check.png)

Developer Mode provides six administrative controls:

| Card | Purpose & Behavior |
|---|---|
| **Show technical details** | Reveals underlying channels, raw attributes, and hottest thermal zone details across Device, Collection, and Preview views. **Applies only to the current browser tab** and resets automatically when closed |
| **Hourly scheduled check (new in v1.0.5)** | **Enabled by default**, persisted on the board, and **takes effect immediately without restart**. Triggers hourly headset green-outline checks (or hourly recalibration reminders on other profiles); **disabling turns off hourly reminders while keeping the initial green-outline check right after base-station calibration** |
| **Reset the operator web access password** | Sets a new operator password (≥ 6 characters) and immediately invalidates all existing browser sessions |
| **Change the local admin password** | Updates the local admin password after verifying the current one (≥ 6 characters) |
| **Fetch runtime logs** | Packages and downloads a diagnostic log bundle covering the last 30 min / 2 hr / 12 hr / 24 hr for after-sales troubleshooting (defers if recording/exporting is active, with a force-package override if needed) |
| **Purge local database (handover)** | **Irreversible destructive action**: erases workstation credentials, receiving-service config, task history, and all local episodes, returning the board immediately to workstation re-registration (use only for handover, retirement, or full reset) |

### 5.2 Features in Development (Coming via OTA)

The following feature is not yet available in v1.0.5 and will be delivered via OTA:

- **Linking a data centre**: not yet supported. Use local collection and the local-network receiving service.
