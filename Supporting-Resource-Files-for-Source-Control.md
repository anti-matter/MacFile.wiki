# Resource (.res) File Support

Another annoyance when using modern source control with retro software projects are resource files. On Classic MacOS resources are kept in a separate file stream, or fork, on disk. The AFP server uses a separate NTFS file stream to store resource information. Unfortunately, this stream is not recognized by source control systems such as GitHub and is eliminated when the file is uploaded to the source control store, thereby corrupting and losing the resource data.

In the past, the only way to maintain resource files for projects was to encode the files using binhex or MacBinary. As of version 2.2 of the AFP server, you can now maintain resources for your project in resource files as usual, but now the resource data will be saved on the server in the main data fork instead of a separate, and proprietary, resource stream. The Mac client will not notice any difference. The server ensures that from the Mac's perspective, the data still exists in the resource fork, but since the data is actually in the main data fork, it can be written to/read from source control without any loss of data.

## How To Use This Feature
The server treats any file with the filename extension `.res` as a resource file that will have it's data stored on the server's disk in the primary data fork. Of course, this means that files with a `.res` extension **_cannot_** also contain data in the data fork on MacOS clients. The server will not honor any request to open a data fork of any file with the `.res` extension.

## Additional Extensions Supported
In addition to .res files, other extensions will ensure that the proper file and creator types are assigned to files after their file info has been wiped from the source control system. Supported extension are as follows:

```
static mac_extension_map ext_map[] = {  // NOLINT(misc-use-anonymous-namespace)
    {.extension = L".sit",   .type = "SIT5", .creator = "SIT!"},
    {.extension = L".hqx",   .type = "TEXT", .creator = "SITx"},
    {.extension = L".zip",   .type = "ZIP ", .creator = "SITx"},
    {.extension = L".bin",   .type = "BINA", .creator = "SITx"},
    {.extension = L".txt",   .type = "TEXT", .creator = "ttxt"},
    {.extension = L".img",   .type = "dimg", .creator = "ddsk"},
    {.extension = L".image", .type = "dimg", .creator = "ddsk"},
    {.extension = L".p",     .type = "TEXT", .creator = "CWIE"},
    {.extension = L".cp",    .type = "TEXT", .creator = "CWIE"},
    {.extension = L".cpp",   .type = "TEXT", .creator = "CWIE"},
    {.extension = L".c",     .type = "TEXT", .creator = "CWIE"},
    {.extension = L".h",     .type = "TEXT", .creator = "CWIE"},
    {.extension = L".hpp",   .type = "TEXT", .creator = "CWIE"},
    {.extension = L".pch",   .type = "TEXT", .creator = "CWIE"},
    {.extension = L".pch++", .type = "TEXT", .creator = "CWIE"},
    {.extension = L".prj",   .type = "MMPr", .creator = "CWIE"}, //CW Professional 1 project file
    {.extension = L".mcp",   .type = "MMPr", .creator = "CWIE"}, //CW Professional 4+ project file
    {.extension = L".ppob",  .type = "rsrc", .creator = "MWC2"}, //PowerPlant object file (CW Professional 4+)
    {.extension = L".err",   .type = "MMCH", .creator = "CWIE"}, //Error list
    {.extension = L".res",   .type = "rsrc", .creator = "RSED"}, //Resource file
    {.extension = L".o",     .type = "OBJ ", .creator = "MPS "}  //Library (MPW)
};
```

