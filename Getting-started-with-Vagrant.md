To get started with Vagrant, you will need to download and install Vagrant and VirtualBox.  Once you have those installed, you will need to download:
* tuxedo_vagrant.zip From this project
* tuxedo121300_64_Linux_01_x86.zip Tuxedo installer from the Tuxedo downloads page
* p19927652_121300_Linux-x86-64.zip Tuxedo patch from My Oracle Support

Unzip tuxedo_vagrant.zip into a preferably empty directory.  The install script that provisions the VM assumes that the Tuxedo kit and patch kit have been downloaded the ~/Downloads.  If you put them in a different directory, you will need to edit tuxedo.vagrant and modify the value of KIT_LOCATION. Then use the vagrant up command to create a new VirtualBox VM that has Tuxedo installed and patched.  You can then log into the VM using the vagrant ssh command.