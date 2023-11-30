### Installing the server

To install, just open the **AFP Server Installer.exe** file you downloaded from the release section.

_NOTE: you will require administrative privileges to install the server as well as each time you start the application thereafter._

### **Configuring the server and sharing volumes to Macintosh clients**

Once the server has been installed, it should be automatically started. To configure the server, click on its icon located in the system tray.

![afp_tray](https://github.com/anti-matter/Windows_AFP_Server/assets/6510597/f4078c82-c9a5-4281-93e6-0e8f8767ccce)

When clicking on the AFP Server icon, the main configuration window will open.

![afp_main](https://github.com/anti-matter/Windows_AFP_Server/assets/6510597/63c48cc0-1563-4a92-a4ff-2189d1294989)

Shared volumes that appear to Mac clients are actually just folders designated as AFP shares on the Windows server. To share a new folder, click the **New** and choose the folder you want to share in the selection dialog. To remove, just select the share in the share list and press the **Remove** button.

_NOTE: Starting with Windows 10 build 1709, network guest access is disabled. This means that the **Enable guests to login** checkbox does not work and guests cannot logon, even if the box is checked._