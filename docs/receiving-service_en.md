# RevoHuman Edge Data Collection · Receiving Service Setup (v1.0.5)

The receiving service is the HTTPS server deployed on your local network (for example, a site NAS ingest server) that receives uploaded data from RevoHuman collection boards. Each board verifies the server's certificate against a **root certificate (CA)** and authenticates itself using a **per-board token**.

This guide is intended for site administrators and walks through the complete setup lifecycle: verifying prerequisites, copying the Device ID, issuing and entering credentials, verifying connectivity and clock alignment, unlocked features, maintenance changes, and troubleshooting messages.

> **Before you begin**
> - This document covers **board-side setup**. If you have not yet deployed the receiving service on your LAN server or Synology NAS, follow the companion [Receiving Service Reference & Deployment Guide](receiving-service-deploy_en.md) first to deploy the server, export `ca.pem`, and issue per-board tokens.
> - Receiving service setup is a one-time administrator task per board. Once configured, daily uploads happen on the **Data** page (see *Quick Start* Section 4.5).
> - If enabled on your receiving service, configuring it also unlocks two additional capabilities: downloading system OTA updates under **System update** (*Quick Start* Section 2.4) and syncing data-platform collection orders under **Collection Task** (*Quick Start* Section 3.1).
> - Open the board's web console over Ethernet (`http://192.168.88.5:8010`) or the 5 GHz Wi-Fi hotspot (`http://192.168.50.1:8010`). Settings live on the **Receiving service** card under **More Settings → Data upload**.
> - All IP addresses, fingerprints, and Device IDs shown in screenshots and tables below are sanitized examples; always enter the actual values supplied by your site administrator.

**Contents**

