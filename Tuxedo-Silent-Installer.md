In the installers directory are some files to help with the silent installation of Tuxedo.  The scripts and responses are primarily targeted towards those wanting to get Tuxedo installed quickly on the Samples VM.  Since we can't distribute Oracle Tuxedo (or most other Oracle products), we need to have the user download the installers.  But after that, we can provides scripts to automate the installation and/or configuration of those products.

So in the installer directory there is:

1. tuxedo12.1.3_silent_install.sh - This script will perform a silent install of Tuxedo 12.1.3.  It assumes that the Tuxedo 12.1.3 installer has been downloaded to the ~/Downloads directory, as well as this shell script and the response file listed next.
2. tuxedo12.1.3.rsp - This is a saved responses file for a Tuxedo 12.1.3 install.

To use these files, place both of them in ~/Downloads, download the Tuxedo 12.1.3 64bit Linux installer also to ~/Downloads, and optionally the latest Tuxedo patch set to ~/Downloads, and then invoke tuxedo12.1.3_silent_install.sh using:

    sh tuxedo12.1.3_silent_install.sh [patch-filename [tuxedo-installer-filename]]

where patch-filename is the name of the patchset zip file downloaded from My Oracle Support, and tuxedo-installer-filename is the name of the Tuxedo 12.1.3 installer from OTN.

Tuxedo will be installed to ~/tuxhome, without LDAP support, and a tlisten password of oracle.

There is also a runme.sh file in the installers directory that you can copy to an empty folder and invoke to copy, build, and run the Tuxedo simpapp application.  If TUXDIR has already been set, you can just invoke the script using:

    source runme.sh

If the TUXDIR environment variable hasn't been set, then use:

    source runme.sh location-of-tuxdir

where location-of-tuxdir is where Tuxedo is installed (probably ~/tuxhome/tuxedo12.1.3.0.0).


