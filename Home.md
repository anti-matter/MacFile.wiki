# MacFile

**MacFile** — a free Apple Filing Protocol (AFP 2.2–3.2) file server for **Windows 10/11 (x64)** — lets vintage Macintosh clients (System 7 through Mac OS 9, Mac OS X, SheepShaver, BasiliskII) access Windows shared folders over TCP/IP (port 548). *MacFile was called **Personal AFP Server** before version 2.4.5; the rename is branding only, and 2.4.5 installs upgrade older ones in place.*

Get it from the [Releases page](https://github.com/anti-matter/Windows_AFP_Server/releases) as an MSI installer (`MacFile-<version>.msi`) or a zip (`MacFile-<version>.zip`). MIT licensed.

## Quick start

1. **Install**: run `MacFile-<version>.msi` (recommended), or unzip `MacFile-<version>.zip` and run `install.cmd` once as Administrator.
2. **Share a folder**: the configuration window opens automatically after launch — click **Add Share**, pick a Windows folder, done.
3. **Connect from your Mac**: open the Chooser (classic Mac OS) or *Go → Connect to Server* (Mac OS X, `afp://<windows-ip>`), enter a Windows username and password, and mount the volume.

That's it. The server keeps running in the system tray after you close the window — see [Setting up](Setting-up) for the details and [Connecting from a Mac](Connecting-from-Mac) for per-client instructions.

## Where to find things

| Page | What's on it |
| --- | --- |
| [Setting up](Setting-up) | Install, first run, sharing folders, security options, drop folders |
| [Connecting from a Mac](Connecting-from-Mac) | System 7, Mac OS 8/9, Mac OS X, SheepShaver/BasiliskII, authentication methods |
| [Configuration reference](Configuration) | Every option, defaults, registry location, command-line switches |
| [Troubleshooting](Troubleshooting) | Clients can't connect, logon failures, odd behavior |
| [Monitoring](Monitoring) | Event Viewer events and Performance Monitor counters |
| [Line Ending Conversions](Line-Ending-Conversions) | Automatic CR↔LF conversion for text files |
| [Resource Files for Source Control](Supporting-Resource-Files-for-Source-Control) | Round-tripping Mac resource forks through Git |
| [Known Issues](Known-Issues) | Client limitations, tested clients |

## Introduction

In the mid-late 90's I worked at Microsoft in the Windows Networking division as a tester on a product called Services for Macintosh (SFM). SFM was only available on Windows Server, so it was generally out of reach of everyday users so they could share files easily between their Macs and Windows machines.

I always wanted a simple server solution so I could share files between my own Windows and Mac clients. So, years later, I started development on a user-mode solution that would provide personal file sharing between the two platforms simply by launching an app on Windows. This server (back then called "Personal AFP Server") was written from the ground up, starting from scratch spanning decades of on-and-off development.

I got it generally working well enough to meet my needs, but after a while it just sat around and I didn't even use it anymore. Recently however, I got back into the Retro/Classic Macintosh scene and realized I needed it again, so I resurrected the project. The codebase needed modernization and updating and many bugs needed to be addressed.

So, here we are today: a polished, Windows 11-ready Fluent-styled tray app shipping version 2.4.

## Technical details

- The server is plain C++ (C++20 where applicable), a single 64-bit Win32 executable — no services, no .NET, nothing else to install.
- **AFP 2.2 through 3.2** over TCP/IP (DSI, port 548). Each client negotiates its own version at login. AppleTalk is not supported.
- Macintosh file "forks" (data and resource), Finder Info, and per-directory name mappings are stored in **NTFS alternate data streams** — files on disk stay normal Windows files.
- Login names map to **Windows user accounts**; access is decided by ordinary NTFS ACLs. Mac clients can only do what you've allowed that Windows user to do.
- Authentication: **DHCAST128** (encrypted passwords; Mac OS 9 and later), **cleartext** (System 7–Mac OS 8.x; can be disabled server-wide), **guest**, and **XOR** (for the AppleShare IP Browser).
- The server can maintain many simultaneous Mac connections; it is designed as a *personal* file server, so very large numbers of concurrent clients have not been exhaustively tested.
- Windows integration: event-log entries, Performance Monitor counters, a Windows 11 Fluent configuration window (light/dark, per-monitor DPI).

_NOTE: The server was designed for personal use on a trusted local network only. Use at your own risk!_
