# RevoHuman Edge Data Collection · Quick Start (v1.0.4)

**Connecting**: use either an Ethernet cable or the board's Wi-Fi hotspot. Use the cable the first time you connect; exporting data and system migrations also require it (see sections 2 and 4.4).

**Over Ethernet**

1. Connect the computer directly to the board's Ethernet port with a cable.
2. Set the computer's wired adapter to a manual IPv4 address: `192.168.88.10`, subnet mask `255.255.255.0`, gateway and DNS left empty. The board's Ethernet port has a fixed address, `192.168.88.5`, and does not assign addresses to the computer.
3. Open `http://192.168.88.5:8010` in a browser.

**Over the Wi-Fi hotspot**

1. The first time, connect over Ethernet as above and open the web page. The board's hotspot name and password are shown at the top right (see image 02); the name starts with `RevoHuman-`.
2. Connect the computer or phone to that hotspot. From v1.0.4 the hotspot uses the **5 GHz** band, so the connecting device must support 5 GHz Wi-Fi (boards updated from an earlier version keep the same hotspot name and password).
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

**Buttons:** Network settings, System update and Restart. When a newer version is available on the receiving service, **System update** shows a *New version x.y.z* badge.

**Peripherals**
- Shows whether each module of the RevoHuman bimanual capture device is online, such as the encoders and tactile sensors.
- **Preview** shows live data.
- ⓘ opens the details, including the glove SN.

**Network settings (USB Wi-Fi adapter):** click **Network settings** to see the board's URLs and hotspot name, and configure external network access.

![](images/en/25_network_wifi.png)

- The onboard wireless card only runs the hotspot. To join a Wi-Fi network for LAN or internet access, plug in a supported USB Wi-Fi adapter: **UGREEN AX300 or CM448** (Tenda USB adapters are no longer supported from v1.0.4).
- Under *2. External network settings*, switch to **Wi-Fi**, click **Scan nearby Wi-Fi** to pick a network (or type the SSID and password), then click **Save Config**.
- Enterprise (802.1X) and WEP networks are not supported. The Wi-Fi subnet must not overlap the hotspot subnet (`192.168.50.x`).

**Restart:** click **Restart** and choose the scope (see 3.7 for troubleshooting):

![](images/en/26_restart.png)

- **Restart the collection program** (about 30 s): restarts the collection service together with peripherals, the headset and diagnostics; the web page stays connected. Try this first when the device misbehaves.
- **Restart the whole device** (about 1–2 min): reboots the whole system; the web page and hotspot disconnect for 1–2 min and reconnect automatically afterwards (a phone on the hotspot may need to rejoin it by hand). Requires two clicks to confirm: **Restart the whole device** → **Click again to confirm**.
- Restart is blocked while recording or while data is uploading to the receiving service; stop recording or pause uploads first.

**OTA:** click **System update** to open *Software & peripheral updates*.

![](images/en/04_ota.png)

- **Cloud online update is not available yet.** **Check for updates** on the *Edge app*, *RevoHuman bimanual capture device* and *EGO headset* cards at the top is part of cloud OTA, which is still in development. For now, use *Update from ingest server* or *Offline update* below.
- **Update from ingest server.** Once a receiving service is configured (see *Receiving Service Setup*), the board checks for new versions every hour automatically, or when you click **Check for updates**. When a new version appears with its release notes, click **Download** (you can **Stop download** / **Resume download**; starting collection stops the download). Once verified, it moves to *Pending install* below; enter the developer password and click **Upgrade** to install.
- **Offline update.** Enter the developer password (the local admin password set at registration), click **Choose package (.hdxota)**, then confirm.
- **Post-update steps (system migrations).** Completed or no-op migrations are hidden. Only when a migration needs confirmation or retry does *One more step after the update* appear. If an item shows *Waiting for confirmation*, first make sure the computer is connected over Ethernet, then click **Confirm and run this migration** → **Confirm and run**. A migration changes network or hotspot settings, so the hotspot may disconnect; if it fails, that change is undone automatically.
- **Peripheral firmware (glove MCU / EGO headset).** In the bottom section, enter the developer password and click **Choose firmware package (.hdxfw)**.
- **Rollback.** Use *Undo the latest update*, or pick one under *Reinstall a version previously installed on this device*. If EGO data is still on the headset, pull it back first before rolling back.

⚠️ Do not update while recording or exporting, and do not cut power during an update. An update restarts the collection service, so **check or redo the Tracker zero calibration afterwards** (see 3.4). When updating from an earlier version to v1.0.4, the hotspot moves to 5 GHz and phones on the hotspot disconnect briefly before reconnecting. Boards using a USB Wi-Fi adapter must **restart the whole device** once after the update before the adapter works.

## 3. Create a task and start collecting

### 3.1 New task, collection orders and adjusting the limit

![](images/en/05_tasks.png)

Open **Collection Task** — unfinished tasks are listed first — and click **New local task**:

![](images/en/06_task_create.png)