- [1. Prerequisites & Pre-Flight Checklist](#1-prerequisites--pre-flight-checklist)
- [2. Step-by-Step Setup & Verification](#2-step-by-step-setup--verification)
  - [2.1 Copy the Device ID and Request Credentials](#21-copy-the-device-id-and-request-credentials)
  - [2.2 Enter Address, Token, and Root Certificate](#22-enter-address-token-and-root-certificate)
  - [2.3 Verify Status, Fingerprint, and Clock Offset](#23-verify-status-fingerprint-and-clock-offset)
- [3. Features Unlocked After Setup](#3-features-unlocked-after-setup)
- [4. Maintenance & Later Configuration Changes](#4-maintenance--later-configuration-changes)
- [5. Messages & Troubleshooting Reference](#5-messages--troubleshooting-reference)

---

## 1. Prerequisites & Pre-Flight Checklist

Confirm all five items below before configuring the board:

1. **Software version**
   - Open **More Settings → Data upload** and verify that the **Receiving service** card is present (available from v1.0.4; v1.0.5 adds left/right glove serial numbers in uploaded metadata alongside parallel EGO pull and upload-queue improvements). If missing, upgrade the system first (*Quick Start* Section 2.4).
2. **Board-to-server network reachability**
   - **Important distinction**: the onboard wireless module only broadcasts the board's local hotspot (`RevoHuman-XXXX`) for computers and phones to access the web UI. **The board itself cannot reach external LAN hosts or the receiving service through its hotspot.**
   - Connect the board to your receiving-service network via one of two paths:
     - **Ethernet**: plug the board's wired Ethernet port into a switch/router on a subnet that can reach the receiving service;
     - **Supported USB Wi-Fi adapter**: plug in a **UGREEN AX300 or CM448** USB Wi-Fi adapter, then open **Device Diagnostics → Network settings**, switch to **Wi-Fi**, and connect to your site LAN Wi-Fi. The Wi-Fi subnet must not overlap the hotspot subnet (`192.168.50.x`), and 802.1X Enterprise and WEP networks are not supported.

   ![External Wi-Fi configuration inside Network settings](images/en/25_network_wifi.png)

   - Boards upgraded from v1.0.3 or earlier that use a USB Wi-Fi adapter must perform one **Restart the whole device** before the USB Wi-Fi adapter becomes active.
3. **Board clock within certificate validity**
   - TLS certificate verification requires a valid system clock. If the board clock falls outside the certificate's validity window, testing fails with *The receiving service's certificate is not yet valid or has expired. Check the board clock*.
   - The board syncs its clock once at boot when online and never jumps the clock mid-session. If the clock is off, connect the board to the network and reboot it once.
4. **Device admin password (developer level)**
   - This is the local admin password created during first-run registration. It is required whenever you save, edit, or remove receiving-service settings.
   - Repeated wrong entries trigger a temporary lockout (*Too many wrong passwords. Try again in N s*); wait until the countdown expires before retrying.
5. **Materials to obtain from your receiving-service administrator**
   - **Receiving service address**: full HTTPS URL including port (for example `https://192.0.2.10:8444`);
   - **Per-board token**: a string starting with `rvh_` issued specifically for this board's Device ID;
   - **Root certificate file `ca.pem`** (PEM format; `.crt` and `.cer` are also accepted) plus its **SHA-256 fingerprint** for manual verification.

---

## 2. Step-by-Step Setup & Verification

### 2.1 Copy the Device ID and Request Credentials

1. Open **More Settings** in the top navigation bar and locate the **Receiving service** card under **Data upload**:

![Receiving service card under More Settings](images/en/20_ingest_card.png)

2. Locate the **Device ID** (for example `RevoHuman-DEMO0001`) and click **Copy**. If your browser blocks clipboard access (*Copy failed; please write it down*), transcribe the ID carefully.
3. Provide the Device ID to your receiving-service administrator to obtain a board-specific token, the service URL, `ca.pem`, and the CA SHA-256 fingerprint.
   - **One token per board**: tokens are bound to a single Device ID and cannot be shared across boards.
   - **Keep tokens private**: the token grants write access to the receiving service—share it over a private channel only and never paste it into group chats or public docs. The root certificate `ca.pem` is public and does not require secrecy.

> **Hardware notice**: if the card displays *Device ID unavailable* and the **Configure** button is disabled, the board cannot read its Ethernet MAC address and cannot be bound to a receiving service. Record the issue and contact after-sales support.

### 2.2 Enter Address, Token, and Root Certificate

1. Save `ca.pem` on the computer or phone running the browser. If you received the certificate as plain text, copy the entire block from `-----BEGIN CERTIFICATE-----` through `-----END CERTIFICATE-----` (inclusive) into a plain text file named `ca.pem`.
2. Click **Configure** (or **Edit** if already configured) on the Receiving service card, and complete the **Configure the receiving service** dialog:

| Field | What to enter |
|---|---|
| **Address** | Enter the exact HTTPS URL given by the administrator, e.g. `https://192.0.2.10:8444`. The server certificate matches only the exact host/IP it was issued for—changing the hostname or omitting the port will be rejected |
| **Token** | Paste the entire `rvh_…` token string without leading or trailing spaces |
| **Root certificate** | Click **Choose file** and select `ca.pem` (PEM-encoded `.crt` and `.cer` files also work) |
| **Device admin password** | Enter the local admin password set at registration |

3. Click **Save**. The board saves the settings and automatically runs a connection test verifying the certificate chain, token ownership, and clock skew:
   - **Success**: shows *Receiving service connected*.
   - **Failure**: shows *Saved, but the connection test failed: <reason>* — consult Section 5 to resolve.

The screenshot below shows the dialog opened via **Edit** on an already-configured board. For security, the saved token is never echoed back (*Saved; leave blank to keep*) and the CA shows *Imported; keep it by not choosing a file*. On first-time setup both fields are blank and required:

![Configure the receiving service dialog](images/en/21_ingest_config.png)

### 2.3 Verify Status, Fingerprint, and Clock Offset

After saving, inspect the **Receiving service** card (see image 20 above):

1. **Top-right status**: reads **Connected** (or *Not tested* before testing, *Unreachable* in red on failure).
2. **Line 1**: shows the configured HTTPS address and server name (e.g. `https://192.0.2.10:8444 · Site-NAS-Ingest`).
3. **Line 2**: shows the **Root CA SHA-256 fingerprint**, expiration date, and **token saved**.
   - On narrower screens, hover over the abbreviated fingerprint to view the full string.
   - Verify it segment by segment against the fingerprint provided by your administrator.
4. **Line 3**: shows the last test timestamp, result, and **board clock offset** (e.g. *clock skew 0 s*). Click **Test** at any time to re-verify connectivity.
   - If the message appends *the board clock differs from the receiving service by N s. Check the board clock*, the connection succeeded but the clock is drifting; reboot the board while online (Section 1, item 3).
5. **Do not record dummy data to test uploads**: anything uploaded is ingested as production data. A passing connection test already confirms end-to-end readiness.
6. If you plan to pull data-platform collection orders under **Collection Task**, ensure the receiving-service administrator has also assigned a workstation name to this board's Device ID on the server.

---

## 3. Features Unlocked After Setup

Once the card shows **Connected**, three areas of the console automatically gain receiving-service capabilities:

| Page | Unlocked capabilities | See also |
|---|---|---|
| **Data** | Single-episode upload, multi-select upload, **Upload all to receiving service**, and the slide-out **Upload queue** (live progress/speed/ETA, pause/resume, multi-headset swap guidance, power guard) | *Quick Start* Section 4.5 |
| **Device Diagnostics → System update** | **Update from ingest server** card inside *System Upgrade*, checking hourly (or on demand) for staged system OTA releases | *Quick Start* Section 2.4 |
| **Collection Task** | **Refresh orders** and live sync status in the header (when connected to a data platform), pulling collection orders, **Merge into order** for local tasks, and syncing **Adjust limit** back to the data platform | *Quick Start* Section 3.1 |

---

## 4. Maintenance & Later Configuration Changes

> **Mandatory first step: pause all active uploads**
>
> While uploads are queued or actively transferring, the board blocks changes or removal with *Uploads are queued or running. Pause them before changing/removing the receiving-service settings*.
> Go to **Data** and click **Receiving service N · pause all** (or open **Upload queue** and click **Pause all**), wait for transfers to stop, then return to edit or remove.

| Scenario | Steps on the board | Notes |
|---|---|---|
| **Token lost or leaked** | 1. Ask the receiving-service admin to reissue a token for this Device ID (immediately revokes the old one);<br>2. Click **Edit**, enter only the new token and device admin password, then click **Save** | Leave Address unchanged and do not choose a new CA file (existing CA is kept) |
| **Board retired, repaired, or handed over** | 1. Click **Remove**, enter the device admin password, and confirm **Remove**;<br>2. Ask the admin to revoke the board's token on the server | Episodes already uploaded to the receiving service remain intact |
| **Receiving service changed IP or port** | Click **Edit**, update only **Address**, enter the device admin password, and click **Save** | Existing CA is preserved automatically; connection test runs on save |
| **Receiving service rotated its root CA** | Click **Edit**, select the new `ca.pem`, enter the device admin password, and save | Verify the new SHA-256 fingerprint on the card afterwards |
| **Local database was purged (handover / reset)** | Purging clears the receiving-service config and token; re-register the workstation and repeat Section 2 | If the original token was not leaked and you still have it, you can re-enter it without reissuing |

> **Switching to a different receiving service**
>
> The board tracks only whether each episode has been uploaded to *a* receiving service, not *which* server received it. After pointing the board at a new server, episodes already marked **Sent to the receiving service** will not automatically re-upload to the new server.

---

## 5. Messages & Troubleshooting Reference

| Message on the board | Likely cause | What to do |
|---|---|---|
| *Fill in the address and the device admin password*, *Fill in the token*, *Import the root certificate* | A required field was left blank | Complete the missing field(s) and click **Save** again |
| *Write the address as https://<receiving-service IP or host>:<port>…*, *The port in the address is invalid* | Missing `https://`, malformed host, or invalid port | Enter the exact HTTPS URL given by the admin (never `http://`) |
| *Invalid token: it should be the rvh_… string issued by the receiving service* | Incomplete paste, extra characters, or wrong value | Re-copy and paste the full `rvh_…` token string cleanly |
| *Wrong root certificate file: it must be PEM…*, *Can't parse the root certificate file*, *Can't read the root certificate file*, *This is not a root (CA) certificate…* | Wrong file selected (server cert, private key, or corrupted file) | Select the PEM-format root certificate file `ca.pem` |
| *Incorrect developer mode password* | Wrong device admin password | Enter the **local admin password** set at registration (not the operator web sign-in password) |
| *Too many wrong passwords. Try again in N s* | Rate-limited after consecutive wrong passwords | Wait N seconds and retry carefully |
| *Can't reach <address>*, *Timed out connecting to <address>* | Board cannot reach the receiving service (offline, hotspot-only, wrong subnet/firewall, or server down) | Check wired/USB Wi-Fi under **Network settings** and run **Network test**; if the board network is fine, ask the admin to verify the server is running and reachable on that port |
| *The server certificate was not issued by this root certificate; the connection was refused* | Mismatched `ca.pem`, or address differs from the host/IP in the server certificate | Verify the CA SHA-256 fingerprint and enter the exact URL issued by the admin |
| *The receiving service's certificate is not yet valid or has expired. Check the board clock* | Board clock falls outside the certificate's valid date range | Connect the board to the network and reboot once to sync the clock (Section 1, item 3), then click **Test** |
| *The token is invalid or revoked…* | Wrong token, or token was reissued/revoked on the server | Have the admin reissue a token for this Device ID, then click **Edit** to save it |
| *This token belongs to RevoHuman-…; this device is RevoHuman-…* | Token was issued for a different board's Device ID | Double-check the Device ID and request the token matching this board |
| *Connected, but the receiving service is low on space* | Server storage is nearly full and has paused accepting uploads | Notify the receiving-service administrator to free or expand disk space |
| *…; the board clock differs from the receiving service by N s. Check the board clock* | Connected, but board clock is skewed | Ensure the board is online and reboot once to resync the clock (Section 1, item 3) |
| *Device ID unavailable* | Board cannot read its wired Ethernet MAC address | Receiving service cannot be configured on this unit; contact after-sales support |
| *Uploads are queued or running. Pause them before changing the receiving-service settings* | Active or queued uploads are still present | Pause all uploads first (Section 4), wait for transfers to stop, then retry |
