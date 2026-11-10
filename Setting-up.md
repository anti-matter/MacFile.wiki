# Setting up the server

## Installing

Grab the latest release from the [Releases page](https://github.com/anti-matter/Windows_AFP_Server/releases). There are two ways to install:

### MSI installer (recommended)

Run `AfpServerInstaller-<version>.msi`. The installer elevates to administrative privileges and:

- installs the server into **Program Files** (64-bit) — since 2.3.0 the server is x64-only;
- registers the Windows **event-log** and **Performance Monitor** providers;
- opens **inbound TCP 548** in Windows Defender Firewall ("Personal AFP Server (TCP 548)") so Mac clients can connect on a freshly installed machine with no manual firewall rules;
- creates a Start Menu shortcut.

Installing a newer version over an older one upgrades it in place. To uninstall, use the usual *Installed apps* page in Windows Settings — the firewall rule and providers are removed with it.

### Zip distribution

Unzip `PersonalAfpServer-<version>.zip` wherever you like, then run `install.cmd` **once as Administrator** — it registers the event-log and PerfMon providers and creates the same firewall rule. Then launch `AfpServer.exe`. (You can undo this later with `install.cmd -u`.)

_NOTE: The application requests administrator privileges each time it starts (its manifest requires elevation). Administrative rights are needed for the firewall/provider registration; the server itself runs per-user._

### Requirements

- Windows 10 or 11, **64-bit (x64)**. 32-bit builds are no longer supported (since 2.3.0).
- `libcrypto-1_1-x64.dll` must sit next to `AfpServer.exe` (the installer and the zip both put it there). It's used for encrypted (DHCAST128) logins.

### Starting automatically

To start the server every time Windows boots, add a shortcut to `AfpServer.exe` to your Startup folder (`Win+R` → `shell:startup`), or use Task Scheduler. Pass `/background` on the command line if you want it to start straight to the tray without opening the configuration window.

## First run and the configuration window

The configuration window opens automatically whenever you start the server interactively. It also shows the live status of the server: a status pill reading **Running · N client(s)**, updated as Macs connect and disconnect.

<img width="1012" height="908" alt="The Personal AFP Server configuration window" src="https://github.com/user-attachments/assets/7bb80ab6-6f30-4136-8d5c-249a4ccdae03" />

The server lives in the **system tray** after the window is closed:

- **Closing the window never stops the server** — it saves your settings and hides to the tray.
- **Click** the tray icon (or double-click it) to bring the window back.
- The **right-click menu** offers *Open Personal AFP Server*, *Send Message…*, and *Shut Down Server*.
- **Only one instance** runs per Windows session: launching the app again simply brings the already-running server's window to the front — it never starts a second server or interrupts connected Macs.

## Sharing folders to Mac clients

Shared volumes are ordinary Windows folders designated as AFP shares.

- **Add a share**: click **Add Share** (or press `Ctrl+N`) and pick the folder. It appears in the volume list immediately, with its Windows path shown as a tooltip on the row.
- **Read-only shares**: select the share and flip the **Read only for Mac clients** toggle. The volume is enforced read-only server-side; Macs can see files but not modify them.
- **Remove a share**: select it and click **Remove Share** (or press `Delete`). Mac clients currently using the volume will lose access.

The **Access** column shows *Read/Write* or *Read Only*. A newly added or changed share briefly shows *Indexing…* while the server builds its file index; it's fully available while that runs.

## Security & access

User access to AFP shares is managed exactly like access to any Windows resource: use Windows user management and NTFS folder permissions. However the shared folder is configured for access in Windows is how it will be available to Mac users. It is recommended to create a dedicated Windows account for Mac logins.

The **Security & Access** card provides three settings (see the [Configuration reference](Configuration) for details):

- **Allow guest access** (off by default) — lets Macs connect with the *No User Authent* method, mapping to the built-in Windows Guest account. Note: since Windows 10 build 1709, network guest access is heavily restricted, so guest logons rarely work as intended; use a real account instead.
- **Require encrypted login** (off by default) — refuses cleartext passwords from clients. AFP *file transfers* themselves are not encrypted; only the password exchange is. Since encrypted (DHCAST128) login is only available on **Mac OS 9 and later**, leave this off if you connect Macs running System 7 or Mac OS 8.
- **Maximum connections** (default 10, `0` = unlimited) — caps simultaneous Mac sessions.

Supported authentication methods are **DHCAST128** (encrypted, recommended — Mac OS 9 and later), **cleartext** (System 7 through Mac OS 8.x — never on anything but a trusted network), **guest**, and **XOR** (used by the AppleShare IP Browser). Details per client: [Connecting from a Mac](Connecting-from-Mac).

## Login message

Type a message in the **Login Message** box (up to 199 characters) and every Mac will be shown it when it connects to the server.

## Sending a message to connected Macs

Click **Send Message** (or `Ctrl+M`, or the tray menu) to push an attention message to all connected Macintosh clients — the classic "The server says…" alert. The dialog tells you how many clients are connected; sending is disabled while nobody is connected.

## Shutting down

Click **Shut Down** (or use the tray menu) to stop the server. Connected Macs are notified before the server goes offline so they can unmount gracefully. The first launch of the server after the window was closed keeps running until you do this — quitting via the window alone never stops it.

## Creating a "Drop Folder"

You can set NTFS permissions so users can drop files onto a share to upload them, but cannot view what others have uploaded. On the Mac, Finder shows it as the classic drop folder — a folder with a belt and downward arrow:

![dropfolder](https://github.com/anti-matter/Windows_AFP_Server/assets/6510597/8973c6fa-f805-4f56-896a-1e6b668678d0)

To set it up from Windows File Explorer:

- Right-click the folder → **Properties** → **Security** → **Advanced** → **Add**, then check **Show advanced permissions**.
- Add a **Deny** entry for the user or group as in the example below — deny *List folder / read data* and the read permissions, while leaving write/create allowed.

![DropFolderConfig](https://github.com/anti-matter/Windows_AFP_Server/assets/6510597/0dc5f541-7d33-45f9-8793-6db877456447)

![DropFolderConfig2](https://github.com/anti-matter/Windows_AFP_Server/assets/6510597/d83e1bb6-795-42b3-958c-82b41ad0a3dd)

## Next steps

- [Connecting from a Mac](Connecting-from-Mac) — how to mount your shares from each kind of Mac client.
- [Configuration reference](Configuration) — every option, defaults, registry location, and command-line switches.