1. Fill in the task:
   - **Task name**.
   - **Task tags**: at least one.
   - **Episode target**: how many episodes to record.
   - **Action steps**: one per line. During recording, **Mark** separates the steps.
   - **QC requirements**: optional.
2. Click **Create task**.
3. On the task card, click **Start Recording** to open the collection page. **View data** jumps to this task's data.

**Data-platform collection orders** (shown when the receiving service is connected to a data platform):

- The header shows the sync status and **Refresh orders**. Orders pulled from the data platform appear as tasks with a `Collection order · code · date` badge, and episodes recorded under them carry the order code automatically on upload.
- An order's name, action steps and QC requirements are edited on the data platform and read-only on the board. Below the progress bar, the card shows *Device X · data platform received Y*, and progress and limit checks use the larger of the two.
- **Merge into order:** if you recorded under a local task before the data platform created an order for it, refreshing orders merges matching same-template local tasks automatically, or you can click **Merge into order** on a local task card to merge it into an empty order (cannot be undone; un-uploaded episodes carry the order code on upload, while already-uploaded ones should be bound on the data platform).

**Adjust limit:**

- Click **Adjust limit** next to *Progress* on a task card, or next to `EP #n / M` at the top of the collection page, to change the episode target directly (cannot be below the collected count; raising it during recording does not affect the episode being recorded).
- On a collection-order task, saving syncs the new limit back to the data platform and will not change if the data platform is unreachable.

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

### 3.6 Check, then record and review

![](images/en/13_collect_ready.png)

Before recording, check both items below, then click the green **Start** button in the footer:

- the page shows *Trackers ready*, and left, right and head are all *Online*;
- tactile shows *Tared (unconfirmed)*. Start is not blocked when tactile is not tared, so check this yourself (see 3.5).

If Start stays grey, *Cannot start yet* explains why. One reason is an upload in progress:

![](images/en/24_collect_upload.png)

- If it says *Data is uploading. Pause the upload before starting collection*, click **Pause upload** next to it and confirm (or click **View upload queue** to check progress). Once you see *Upload paused. You can start collection*, click Start. After collecting, resume the upload on the data page or in the upload queue (see 4.5).
- If it says *Pause requested; the transfer has not fully stopped. Wait a moment, then press [Start]*, wait a few seconds before clicking Start.

If the page shows *The clock has not been synced since this boot — data recorded now may get the wrong date*, keep the web page open for ten-odd seconds and start recording after the notice disappears.

![](images/en/14_recording.png)

While recording, the top right shows *Recording* with a timer. You can click **Adjust limit** next to the episode counter at the top at any time (see 3.1). The footer buttons:

| Button | Effect |
|---|---|
| Start | Starts recording the current episode |
| Discard | Drops the current episode. You are asked to confirm, and it cannot be undone. |
| Next Episode | Saves this episode and immediately starts the next |
| Finish | Saves this episode and stops |
| Mark | Marks a boundary between action steps |
| Review | When idle, opens the most recent episode of this task as an overlay to check quality, then returns to collection on close (on wide screens, the arrow next to **Review** at the top right lets you pick an earlier episode) |

- Review is unavailable while recording or saving. Live preview pauses while reviewing and resumes when you close the replay.
- If collection starts while a review is open (including via a glove button), the replay closes automatically.

### 3.7 Troubleshooting during collection

- **The hand Trackers jump frequently**: redo the base-station geometry calibration (see 3.3), then lock the zero again.
- **Encoders and tactile keep showing *Hands out of sync* on the collection page**: stop and save the current episode first. Then open **Device Diagnostics**, click **Restart**, choose **Restart the collection program**, and click **Confirm restart** to try to recover (peripherals and the headset disconnect and reconnect; the web page stays connected). If that does not help, choose **Restart the whole device** and click twice to confirm. Afterwards, check the zero as prompted (see 3.4).

## 4. Quality check, replay and export

### 4.1 Quality check and invalid-pose block

Every saved episode is checked automatically. If regular issues are found, a dialog lists each one with:

- its severity, *Warning* or *Severe*;
- when it happened, in seconds from the start of the episode;
- how long it lasted.

![](images/en/15_quality.png)

- **Review this one**: opens the episode overlay immediately so you can inspect it before deciding.
- **Keep**: the episode goes to the data list as usual.
- **Delete this episode**: removes it from the list and from disk. **This cannot be undone.**

**Invalid-pose block:** if the post-recording check finds a stretch where the Tracker pose is invalid (position and orientation do not reflect real motion), a separate dialog opens:

![](images/en/27_pose_invalid.png)

- The episode cannot be used: there is **no Keep button**, and both Start and the glove buttons are blocked until it is deleted. You can click **Review this one** to inspect it, then click **Delete this episode** to unblock recording (if you close the dialog first, click **Delete it** on the status bar to reopen it).
- After deletion, a reminder *Recalibrating the base stations is recommended* appears. Check whether the base stations were bumped or blocked, and recalibrate geometry + lock zero if needed. This is a reminder only and does not block recording; if the next episode also has an invalid pose, be sure to recalibrate.

