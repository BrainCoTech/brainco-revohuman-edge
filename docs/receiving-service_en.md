# RevoHuman Edge Data Collection · Receiving Service Setup (v1.0.4)

The receiving service is the server on the local network that receives data uploaded from the board over HTTPS. The board checks the receiving service's server certificate against the root certificate (CA), and uses the token to identify itself to the receiving service. This document explains how to connect a board to it: copy the Device ID from the board's web page, get a token and a root certificate in return, enter them, and test the connection.

- The receiving service is part of the initial admin setup and is configured once per board. After that, everyday uploads are done on the **Data** page; if enabled on the receiving service, the board can also download updates under **System update** and refresh data-platform collection orders under **Collection Task**.
- Open the board's web page over Ethernet or the board's Wi-Fi hotspot (`http://192.168.88.5:8010` or `http://192.168.50.1:8010`). The settings are on the *Receiving service* card under **More Settings** → **Data upload**.
- The address, fingerprint and Device ID in this document are examples; use the actual values you were given.

---

## 1. Before you start

1. **Version**: **Data upload** must contain a *Receiving service* card. The card exists from v1.0.4; if it is missing, update first.
2. **Network**: the board itself must be able to reach the receiving service's address.
   - The board's hotspot only lets computers and phones connect to open the web page; the board cannot reach other networks through it.
   - The board can go online through its Ethernet port, or through a supported USB Wi-Fi adapter (UGREEN AX300 or CM448) joined to a Wi-Fi network. Set this up with **Network settings** on the **Device Diagnostics** page (see Quick Start section 2). Boards using a USB Wi-Fi adapter need one full-device restart after updating from an earlier version to v1.0.4.
3. **Clock**: the board clock must fall within the receiving service certificate's validity period. Otherwise the test reports *The receiving service's certificate is not yet valid or has expired. Check the board clock*.
   - The board sets its clock only once, at boot and only when it is online; it does not change the clock while running.
   - If the board clock is wrong, connect the board to the network and then power it on again.
4. **Device admin password**: the local admin password set at registration. It is needed to save and to remove the settings.
   - After too many wrong attempts you see *Too many wrong passwords. Try again in N s*; wait that long, then try again.
5. **What you need from the receiving-service side**:
   - the receiving service's address;
   - a token (a string starting with `rvh_`);
   - the root certificate file `ca.pem` (PEM format) and its SHA-256 fingerprint.

## 2. Setup steps

### 2.1 Copy the Device ID

1. Open **More Settings** → **Data upload**. On the *Receiving service* card, the value after *Device ID* is this board's ID, for example `RevoHuman-DEMO0001`.
2. Click **Copy** next to it. If you see *Copy failed; please write it down*, copy it by hand.
3. Give the Device ID to the receiving-service side so they can issue a token, and get back the token and the root certificate `ca.pem`.
   - The token is issued for this Device ID and only works on this board.
   - The token is this board's credential for writing data to the receiving service. Pass it on privately; never paste it into group chats or documents. The root certificate is public and does not need to be kept secret.

If the card shows *Device ID unavailable*, the **Configure** button is disabled: the board cannot read its Ethernet MAC and cannot be set up for the receiving service. Note the situation and report it for repair.

### 2.2 Enter the settings and save

1. Save `ca.pem` on the computer or phone you use to open the web page. If you received it as text, copy everything from `-----BEGIN CERTIFICATE-----` to `-----END CERTIFICATE-----` (including those two lines) into a text file named `ca.pem`.
2. On the *Receiving service* card, click **Configure**. In the **Configure the receiving service** window, fill in:

   | Field | What to enter |
   |---|---|
   | **Address** | The receiving service's address, for example `https://192.0.2.10:8444`. Enter it exactly as given: the server certificate only accepts the address it was issued for, and any other host name or IP is refused |
   | **Token** | The string starting with `rvh_`; paste all of it |
   | **Root certificate** | Click **Choose file** and select `ca.pem`. `.crt` and `.cer` files also work |
   | **Device admin password** | The local admin password set at registration |

3. Click **Save**. Saving runs a connection test: it checks the token belongs to this device and measures the board clock offset.
   - On success you see *Receiving service connected*.
   - On failure you see *Saved, but the connection test failed: <reason>*. See section 4 for what to do about each reason.

The image below shows the window opened with **Edit** on a board that is already configured: the token field shows *Saved; leave blank to keep* and the root certificate shows *Imported; keep it by not choosing a file*. On first setup both are empty and must be filled in.

![](images/en/21_ingest_config.png)

### 2.3 Check

Once configured, the card shows *Connected* at the top right:

![](images/en/20_ingest_card.png)

