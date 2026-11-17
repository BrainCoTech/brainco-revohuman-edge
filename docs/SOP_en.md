# RevoHuman Edge Data Collection · Quick Start (v1.0.4)

**Connecting**: use either an Ethernet cable or the board's Wi-Fi hotspot. Use the cable the first time you connect; exporting data and system migrations also require it (see sections 2 and 4.4).

**Over Ethernet**

1. Connect the computer directly to the board's Ethernet port with a cable.
2. Set the computer's wired adapter to a manual IPv4 address: `192.168.88.10`, subnet mask `255.255.255.0`, gateway and DNS left empty. The board's Ethernet port has a fixed address, `192.168.88.5`, and does not assign addresses to the computer.
3. Open `http://192.168.88.5:8010` in a browser.

**Over the Wi-Fi hotspot**

1. The first time, connect over Ethernet as above and open the web page. The board's hotspot name and password are shown at the top right (see image 02); the name starts with `RevoHuman-`.
2. Connect the computer to that hotspot.
3. Open `http://192.168.50.1:8010` in a browser.

Use the 中 / EN switch at the top right to change the UI language.

---

## 1. First boot: register for local collection

![](images/en/01_register.png)

1. The first visit opens **Device Registration**. On a factory-fresh board the title reads **"Re-register the workstation"** and the subtitle says the old workstation data was cleared. This is expected; treat it as a first-time registration.
2. Choose **"Do not link a data centre"**, which is local collection mode. "Link the data centre" is not supported in this version.
3. Fill in three fields:
   - **Local workstation name**: shown on the device page and in data names.
   - **Operator web access password**: at least 6 characters, used for daily sign-in to the web page.
   - **Local admin password (developer level)**: used for admin and data-wipe actions. Keep it safe.
4. Click **"Register and enter the console"**.

Later, a new computer or browser lands on **Sign In**. Enter the operator web access password to get in:

![](images/en/02_auth.png)

## 2. Device page and OTA updates

![](images/en/03_device.png)

Open **Device Diagnostics** in the sidebar.

**Workstation card**
- Shows the workstation name, serial number, software version and online status.
- Shows CPU, memory and storage usage.
- Click the pencil icon to rename the workstation.

**Buttons:** Network settings, System update and Restart. **Restart** recovers the device when it misbehaves; see 3.7.

**Peripherals**
- Shows whether each module of the RevoHuman bimanual capture device is online, such as the encoders and tactile sensors.
- **Preview** shows live data.
- ⓘ opens the details, including the glove SN.

**OTA:** click **System update** to open *Software & peripheral updates*.

![](images/en/04_ota.png)

- **Online update is not available yet.** **Check for updates** on the *Edge app*, *RevoHuman bimanual capture device* and *EGO headset* cards is part of cloud OTA, which is still in development. For now, use the offline update below.
- **Offline update.** Enter the developer password (the local admin password set at registration), click **Choose package (.hdxota)**, then confirm.
- **System migrations.** After installing a package, if an item under *System migrations* shows *Waiting for confirmation*, first make sure the computer is connected to the board with an Ethernet cable. Then click **Confirm and run this migration**, then **Confirm and run**. A migration changes the network or hotspot configuration, and the hotspot may disconnect. If it fails, that change is undone automatically.
- **Peripheral firmware (glove MCU / EGO headset).** In the bottom section, enter the developer password and click **Choose firmware package (.hdxfw)**.
- **Rollback.** Use *Undo the latest update*, or pick one under *Reinstall a version previously installed on this device*.

⚠️ Do not update while recording or exporting, and do not cut power during an update. An update restarts the collection service, so **redo the Tracker zero calibration afterwards** (see 3.4).

## 3. Create a task and start collecting

### 3.1 New task

![](images/en/05_tasks.png)

Open **Collection Task** and click **New local task**:

![](images/en/06_task_create.png)

1. Fill in the task:
   - **Task name**.
   - **Task tags**: at least one.
   - **Episode target**: how many episodes to record.
   - **Action steps**: one per line. During recording, **Mark** separates the steps.
   - **QC requirements**: optional.
2. Click **Create task**.
3. On the task card, click **Start Recording** to open the collection page. **View data** jumps to this task's data.

### 3.2 First visit to the collection page: base stations

![](images/en/07_collect_precheck.png)

