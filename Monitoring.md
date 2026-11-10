# Monitoring AFP Server activity

The server reports through the two standard Windows channels: **Performance Monitor** for live activity and the **Event Viewer** for what happened. Both are registered by the MSI installer, or manually with `install.cmd` (elevated) from the server folder. If neither shows AFP data, re-run `install.cmd` once.

## Performance Monitor

Open **Performance Monitor** (Windows Tools → Performance Monitor), pick *Add (Ctrl+N)*, and expand **AfpServer Counters** (multiple instances — one per active connection, plus totals).

![afp_perfmon](https://github.com/anti-matter/Windows_AFP_Server/assets/6510597/9dfdac04-f39a-4aa2-8364-05e0f3db40ac)

| Counter | Meaning |
| --- | --- |
| **AFP Connections** | Number of active AFP connections (sessions). |
| **AFP bytes received per sec.** | Inbound throughput. |
| **Bytes sent per sec.** | Outbound throughput. |
| **AFP Requests per sec.** | AFP requests being handled. |

The live connection count is also visible without PerfMon: the configuration window's status pill and the tray icon tooltip both read *Running · N client(s)*.

## Event Viewer

Open **Event Viewer** (Windows Tools) and look in **Windows Logs → Application** for entries with source **AFPServer**.

![afp_eventvwr](https://github.com/anti-matter/Windows_AFP_Server/assets/6510597/70cd9496-ec95-4279-8bec-b6a5b4d6f04f)

| Event | Level | Message |
| --- | --- | --- |
| 512 | Info | The AFP server is starting up… |
| 514 | Info | The AFP server has shut down… |
| 508 | Info | The client *'%1'* has logged into the server. |
| 506 | Info | The client *'%1'* has logged off the server. |
| 504 | Warning | The client *'%1'* has timed out and its session was terminated. |
| 510 | Info | The AFP volume *'%1'* has completed indexing and is ready for connections. |
| 500 | Error | An internal error has occurred with error code: %1 |

Login/logoff events make the Application log a simple audit trail of who connected from which Mac and when.

## Registering / unregistering the providers manually

These commands are what `install.cmd` runs (and the MSI invokes), from the folder containing `afpServer.man`:

```
wevtutil im afpServer.man          :: event-log messages      (um = unregister)
lodctr /M:afpServer.man            :: performance counters    (unlodctr /M: = unregister)
```
