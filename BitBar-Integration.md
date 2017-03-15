Messages to the user about what actions are happening (package is being installed, list of packages are being refreshed, etc.) are display via BitBar or JamfHelper.  BitBar must be installed on the workstation before the client package is installed.  Additionally, it needs pluginsDirectory defined in the root library preferences.  

`defaults write /Library/Preferences/com.matryer.BitBar.plist pluginsDirectory -string "/patch/to/plugins"`

You may also want to enable 'end user mode' if distributing bitbar to your users.

`defaults write /Library/Preferences/com.matryer.BitBar.plist userConfigDisabled -bool TRUE`

Also, unpatched applications are listed in BitBar. 

	![alt tag](https://github.com/tmhoule/AppUpdates/raw/master/ReadMeImages/MenuBar.png)