### 4.2 Data and data on headsets

![](images/en/16_data.png)

Open **Data** in the sidebar.

- **Left panel:** data grouped by task, with search and tag filters.
- **Right panel:** each episode with its size, file count and effective duration. *New* means nobody has viewed it yet.
- **Each card:** ▶ replays the episode; ⬇ downloads it; when a receiving service is configured, a single-item upload button is shown as well.
- **Header & toolbar:** once a receiving service is configured, an **Upload queue** button appears at the top right (and an indicator appears under the left sidebar while uploads are active or waiting). In the toolbar, *Select all* sits on the left; on the right are icons for *Mark as viewed*, *Delete selected*, *Export selected*, and upload actions when configured (see 4.5).

**Data on headsets:** when episodes still have their EGO video on headsets, a *Data on headsets* banner appears at the top of the page:

![](images/en/28_headset_data.png)

- Lists each headset with its remaining episode count, connection state (`● Connected` / `○ Not connected`) and tasks.
- Click a headset to filter the list to that headset; click **Show all** to clear the filter.
- With a connected headset selected, click **Pull selected headset** to pull all EGO recordings on that headset back to the board without exporting (or select episodes and click **Pull selected back**). Pulling also requires confirming the **official 5V/5A power supply**, and recording cannot start while pulling.

### 4.3 Replay (illustrative)

Click ▶ on an episode card:

![](images/en/17_replay.png)

- **Left:** 3D view of the hand and Tracker poses (left, right and head use distinct colours matching live preview). Switch between *Base-station frame* and *Camera frame* at the top right.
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

### 4.5 Upload to the receiving service and upload queue

The receiving service is part of the initial admin setup and is configured under **More Settings** → **Data upload** (see *Receiving Service Setup*). Once configured, the card shows *Connected*. If it shows *Not configured* or *Unreachable*, go back there to complete or check the configuration.

![](images/en/20_ingest_card.png)

1. On the **Data** page, click **Upload all to receiving service**. With a task selected in the left panel, the button reads **Upload this task to receiving service**. To upload only some episodes, select them and click the *Send to the receiving service* icon in the toolbar.
2. The confirmation says how many episodes will be queued (already uploaded or queued items are skipped) and how episodes on headsets will be pulled. Click **Confirm upload**:

![](images/en/22_data_ingest_confirm.png)

3. Each card then shows *Queued for the receiving service* → *Receiving service xx% · speed* → *Sent to the receiving service*:

![](images/en/23_data_ingest.png)

**Upload queue:** click **Upload queue** at the top right of the Data page (or *Uploading N* / *Uploads need attention N* in the left sidebar) to open the slide-out queue panel:

![](images/en/29_upload_queue.png)

- The header summarizes *Sending*, *Queued*, *Paused*, *Waiting for headset*, *Failed* and *Done in 24 h*, along with remaining size, live speed, estimated time remaining, and the current headset pull status.
- **Item currently sending:** click **Pause** (resumes from where it stopped) or **Stop (remove from queue)** (removes it from the queue without deleting local data).
- **Other items and bulk controls:** queued, paused, waiting and failed items can be paused, retried or cancelled individually (local data is kept). The footer provides **Pause all**, **Resume all** and **Cancel all** (two-step confirmation; local data is kept).

**Multiple headsets and notes:**

- **Pull first, then upload one by one:** episodes on the currently connected headset are pulled back in one go while each pulled episode is converted and uploaded. When all items on that headset are pulled, you see *All N on the headset are pulled back; you can unplug it*, and if another headset still has queued items, it tells you which headset to plug in next (*Plug in …XXXX next (M)*).
- **Waiting for headset:** episodes whose EGO is on an unconnected headset are grouped under *Waiting for headset*. Plugging in that headset while uploads are running resumes them automatically; if the queue is idle, plug it in and click **Pull & upload** (or **Retry all**) in the upload queue.
- **Recording cannot start during an upload.** To collect, click *Receiving service N · pause all* in the toolbar, **Pause all** in the upload queue, or **Pause upload** on the collection page (see 3.6); resume afterwards.
- Uploading and exporting cannot run at the same time. If you see *Uploading. Pause the upload before exporting*, pause the upload first; if you see *An export is running. Upload once it ends*, wait for the export to finish.
- Uploads also need the **official 5V/5A power supply**. On insufficient power they are paused automatically and the card shows *Stopped by the power guard: insufficient power (connect the official 5V/5A supply, then resume)*. After fixing the power, click **Resume all**.
- If a card shows *Receiving service failed* or *Receiving service conflict*, retry from the toolbar or the upload queue. If it keeps failing, check the receiving-service configuration under **More Settings** → **Data upload**.

## 5. In development, coming via OTA

These features are not available in this version and will arrive via OTA:

- **Linking a data centre**: not supported yet. At first registration, choose "Do not link a data centre" (see section 1).
- **Cloud OTA**: in development. **Check for updates** on the component cards at the top of the update modal does not work yet; update via *Update from ingest server* or an offline package (see section 2).
