# Configuration reference

All settings are changed from the configuration window and persist automatically (they're saved when you press **Save & Hide**, close the window, or shut down). This page lists every option, its default, and where it lives.

## Configuration window options

| Option | Default | Description |
| --- | --- | --- |
| **Add Share** (`Ctrl+N`) | — | Share a Windows folder with Mac clients. |
| **Remove Share** (`Delete`) | — | Stop sharing the selected volume. Confirms first. |
| **Read only for Mac clients** | off | Per-share flag. The volume is enforced read-only server-side (independent of NTFS permissions). |
| **Allow guest access** | off | Accept *No User Authent* logins, mapped to the built-in Windows Guest account. |
| **Require encrypted login** | off | Refuse cleartext (and guest) logins; only encrypted (DHCAST128) and XOR logins are accepted. Passwords are encrypted on the wire; **file transfers are not encrypted**. |
| **Maximum connections** | 10 | Cap on simultaneous Mac sessions. `0` = unlimited. |
| **Login Message** | empty | Shown to every Mac when it connects. Max **199** characters. |
| **Line conversion extensions** | `.p;.c;.cp;.cpp;.h;.hpp;.txt` | Under *Advanced Settings*: files with these extensions are converted CR↔LF on the wire. Semicolon-delimited, extensions must include the leading dot. Max 128 characters. See [Line Ending Conversions](Line-Ending-Conversions). |
| **About** | — | Version and credits. |
| **Send Message** (`Ctrl+M`) | — | Push a "The server says…" alert to all connected Macs. |
| **Shut Down** | — | Notify connected clients and stop the server. |
| **Save & Hide** (`Ctrl+S`) | — | Save settings and hide to the tray. The server keeps running. |

Shortcuts: `Ctrl+S` save, `Ctrl+N` add share, `Ctrl+M` send message, `Enter` in an edit field saves. Closing the window saves and hides — it never stops the server.

## Command-line switches

| Switch | Effect |
| --- | --- |
| `/background` or `--background` | Start straight to the system tray without opening the configuration window. |
| `/show` | Accepted for backward compatibility — showing the window on launch is now the default. |

## Registry location

Settings are stored per-user under:

```
HKEY_CURRENT_USER\Software\MacFile\afpserver
```

This includes the share list (each share's path and read-only flag), security toggles, maximum connections, login message, and line-conversion extensions, plus UI state (window position, advanced section open). Deleting the `MacFile` key resets the server to factory defaults. There is no config file.

## Network

- **Port**: TCP **548** (AFP/DSI). Both installers create the inbound firewall rule *Personal AFP Server (TCP 548)* for all network profiles; `install.cmd -u` removes it.
- **Server name**: the Windows **computer name** — this is what appears in the Mac's Chooser / Connect to Server.
- **Protocols**: AFP 2.2, 3.0, 3.1, 3.2 over TCP/IP. Each client negotiates its version and its User Authentication Method (DHCAST128, cleartext, guest, or XOR) at login. No AppleTalk, no AFP-over-IPX.

## Storage on the shared folders

Files stay ordinary Windows files; Mac-specific data lives in **NTFS alternate data streams**:

| Stream / file | Purpose |
| --- | --- |
| `:Afp_AfpResource` | The file's Mac **resource fork**. |
| `AFP_AfpInfo` | **Finder Info** (type/creator, flags, positions). |
| `:Afp_CharMap` | Per-directory table mapping Mac-illegal characters so original Mac names round-trip (`:` ↔ `-`). |
| `afp_desktop.db` | Per-share **desktop database** (volume icon, comments, APPL mappings), in the share root. |

If you copy shared files around with Windows tools, remember that copy tools that drop alternate data streams (some zip tools, non-NTFS destinations) will lose resource forks and Finder info — see [Resource files for source control](Supporting-Resource-Files-for-Source-Control) for the Git-friendly workflow.

## Sessions

Idle/dead sessions are reaped automatically (a client that stops responding for ~2 minutes is disconnected; a *Warning* is written to the event log). The server supports a configurable maximum number of simultaneous connections (0 = unlimited), but it is designed as a personal file server — a handful of concurrent Macs is the well-tested territory.

## Single instance

Only one server runs per Windows session. Launching the app while it's already running just opens/raises the running server's configuration window; the second process exits without touching TCP 548 or connected clients.
