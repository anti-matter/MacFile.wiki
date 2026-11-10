# Automatic Line Ending Conversion for Text Files

Beginning with version 2.1, admins can configure the server to automatically convert classic MacOS line endings to/from Unix line endings when text files are saved to, or read from, the server. Classic MacOS uses carriage returns (CR) to signify new lines, while Unix systems use the linefeed (LF) character. If you save a file to the server using the Classic MacOS CR line terminations, files will be generally unviewable on Windows or Unix systems. This holds particularly true when viewing, editing, or comparing files in source control systems such as GitHub.

Conversion happens **on the wire only**: files are stored on the Windows disk exactly as the Mac wrote them; the server translates CR↔LF while data flows.

## Configuring which extensions convert

Open the configuration window and expand **Advanced Settings**. The explanation reads: *"Line endings in files with these extensions convert to Unix (LF) when saved to the server and back to Macintosh (CR) when read by Mac clients."* Enter the extensions in the edit box (up to 128 characters, semicolon-delimited, each extension including its leading dot). The defaults are:

```
.p;.c;.cp;.cpp;.h;.hpp;.txt
```

To add more, append them separated by `;` — e.g. `;.m;.asm`.

<img width="800" height="400" alt="image" src="https://github.com/user-attachments/assets/64672231-f367-4958-b261-a02b167a9084" />
<br>
<br>

## Using this with Git (and other source control)

This feature was included primarily to better enable source control for coding projects of Classic Macintosh applications. The repository can exist and be managed on the Windows machine and the repo folder can be shared to Mac clients who can read, edit and save the files from the share. Source files can then be viewed online (e.g. on GitHub) with correct line terminations.

CRLF line endings are explicitly not supported. Ensure your git repo is set to checkout and check-in text files as using LF for line endings. To configure this properly in your git repository, create a `.gitattributes` file at the root of your repository. It should look something like this:

```
# Ensure all text files use LF line endings
* text eol=lf

*.txt text eol=lf
*.p text eol=lf
*.c text eol=lf
*.cp text eol=lf
*.cpp text eol=lf
*.rez text eol=lf
```

Remember that Git stores only the main data stream — if your sources have meaningful **resource forks**, see [Resource (.res) File Support](Supporting-Resource-Files-for-Source-Control) so they survive check-in too.