- The first line is the address and the receiving service's name.
- The second line is the root certificate fingerprint, its validity date and *token saved*.
  - Only the start and end of the fingerprint are shown; hover over it to see the full value.
  - Compare it group by group with the fingerprint you were given.
- The third line is the time and result of the last test. Click **Test** at any time to test again, including when the card shows *Not tested*.
- If the board clock is far off, the test result ends with *the board clock differs from the receiving service by N s. Check the board clock*. The board is already connected; this only warns that the clock is off. See item 3 in section 1.
- **Do not upload a test recording to try it out**: uploaded data is treated as real data. A passing connection test already shows the setup works.
- If you plan to use data-platform collection orders on the task page, ask the receiving-service admin to name this board on the receiving service as well.

## 3. Later changes

**Pause uploads before changing or removing the settings.**

- While uploads are queued or running, the board refuses changes with *Uploads are queued or running. Pause them before changing the receiving-service settings*; when removing, the message is *Uploads are queued or running. Pause them before removing the receiving service*.
- On the **Data** page, click *Receiving service N · pause all* (or click **Pause all** in the **Upload queue** panel), and make the change once the transfers have stopped.

| Situation | What to do on the board |
|---|---|
| The token is lost or leaked | Have the receiving-service side issue a new token for this Device ID; the old token stops working at once. Then click **Edit** and enter only the new token and the device admin password. Leave the address as is and do not choose a root certificate (the imported one is kept) |
| The board is retired, sent for repair or handed over | Click **Remove**, enter the device admin password and click **Remove** in the confirmation. Data already sent is not affected. Also have the receiving-service side revoke this board's token |
| The receiving service's address changed | Click **Edit**, change only the address and enter the device admin password; do not choose a root certificate |
| The receiving service's root certificate changed | Click **Edit**, choose the new `ca.pem` and check it against the new fingerprint |
| The board's local data was wiped (for example, before a handover) | The receiving-service settings and token were cleared with it. Enter them again as in section 2. If you still have the token, it does not need to be reissued |

When you point the board at a different receiving service: the board only records whether an episode has been sent to a receiving service, not which one. After changing the address or root certificate to another service, episodes already showing *Sent to the receiving service* are not sent again.

## 4. Messages and what to do

These messages may appear when you save or test:

| Message on the board | Cause | What to do |
|---|---|---|
| *Fill in the address and the device admin password*, *Fill in the token*, *Import the root certificate* | A required field is empty | Fill it in and save again |
| *Write the address as https://<receiving-service IP or host>:<port>…*, *The port in the address is invalid* | The address does not start with `https://`, has no host, or has a wrong port | Enter the address exactly as given |
| *Invalid token: it should be the rvh_… string issued by the receiving service* | The token was not pasted in full, or something else was pasted | Paste the whole string again |
| *Wrong root certificate file: it must be PEM…*, *Can't parse the root certificate file*, *Can't read the root certificate file*, *This is not a root (CA) certificate…* | The wrong file was chosen | Choose `ca.pem` |
| *Incorrect developer mode password* | The device admin password is wrong | Enter the local admin password set at registration |
| *Too many wrong passwords. Try again in N s* | Too many wrong attempts in a short time | Wait N seconds and try again |
| *Can't reach <address>*, *Timed out connecting to <address>* | The board cannot reach the receiving service: it is not online, only on the hotspot, on an unreachable network, or the receiving service is not running | Check the board's network as in item 2 of section 1. If the network is fine, have the receiving-service side confirm the service is running |
| *The server certificate was not issued by this root certificate; the connection was refused* | The imported `ca.pem` does not belong to this receiving service, or the address uses another host name or IP | Check the fingerprint; enter the address exactly as given |
| *The receiving service's certificate is not yet valid or has expired. Check the board clock* | The board clock is outside the certificate's validity period | See item 3 in section 1 |
| *The token is invalid or revoked…* | The token is wrong, or it has been reissued or revoked | Have the receiving-service side issue a new token for this Device ID, then click **Edit** and enter it |
| *This token belongs to RevoHuman-…; this device is RevoHuman-…* | The token was issued for another Device ID, or sent to the wrong board | Have the receiving-service side issue a token for this Device ID |
| *Connected, but the receiving service is low on space* | Storage on the receiving-service side is nearly full and it has stopped accepting data | Tell the receiving-service side |
| *…; the board clock differs from the receiving service by N s. Check the board clock* | The board clock is off | Already connected; for the clock, see item 3 in section 1 |
| *Device ID unavailable* | The board cannot read its Ethernet MAC | This board cannot be set up for the receiving service; note the situation and report it for repair |
| *Uploads are queued or running. Pause them before changing the receiving-service settings* | Uploads have not stopped | See section 3 |