1. Pick a profile: **Hands only** or **Hands + head EGO**. Tick *Skip head Tracker* if you don't need the head tracker.
2. If the base stations are not calibrated yet, you'll see *"Base-station geometry needs recalibration"*, and auto-calibration starts after 5 s. On first use, click **Later** first and register the stations.
3. Click **Base stations…**:

![](images/en/08_lighthouse_admin.png)

4. Tick **your own** stations and click **Save local base-station list**.
   - Only registered local stations are used for tracking.
   - Use *Blink to identify* to see which physical unit is which.
   - Do **not** tick other teams' stations nearby; they would disturb your tracking.

### 3.3 Base-station geometry calibration

After registering the stations, click **Start auto-calibration now**. It runs these steps in order: Check channels → Enter calibration → Move the Trackers → Back to recording → Lock zero.

![](images/en/10_calibrating.png)

- Follow *Do this now*: move the hands, with their Trackers, to a few positions (front/back, high/low). Hold each position for about 1 s until the coverage bars for stations A and B fill up.
- It usually takes 30 s to 2 min. Recording is blocked meanwhile. **Abort this calibration** cancels it.

**Recalibrate after the base stations have been moved or replaced, or when the hand Trackers jump frequently.** On the collection page, click *Base-station geometry calibration…*, read the notes, tick the confirmation box, then click **Start base-station geometry calibration**.

![](images/en/09_geometry.png)

- Recording is blocked during calibration.
- Someone must be on site walking a Tracker around. A Tracker left still will not calibrate; it waits until timeout, then restores the previous settings.
- Afterwards the old zero is void, so **lock the zero again**.

### 3.4 Lock zero

![](images/en/11_lock_zero.png)

When *"Base-station geometry is ready. Lock zero."* appears:

1. Have the person wearing the gloves rest both hands naturally, with the headset straight.
2. Click **Lock zero**.

If someone later re-wears or moves a Tracker, redo the zero with **Tracker zero calibration** at the top right.

After a service restart, the zero restores automatically if all of these hold:

- the restart is within 8 h of locking;
- the base stations and Trackers are unchanged;
- the profile is unchanged.

Otherwise, redo it as prompted.

### 3.5 Tactile tare

![](images/en/12_tactile_tare.png)

1. Click **Tactile tare** and choose Left hand, Right hand or Both hands.
2. Have the person wearing the gloves relax both hands so nothing presses on the gloves, then click **Start tare**. The glove lights blue; hold still until the light finishes (about 4 s).
3. Afterwards the status shows *Tared (unconfirmed)*. This is expected.
4. Long-pressing the glove button for about 2 s does the same thing.
5. Tare again after a glove reconnects or resets. If the status shows *Reconnected after tare* or *Tare not completed*, redo it.

### 3.6 Check, then record

![](images/en/13_collect_ready.png)

Before recording, check both items below, then click the green **Start** button in the footer:

- the page shows *Trackers ready*, and left, right and head are all *Online*;
- tactile shows *Tared (unconfirmed)*. Start is not blocked when tactile is not tared, so check this yourself (see 3.5).

If Start stays grey, *Cannot start yet* explains why. One reason is an upload in progress:

![](images/en/24_collect_upload.png)

- If it says *Data is uploading. Pause the upload before starting collection*, click **Pause upload** next to it and confirm. Once you see *Upload paused. You can start collection*, click Start. After collecting, resume the upload on the data page (see 4.5).
- If it says *Pause requested; the transfer has not fully stopped. Wait a moment, then press [Start]*, wait a few seconds before clicking Start.

If the page shows *The clock has not been synced since this boot — data recorded now may get the wrong date*, keep the web page open for ten-odd seconds and start recording after the notice disappears.

![](images/en/14_recording.png)

While recording, the top right shows *Recording* with a timer. The footer buttons:

| Button | Effect |
|---|---|
| Mark | Marks a boundary between action steps |
| Next Episode | Saves this episode and immediately starts the next |
| Finish | Saves this episode and stops |
| Discard | Drops the current episode. You are asked to confirm, and it cannot be undone. |

### 3.7 Troubleshooting during collection

- **The hand Trackers jump frequently**: redo the base-station geometry calibration (see 3.3), then lock the zero again.
- **Encoders and tactile keep showing *Hands out of sync* on the collection page**: stop and save the current episode first. Then open **Device Diagnostics**, click **Restart**, then **Confirm restart** to try to recover. Collection is unavailable during the restart, and peripherals and the headset disconnect and reconnect; the web page stays connected. Afterwards, check the zero as prompted (see 3.4).

