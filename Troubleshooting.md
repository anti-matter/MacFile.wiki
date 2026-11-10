# Troubleshooting

Work top-to-bottom; the first sections solve most connection problems.

## Mac can't see / can't connect to the server

1. **Is the server running?** Look for the tray icon (tooltip *Personal AFP Server — Running · N client(s)*) or open the configuration window. Closing the window hides the server to the tray; **Shut Down** actually stops it.
2. **Is TCP 548 listening?** In a command prompt on Windows:
   ```
   netstat -an | findstr :548
   ```
   You should see `LISTENING`. If not, the server isn't running (or an earlier instance died).
3. **Firewall.** The installers create the inbound rule *Personal AFP Server (TCP 548)*. If you moved the install folder, rebuilt from source, or deleted the rule, run `install.cmd` (elevated) from the server folder once, or add the rule manually for `AfpServer.exe`, TCP 548 inbound. Third-party/antivirus firewalls must also allow it. Note: if you copy files to a *different* folder and run from there, the rule still points at the old path.
4. **Network reachability.** From the Mac, ping the Windows machine's IP. Classic Mac OS TCP/IP and Windows must be on the same subnet (or routed). The Mac must be using TCP/IP — not AppleTalk.
5. **Windows firewall profile.** The rule covers all profiles (Domain/Private/Public), but if your network profile changed to *Public*, Windows can block even allowed rules for some apps — set the home network to *Private*.
6. **Don't use the machine name if name resolution is flaky.** In the Chooser use **Server IP Address…** with the numeric IP.

## Logon fails / bad username or password

- You log in with a **Windows account** that exists on the Windows machine and has NTFS permission on the shared folder. `DOMAIN\user` also works.
- **Cleartext truncation**: cleartext logins carry only the first **8 characters** of your password. If your Windows password is longer, either shorten the account's password, log in with **DHCAST128** from Mac OS 9 or later (recommended; up to 64 characters), or use the XOR-capable AppleShare IP Browser.
- **Require encrypted login** is on: the server refuses cleartext and guest logins. Encrypted login exists only on **Mac OS 9 and later**, so System 7.x/Mac OS 8.x Macs cannot connect at all — turn the option off for those clients.
- **Guest access** doesn't work as it used to: since Windows 10 build 1709, Windows itself blocks unauthenticated network access; the built-in Guest account is effectively unusable over the network. Create a normal (ideally dedicated, passwordless or simple-password) user for the Mac instead.
- **Password expired**: changing an expired password from the Mac client is unreliable (see [Known Issues](Known-Issues)); change it on Windows.

## 680x0 Mac crashes when mounting a volume

This is a client-side AppleShare bug, not fixable server-side. Use System 7.5.x with **OpenTransport 1.3** plus the **AppleShare Client 3.7.1 copied from Mac OS 8.0** — details in [Known Issues](Known-Issues).

## Files/folders behave oddly

- **A newly added share shows "Indexing…"** — normal; the server is building its file index. The share is usable while indexing; the column clears when done. Very large shares take longer to index initially.
- **Windows says a folder is "in use" when deleting** (older versions): fixed in 2.3.0 — upgrade. If it still happens, close any Mac sessions inside that folder and check no other program holds it.
- **Can't rename a file to a longer name from the Mac** — a limitation of classic Finder/AppleShare clients, not the server (see [Known Issues](Known-Issues)). Copy the file with the new name instead.
- **Text files unreadable on Windows (or vice-versa)** — enable CR↔LF conversion for that extension: [Line Ending Conversions](Line-Ending-Conversions).
- **Resource forks/icons disappear when checked into Git** — expected: Git ignores NTFS streams. Use the `.res` workflow: [Resource files for source control](Supporting-Resource-Files-for-Source-Control).
- **Files copied to a non-NTFS destination lose their resource fork** — NTFS streams don't survive FAT/exFAT or stream-less zip tools. Use `.hqx`/`.bin`/`.sit`, or the `.res` workflow.

## Server app problems

- **"The server is already running" message on launch** — expected single-instance behavior: the running server's window should come to the front. If it doesn't, check the tray (the running instance may be hidden); you can safely end the duplicate process.
- **The app won't start / no tray icon** — it requires elevation (UAC prompt); if you decline, it exits. On Windows 11 the icon is auto-promoted out of the overflow, but check *Settings → Personalization → Taskbar → Other system tray icons*. The icon also self-heals and survives Explorer restarts (older builds could lose it).
- **`libcrypto-1_1-x64.dll` missing / app fails to launch** — the DLL must sit next to `AfpServer.exe`. Reinstall from the MSI/zip or copy it from the release package.
- **Event Viewer or PerfMon shows no AFP data** — the providers aren't registered. Run `install.cmd` elevated once from the server folder (or reinstall). Events go to the Application log under source **AFPServer**; counters are under **AfpServer Counters** — see [Monitoring](Monitoring).
- **Port 548 already in use** — another program (or an old instance under another session) holds the port. `netstat -ano | findstr :548` shows the owning PID; check it in Task Manager. Only one server runs per Windows session; two different users' sessions would need only one active server.

## Getting more help

- Check the [Known Issues](Known-Issues) page first.
- Look at **Event Viewer → Windows Logs → Application** (source *AFPServer*) for logon/timeout/error entries.
- Reproduce and file a report on [GitHub Issues](https://github.com/anti-matter/Windows_AFP_Server/issues) with: server version (About box), Windows version, Mac client + OS + AppleShare client version, and the authentication method used.
