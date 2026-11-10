# Connecting from a Mac

The server speaks AFP 2.2–3.2 over **TCP/IP port 548** (DSI). AppleTalk is not supported. Mac clients address the server by the Windows machine's **IP address** (recommended) or its **computer name** — the server advertises itself under the Windows computer name.

On the Windows side, make sure the server is running, the share exists, and the firewall allows inbound TCP 548 (both installers do this automatically; see [Troubleshooting](Troubleshooting) if connections fail).

## Authentication at a glance

| Method | Clients | Notes |
| --- | --- | --- |
| **DHCAST128** | **Mac OS 9 and later** (Mac OS X, emulators running Mac OS 9+) | Encrypted password exchange. Recommended. Passwords up to 64 characters. |
| **Cleartext** | System 7 through Mac OS 8.x (and Mac OS 9+ without encryption) | Password sent in the clear — trusted networks only. Passwords longer than **8 characters are truncated**, so your Windows password must be ≤ 8 chars for cleartext logins. |
| **Guest** (`No User Authent`) | Most clients | Only when **Allow guest access** is on; maps to the built-in Windows Guest account. Rarely works since Windows 10 1709 — prefer a real account. |
| **XOR** | AppleShare IP Browser | Legacy Vigenère obfuscation; still accepted even when *Require encrypted login* is on. |

You log in with a **Windows user account** (the server accepts `username` or `DOMAIN\username`). What you can see and do is governed by that account's NTFS permissions on the shared folder.

**DHCAST128 is supported by Mac OS 9 and later only.** System 7.x and Mac OS 8.x clients can log in with cleartext (or via the AppleShare IP Browser's XOR method). That means turning on **Require encrypted login** in the server's Security card makes the server unreachable to any Mac older than Mac OS 9 — leave it off if you have classic 7.x/8.x clients on the network.

## Classic Mac OS 8 / 9 (and 7.5+ with TCP/IP)

1. Make sure TCP/IP is configured on the Mac (Control Panels → TCP/IP, connected via Ethernet or LocalTalk).
2. Open the **Chooser** (Apple menu), pick **AppleShare** (AppleShare Client 3.7.x — the "AppleShare IP" icon).
3. Click **Server IP Address…**, enter the Windows machine's IP (e.g. `192.168.1.50`), and press Enter. The server appears, showing its MacFile server icon.
4. Enter your Windows username and password. Mac OS 9 uses the encrypted (DHCAST128) login; System 7.x/8.x clients log in with cleartext.
5. Select the volume(s) you want to mount.

![chooser_ip](https://github.com/anti-matter/Windows_AFP_Server/assets/6510597/0b327184-eecb-4172-908f-80ebc4652418)

![chooser](https://github.com/anti-matter/Windows_AFP_Server/assets/6510597/8477b26f-26b2-4047-81a6-38e0a11e0415)

![volumes](https://github.com/anti-matter/Windows_AFP_Server/assets/6510597/de83bdab-4fa7-4d3b-a02e-9ee7c1084274)

### 680x0 Macs (SE/30, Color Classic, Quadra…)

These need a specific client combination — see [Known Issues](Known-Issues): System 7.5.x with **OpenTransport 1.3** and the **AppleShare Client 3.7.1 copied from Mac OS 8.0**. Other clients crash the Mac when mounting a TCP/IP volume.

## Mac OS X

1. In the Finder, choose **Go → Connect to Server** (or press `⌘K`).
2. Enter `afp://<windows-ip>` (or `afp://computername`) and click **Connect**.
3. Choose **Registered User** and enter your Windows username and password.
4. Pick the volumes to mount.

Mac OS X 10.4 and 10.5 are tested and work out of the box (they negotiate DHCAST128). On later Mac OS X releases Apple removed or restricted AFP support for third-party servers; if login fails there, temporarily enabling cleartext on the server *may* help — but only do this on a trusted network.

## SheepShaver and BasiliskII

Emulated classic Mac OS works exactly like real hardware, as long as the emulator has real network access to the Windows machine:

- Use **host networking** (BasiliskII `enet`/SLIRP with port reachability, or SheepShaver's shared networking) so the emulated Mac can reach the Windows host. The easiest check: from inside the emulator, TCP/IP → the Windows machine's LAN IP.
- Inside the emulated Mac, use the Chooser with the **Server IP Address** button as above.
- Use a TCP/IP-capable AppleShare client (3.7.x) in the emulator disk image.

## AppleShare IP Browser

[AppleShare IP Browser](https://github.com/anti-matter/AppleShare-IP-Browser) — a file browser for System 7.0+ using MacTCP or OpenTransport — works against this server, including its **XOR** login method (useful on very old TCP/IP stacks without DHCAST128).

## What the Mac sees

- Volumes are the shared folders; free space and volume size are reported per share.
- **Resource forks, Finder Info, type/creator codes** are preserved — files keep their icons and open in the right applications. Files created on Windows get sensible type/creator codes by extension (see [Resource files for source control](Supporting-Resource-Files-for-Source-Control)).
- Characters that are illegal on Windows (`\ / " * <> |`) or Mac (`:`) are mapped automatically and round-trip exactly — a Mac file named `Report:final` appears with the colon preserved when accessed again from a Mac.
- File **locking**, **desktop icons/comments**, and **APPL mappings** are supported via the per-share desktop database (`afp_desktop.db`, created in the share root — don't delete it if you use custom icons).
- Changes made on the Windows side (new files, deletes) are **broadcast to connected Macs**, so Finder windows update without a rescan.
- Text files can be automatically converted between Mac CR and Unix LF line endings — see [Line Ending Conversions](Line-Ending-Conversions).
