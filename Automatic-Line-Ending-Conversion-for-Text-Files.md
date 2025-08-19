# Automatic Line Ending Conversion for Text Files

Beginning with version 2.1 of the server, admins can configure the server so that it will automatically convert classic MacOS line endings to Unix line endings when text files are saved to, or read from, the server. Class MacOS uses carriage returns (CR) to signify new lines, while Unix systems use the linefeed (LF) character. If you save a file to the server using CR line terminations, then files will be generally viewable on Windows or Unix systems. This holds particularly true when viewing, editing, or comparing files in source control systems such as GitHub.

To configure which files should be converted when saving/reading is done in the main configuration window. See red highlighted area in the image below.

The server determines which files to convert based on the file's name extension (the letters following the dot `.` at the end of a file name. The default extensions are `.p;.cp;.cpp;.c;.hpp;.h;.txt`. To add additional extensions, just enter them at the end of the line and be sure all extensions are separated (delimited) by a semicolon `;`. Also, be sure to include the period in the extension (e.g. `.txt`).

<img width="986" height="604" alt="image" src="https://github.com/user-attachments/assets/ac388f31-08be-40d7-9c74-48dc7ec54793" />

