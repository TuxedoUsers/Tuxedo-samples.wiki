In the installers directory are some files to help with the silent installation of Oracle Database. The scripts and responses are primarily targeted towards those wanting to get Oracle Database installed quickly on the Samples VM. Since we can't distribute Oracle Database (or most other Oracle products), we need to have the user download the installers. But after that, we can provides scripts to automate the installation and/or configuration of those products.

So in the installer directory there is:

1. database12.1_silent_install.sh - This shell script will invoke the Oracle Database installer in silent mode and use the response files also located in this directory.  It assumes that the Oracle Database installation kit (2 large zip files) has been downloaded from OTN to the ~/Downloads directory.  
2. database12.1.0.2.0.rsp - This is the saved response file to perform the silent install.
3. database12.1_config.rsp - This is the saved response file for the database configuration wizard.

To use these files, place them along with the Oracle Database installer downloads from OTN in the ~/Downloads directory.  Then invoke the silent installation script using:

    sh database12.1_silent_install.sh

This will install and configure Oracle Database.  The passwords are welcome1 and the SID is orcl.  It currently installs as a non-container database.

