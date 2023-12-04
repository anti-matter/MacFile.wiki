### Installing the server

To install or upgrade, unzip the file you downloaded from the release section, navigate to the unzipped folder and run (double click) `install.cmd`. The install script will elevate to administrative privileges so it can install the package in the `Program Files (x86)` folder on your primary drive as well as install the necessary components to enable PerfMon counters and Event Viewer output.

Once the install script completes, double-click the new server icon on your desktop to start the server application.

If you wish to uninstall the application, you can do so easily by running the batch file located in the folder with the '-u' switch. e.g. `install -u`

_NOTE: you will require administrative privileges to install the server as well as each time you start the application thereafter._

If you want the AFP server to start each time Windows boots, then you will have manually add it to the startup group. I am considering adding this automatically in a future release.

### **Configuring the server and sharing volumes to Macintosh clients**

Once the server has been installed, it should be automatically started. To configure the server, click on its icon located in the system tray.

![afp_tray](https://github.com/anti-matter/Windows_AFP_Server/assets/6510597/f4078c82-c9a5-4281-93e6-0e8f8767ccce)

When clicking on the AFP Server icon, the main configuration window will open.

![afp_main](https://github.com/anti-matter/Windows_AFP_Server/assets/6510597/63c48cc0-1563-4a92-a4ff-2189d1294989)

Shared volumes that appear to Mac clients are actually just folders designated as AFP shares on the Windows server. To share a new folder, click **New** and choose the folder you want to share in the selection dialog. To remove, just select the share in the share list and press the **Remove** button.

### **Managing user access**

User access to AFP shares is managed the same way you would manage access to SMB file shares to Windows users. i.e. use the Windows user management and folder access tools. The AFP Server uses the built-in Windows access and permissions capabilities, so however the shared folder(s) are configured for access in Windows, is how they we will be available to Mac users.

The AFP server supports authentication to Windows accounts. Supported methods are Cleartext (for older clients) and DHCAST128 which provides encrypted password authentication. You can disable Cleartext authentication by checking the **Disable clear text logins/require encryption** checkbox (recommended).

_NOTE: It is HIGHLY recommended that you do NOT use Cleartext authentication on public networks. Using Cleartext, your password is passed in the clear to the AFP server, so it can be intercepted easily._

_NOTE: Starting with Windows 10 build 1709, network guest access is disabled. This means that the **Enable guests to login** checkbox does not work and guests cannot logon, even if the box is checked._

_NOTE: Windows no longer allows non-admin remote users to have write access. This means that only users who have admin privileges have both read AND write access to any file share._

If you wish to limit the number of simultaneous connections, just enter the desired maximum connections in the **Maximum simultaneous** edit box. Entering 0 will make the connections allowed unlimited.

### **Login Messages**

If you want users to see a message each time they log into your server, then you can do so just by entering it in the **Login Message** edit box.

### **Shutting down the server**

You can shutdown the server by pressing the **Shutdown Server** button. Doing so will send a message to all connected clients that the server is going offline so they can gracefully unmount any mounted shares.

### **Creating a "Drop Folder"**

It is possible to set permissions on a folder so that users can drop files onto it in order to upload them to the server, but will not have access to view the folder's contents to see what others have uploaded. The image below shows what a drop folder looks like in the Mac's Finder - a folder with a belt around it and a downward pointing arrow.

![dropfolder](https://github.com/anti-matter/Windows_AFP_Server/assets/6510597/8973c6fa-f805-4f56-896a-1e6b668678d0)

To setup, from Windows File Explorer:
- Select the folder you wish to become a drop folder, then right-click and select Properties
- Select the user or group you wish limit actions on this folder to only writing
- Select Advanced, Add, then "Show advanced permissions" in the top right corner.

![DropFolderConfig](https://github.com/anti-matter/Windows_AFP_Server/assets/6510597/0dc5f541-7d33-45f9-8793-6db877456447)

- Then, set the advanced permissions like the example below, make sure the **Type** in the dropdown is set to **Deny**

![DropFolderConfig2](https://github.com/anti-matter/Windows_AFP_Server/assets/6510597/d83e1bb6-6795-42b3-958c-82b41ad0a3dd)
