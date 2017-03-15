Updates come from three different sources.  JSS, Apple Software Update, Adobe's Remote Update Manager.

Fields for Casper Pro JSS updates
* Source  - REQUIRED - Options: JSS, Apple, Adobe  - Should be JSS for the update tool to look at your JSS for the update.
* InstallPolicy - REQUIRED - The name of the custom trigger to invoke if an update is to be applied.  For example, to update Firefox, create a policy which installs Firefox with a custom trigger of this name.  
* LatestVersion - REQUIRED- The update tool will compare the version on the local machine with this version.  If this version is considered 'later', then the update will be applicable.
* DueDate - REQUIRED -In Apple Date format (ie: Aug 22, 2016, 9:06:25 PM).  After this date, the update will be considered 'overdue' and forced upon the user.
* Path - REQUIRED - the path to the application.  At this time, updates with a different name or location on the hard drive are not updated.  
* MinimumVersion - OPTIONAL - applications below this version number will be ignored.  
* Note - OPTIONAL - ignored field for your personal notes.

Fields for Apple Software Updates
Apple updates listed through softwareupdate are due at 11:30pm of the day after they were first seen by the computer.  If you would like an update due at a different time, Create an entry with the exact name of the update (run 'softwareupdate -l') with a source of 'Apple' and a DueDate in Apple Date format.  This is useful if there is a security update you'd like on your machines immediately.  

Adobe Remote Update Manager 
Adobe updates listed through RemoteUpdateManager are due at 11:30pm of the day after they were first seen by the computer.  If you would like an update due at a different time, Create an entry with the exact name of the update (run 'RemoteUpdateManager --action=list') with a source of 'Adobe' and a DueDate in Apple Date format