## 4. Quality check, replay and export

### 4.1 Quality check

Every saved episode is checked automatically. If problems are found, a dialog lists each one with:

- its severity, *Warning* or *Severe*;
- when it happened, in seconds from the start of the episode;
- how long it lasted.

![](images/en/15_quality.png)

- **Keep**: the episode goes to the data list as usual.
- **Delete this episode**: removes it from the list and from disk. **This cannot be undone.**

### 4.2 Data

![](images/en/16_data.png)

Open **Data** in the sidebar.

- **Left panel:** data grouped by task, with search and tag filters.
- **Right panel:** each episode with its size, file count and effective duration. *New* means nobody has viewed it yet.
- **Each card:** ▶ replays the episode; ⬇ downloads it.
- **Toolbar:** *Select all* on the left; on the right, icons for *Mark as viewed*, *Delete selected* and *Export selected*. Once a receiving service is configured, upload buttons appear as well (see 4.5).

### 4.3 Replay (illustrative)

Click ▶ on an episode card:

![](images/en/17_replay.png)

- **Left:** 3D view of the hand and Tracker poses. Switch between *Base-station frame* and *Camera frame* at the top right.
- **Top right:** camera video.
- **Bottom right:** left and right tactile.
- **Timeline:** the ticks are the *Mark* positions from recording. Play/pause, step and speed controls sit below it.
- **Close:** ✕ at the top right.

### 4.4 Export

1. Select episodes and click **Export selected**.
2. Make sure the board is on the **official 5V/5A power supply**, tick the box, and click **Start export**. Export runs video encoding at full load, and a power bank or weak adapter can make the board lose power and reset. That is why the box must be ticked for every export.

![](images/en/18_export.png)

3. When packaging finishes, the browser downloads the package automatically. If it doesn't, click **Download export package**.

![](images/en/19_export_done.png)

- Export needs the board on an Ethernet cable. Without one, the export buttons are grey and show *No Ethernet cable connected; export is unavailable*.
- Recording cannot start during an export. You can cancel an export at any time.
- Episodes are marked as exported only after the download finishes.

### 4.5 Upload to the receiving service

The receiving service is part of the initial admin setup and is configured under **More Settings** → **Data upload**. Once configured, the card shows *Connected*. If it shows *Not configured* or *Unreachable*, go back there to complete or check the configuration.

![](images/en/20_ingest_card.png)

1. On the **Data** page, click **Upload all to receiving service**. With a task selected in the left panel, the button reads **Upload this task to receiving service**. To upload only some episodes, select them and click the *Send to the receiving service* icon in the toolbar.
2. The confirmation says how many episodes will be uploaded; episodes already uploaded are not sent again. Click **Confirm upload**:

![](images/en/22_data_ingest_confirm.png)

3. Each card then shows *Queued for the receiving service* → *Receiving service xx%* → *Sent to the receiving service*:

![](images/en/23_data_ingest.png)

- **Recording cannot start during an upload.** To collect, click *Receiving service N · pause all* in the toolbar, or **Pause upload** on the collection page (see 3.6). Afterwards, click *Receiving service N · resume all*.
- Uploading and exporting cannot run at the same time. If you see *Uploading. Pause the upload before exporting*, pause the upload first; if you see *An export is running. Upload once it ends*, wait for the export to finish.
- Uploads also need the **official 5V/5A power supply**. On insufficient power they are paused automatically and the card shows *Stopped by the power guard: insufficient power (connect the official 5V/5A supply, then resume)*. After fixing the power, click *Receiving service N · resume all*.
- If the confirmation says *N of them still have EGO on the headset: it is pulled back before uploading, so keep the headset plugged in.*, do not unplug the headset until the upload finishes. If you see *Skipped uploading N Episodes whose EGO is still on the headset. Export them once first (EGO is pulled back on export), then upload*, export those episodes once (see 4.4), then upload them.
- If a card shows *Receiving service failed* or *Receiving service conflict*, click *Receiving service N · resume all* to retry. If it keeps failing, check the receiving-service configuration under **More Settings** → **Data upload**.

## 5. In development, coming via OTA

These features are not available in this version and will arrive via OTA:

- **Linking a data centre**: not supported yet. At first registration, choose "Do not link a data centre" (see section 1).
- **Cloud OTA**: in development. **Check for updates** on the component cards does not work yet; update with an offline package (see section 2).
