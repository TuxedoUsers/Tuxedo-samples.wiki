To get started with Vagrant, you will need to download and install Vagrant and VirtualBox.  Once you have those installed, you will need to download:
* tuxedo_vagrant.zip From this project
* tuxedo121300_64_Linux_01_x86.zip Tuxedo installer from the Tuxedo downloads page
* p19927652_121300_Linux-x86-64.zip Tuxedo patch from My Oracle Support

Unzip tuxedo_vagrant.zip into a preferably empty directory.  To use vagrant in the new directory, switch to that directory and issue the "vagrant init" command.  That will set up the directory to be used with vagrant.

The install script that provisions the VM assumes that the Tuxedo kit and patch kit have been downloaded to ~/Downloads.  If you put them in a different directory, you will need to edit tuxedo.vagrant and modify the value of KIT_LOCATION. 

Once you things set up, use the "vagrant up" command to create a new VirtualBox VM that has Tuxedo installed and patched.  If all goes well, you will have a running VirtualBox image with Tuxedo installed.  You can then log into the VM using the "vagrant ssh" command.

If you wish to verify that Tuxedo is properly installed, connect to the VM using "vagrant ssh", then copy the provided simpapp_runme.sh script to an empty directory and invoke it passing it the location of the Tuxedo home as in:
    sh simpapp_runme.sh ~/tuxHome/tuxedo12.1.3.0.0
