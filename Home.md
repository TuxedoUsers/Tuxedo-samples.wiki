# Welcome to the Tuxedo-samples wiki!

## See What's New
Check out the [What's New](https://github.com/TuxedoUsers/Tuxedo-samples/wiki/What's-New) page to see the latest happenings.

## Getting Started with git and GitHub
Until the project gets more involved, it's probably simplest just to stay on the master branch, although if you're comfortable with git, please feel free to create branches.  For a trivial introduction to git, see [git in a nutshell](https://github.com/Tuxedo-Samples/Tuxedo-samples/wiki/git-in-a-nutshell).

## Getting Started with Tuxedo
To help people get started, Gary Jones has created a baseline VirtualBox VM.  It can be downloaded at: http://littles.name/tuxedodemos/TuxedoSamplesVM/

An updated version of the VM can be found at:  http://littles.name/tuxedodemos/Tuxedo%20Samples%20VM%20V2/

----
Once you have the VM running, you can download Tuxedo from [here](http://www.oracle.com/technetwork/middleware/tuxedo/downloads/index.html?ssSourceSiteId=ocomen).  Select the Tuxedo 12cR2 for Linux x86-64.  As well download the latest Tuxedo rolling patch from [My Oracle Support](https://support.oracle.com/) and select the Patches & Updates tab.  From there use the patch search operation to find the latest Tuxedo 12.1.3 rolling patch kit.

Once you have those downloaded into your VM (in /home/tuxtest/Downloads), download these two file from the installer folder of this project:
* tuxedo12.1.3_silent_install.sh
* tuxedo12.1.3.rsp

Then simply invoke tuxedo12.1.3_silent_install.sh giving the name of the patch kit file and the Tuxedo installer file if you downloaded a different patch than RP010 or a different installer than the Tuxedo 12.1.3 (although I don't know if other version can be installer this way).  The script will install Tuxedo and apply the rolling patch all without intervention.

If you want to verify your Tuxedo installation is good, download the runme.sh file also in the installer folder and place it in an empty directory.  Invoke it like:  source runme.sh
It assumes that you've used the above script to install Tuxedo, so that TUXDIR is at /home/tuxtest/tuxhome/tuxedo12.1.3.0.0

The script will copy over the simpapp sample application files, create a ubbconfig file, load the ubbconfig file, build the simpapp client and server, boot the simpapp application, and run the simpapp client.  If that all works, you probably have Tuxedo installed and ready to go.

## Some ideas for projects:

1. [Replacement for bankapp Sample Application](https://github.com/toddinpal/Tuxedo-samples/wiki/Replacement-for-bankapp-Sample-Application)
2. [Dockerizing Tuxedo](https://github.com/toddinpal/Tuxedo-samples/wiki/Dockerizing-Tuxedo)
3. Running Tomcat in Tuxedo Java server
