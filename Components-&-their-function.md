This page contains technical details, generally not required to use the software, describing each component and its function.

### Components:
**ScanForUpdates.sh**: This script runs via the Casper management server on each workstation.  It downloads the config file named in parameter 4 from the URL (configServer line 17) and scans the computer for applications listed in that file.  It will then record any applicable update required into its a data file /usr/local/updateTool/updaterInfo.txt.  

**DEVApplicationUpdateControl.plist**: An example config file.  Xcode is the recommended editor.  This file contains each application to scan for on the local machine.  Acceptable parameters are can be found in (https://github.com/tmhoule/AppUpdates/wiki/Config-PLIST-Fields)
	
An entry is NOT required for Apple or Adobe RUM updates.  The due date will be automatically set to 11:30PM the day after the update is first seen by the computer.  If you'd like the update required sooner, enter the exact name of the Apple update and use a Source of Apple and DueDate.  
	
**build.sh**: basic shell script to create an installer package to distribute to clients. Or use the PKG in the repo, no customization needed.  Below is what is included in the client package.

 llupdatetool: main directory of source code.
* Applications: Utilities: App Update Tool.app -  This is the GUI application for end users to list applicable updates on their computer.  They can install updates and force a refresh of required updates.
* Library: LaunchAgents: edu.mit.BitBarLaunch.plist - A launchAgent to open BitBar on login.  
* Library: LaunchDaemons: edu.mit.updateToolKickerGUI.plist - A launchDaemon run the script to open the GUI program for the user when an update is detected and is NOT overdue.
* Library: LaunchDaemons: edu.mit.updateToolKickerOverDue.plist - A launchDaemon to run the script to scan for overdue updates and force an install if one is detected.
* Library: LaunchDaemons: edu.mit.updateToolInstaller.plist - Sets up a watched folder and processes any updates needing to be installed.
* usr: local: updateTool: updateKicker-popup.sh - This script will open the GUI update tool if an update is seen as being required on the computer.
* usr: local: updateTool: updateKicker-overdue.sh - This script will prompt/force the update if an update is past the due date and needs to be installed.
* usr: local: updateTool: updateInstaller.sh - Does the actual leg work of installing updates.  
* usr: local: updateTool: openPopUP.sh  - this script launches the GUI tool.  Used by BitBar menu bar so users can select that to open the GUI tool
* usr: local: updateTool: open BitBar.sh - because it crashes sometimes, this script will kill and relaunch bitbar.  
* usr: local: updateTool: Contents: Info.plist - contains version information allowing the tool itself to be updated by itself.
* usr: local: updateTool: updateToolTouchFiles - the watched directory. A file dropped in here will be processed by updateInstaller.sh to apply the update.
* usr: local: updateTool: Logos: logo.png - logo used by popups to show the user. Change it to customize jamfhelper popups.
	
Scripts: postinstall - this script is used by build.sh to set the correct permissions on installed files.  

UpdateToolEA.sh - An extension attribute for Casper that shows if any of the updateTool files have been tampered with by comparing the MD5 value.  Add this Extension Attribute to Casper, then you can force a reinstall for users that mess with the code.  It's optional.

App Update Tool - the source code for the GUI tool is in a different repository.  AppUpdatesGUI

_______________________________________________________
### BitBar:
This tool leverages BitBar. (http://getbitbar.com/)  BitBar is not required, but highly recommended.  You should have it installed and configured on workstations before installing the LLUpdateTool.  Note that the BitBar plugins directory should be set in the root library before the client package is installed on client machines, else it won't be seen and AppUpdates will use JamfHelper for notifications.
    defaults write /Library/Preferences/com.matryer.BitBar.plist pluginsDirectory -string "/usr/local/bitbar"
If you do not have BitBar, the update tool will use Jamf's notify commands.

