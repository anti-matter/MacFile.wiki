# Known Issues

## 680x0 Macs

In order to get a 680x0 Macintosh to mount a volume over TCP/IP, you need to:

1. Install 7.5.x with OpenTransport 1.3 (I have not tried older systems, but it may work).
2. Copy an AppleShare client file (which appears in the Chooser) from _**MacOS 8.0**_ to your system 7.5.x installation, or...
3. Install MacOS 8.0 on your system if you can.

The issue is that most 680x0 Macs, like SE/30, Color Classic, and Quadra 700 will crash when you attempt to mount a TCP/IP volume from the Windows server UNLESS you are running AppleShare Client 3.7.1 from MacOS 8.0. This is the ONLY AppleShare client I've found to work with 68K macs and AppleShare over TCP/IP. You will find that MacOS 8.1 will crash when mounting an AppleShare over TCP/IP volume, so you need to copy the AppleShare Client from MacOS 8.0 to your 8.1 installation.

Other AppleShare Clients can mount TCP/IP shares from MacOS 9 systems without any issue.

## Renaming files & directories

Renaming files and directories to long names: For files with long names (longer than 32 characters), you can read them from the server and copy them to the server. However, you cannot rename an existing file on the server to a longer name. I don't know why this is, the client stops the action without even making a request to the server, so this looks like a client issue.

## Cleartext passwords are limited to 8 characters

The classic cleartext UAM carries a fixed 8-byte password field, so passwords longer than 8 characters are truncated and logins fail. This is a protocol limitation, not a server bug. If your Windows password is longer than 8 characters, either log in with **DHCAST128** from a Mac running **Mac OS 9 or later** (up to 64 characters), use the XOR-capable [AppleShare IP Browser](https://github.com/anti-matter/AppleShare-IP-Browser), or use a short password on a dedicated Mac-login account.

## Changing Passwords

There appears to be a bug in the MacOS X AppleShare client that prevents the changing of passwords when the password is expired. This is supposed to be allowed but I cannot find a way around it.

## Guest access on modern Windows

Since Windows 10 build 1709, Windows disables unauthenticated *network* guest access. Even with **Allow guest access** checked on the server, guest logons mapped to the built-in Guest account will usually be refused by Windows itself. Use a regular user account for the Mac instead.

## Tested Mac Clients

This server has been tested with MacOS 7.5.3, 7.6, 8.0, 8.1, 9.2.1, and MacOS X 10.4 & 10.5 clients. Please let me know if any other clients work (or don't). For 68K machines, all OS versions were tested with AppleShare Client 3.7.1 and OpenTransport 1.3.

Additionally, [AppleShare IP Browser](https://github.com/anti-matter/AppleShare-IP-Browser), a file browser designed to run on all classic macs using System 7.0 or later and either MacTCP or OpenTransport, has been thoroughly tested against this server.
