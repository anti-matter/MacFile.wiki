# Resource (.res) File Support

Another annoyance when using modern source control with retro software projects are resource files. On Classic MacOS resources are kept in a separate file stream, or fork, on disk. The AFP server uses a separate NTFS file stream to store resource information. Unfortunately, this stream is not recognized by source control systems such as GitHub and is eliminated when the file is uploaded to the source control store, thereby corrupting and losing the resource data.

In the past, the only way to maintain resource files for projects was to encode the files using binhex or MacBinary. As of version 2.2 of the AFP server, you can now maintain resources for your project in resource files as usual, but now the resource data will be saved on the server in the main data fork instead of a separate, and proprietary, resource stream. The Mac client will not notice any difference. The server ensures that from the Mac's perspective, the data still exists in the resource fork, but since the data is actually in the main data fork, it can be written to/read from source control without any loss of data.

## How To Use This Feature

The server treats any file with the filename extension `.res` as a resource file that will have its data stored on the server's disk in the primary data fork. Of course, this means that files with a `.res` extension **_cannot_** also contain data in the data fork on MacOS clients. The server will not honor any request to open a data fork of any file with the `.res` extension.

Pair this with [Line Ending Conversions](Line-Ending-Conversions) so the text sources in the same repo keep sane line endings, and remember `.res` files are binary — mark them binary in `.gitattributes` (`*.res -text`) if you don't use the `* text eol=lf` catch-all with exclusions.

## Additional Extensions Supported

In addition to `.res` files, other extensions get proper Mac file and creator type codes assigned automatically after their file info has been wiped by the source control system, so files still double-click into the right application in the Finder:

| Extension | Type | Creator | Meaning |
| --- | --- | --- | --- |
| `.sit` | SIT5 | SIT! | StuffIt archive |
| `.hqx` | TEXT | SITx | BinHex 4.0 |
| `.zip` | ZIP | SITx | Zip archive |
| `.bin` | BINA | SITx | MacBinary |
| `.txt` | TEXT | ttxt | Plain text |
| `.img` / `.image` | dimg | ddsk | Disk image |
| `.p` `.cp` `.cpp` `.c` `.h` `.hpp` `.pch` `.pch++` | TEXT | CWIE | CodeWarrior sources |
| `.prj` | MMPr | CWIE | CodeWarrior Professional 1 project |
| `.mcp` | MMPr | CWIE | CodeWarrior Professional 4+ project |
| `.ppob` | rsrc | MWC2 | PowerPlant object file (CW Pro 4+) |
| `.err` | MMCH | CWIE | Error list |
| `.res` | rsrc | RSED | Resource file (see above) |
| `.o` | OBJ | MPS | MPW library object |
