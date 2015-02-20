To get started with Docker, you will need to download and install Docker.  Once you have Docker installed download the following files into a preferably empty directory:
* tuxedo_docker.zip From this project
* tuxedo121300_64_Linux_01_x86.zip Tuxedo installer from the Tuxedo downloads page
* p19927652_121300_Linux-x86-64.zip Tuxedo patch from My Oracle Support

Unzip tuxedo_docker.zip and execute build.sh as root.  If you don't want to run build.sh as root, then you need to add a group to your system called "docker" and add yourself to that group.  You will need to restart the docker service if you do this and either logout and login or perform "newgrp docker".  At the completion of that shell script you should have an Oracle Linux image that has Tuxedo installed and patched.  To run it use:
    sudo docker run -i -t oracle/tuxedo /bin/bash

This will create a container running the image you just created and leave you in a shell.  From there you can verify Tuxedo is installed and working by copying the simpapp_runme.sh file to a temporary directory and executing it like:
    sh simpapp_runme.sh ~/tuxHome/tuxedo12.1.3.0.0/

That will copy over the simpapp sample source files, build simpapp, create and load the configuration files, boot simpapp, and run the simpapp client.  The output should look like:

    sh simpapp_runme.sh ~/tuxHome/tuxedo12.1.3.0.0/ 
    simpcl.c: In function 'main': 
    simpcl.c:43: warning: incompatible implicit declaration of built-in function 'strlen' 
    simpcl.c:60: warning: incompatible implicit declaration of built-in function 'strcpy' 
    Booting all admin and server processes in /home/tuxtest/foo/tuxconfig 
    INFO: Oracle Tuxedo, Version 12.1.3.0.0, 64-bit, Patch Level 011 
    
    Booting admin processes ... 
     
    exec BBL -A : 
    	process id=45 ... Started. 
     
    Booting server processes ... 
     
    exec simpserv -A : 
    	process id=48 ... Started. 
    2 processes started. 
    Returned string is: IF YOU SEE THIS MESSAGE, SIMPAPP RAN OK 
    Shutting down all admin and server processes in /home/tuxtest/foo/tuxconfig 
     
    Shutting down server processes ... 
     
    	Server Id = 1 Group Id = APPGRP Machine = site1:	shutdown succeeded 
     
    Shutting down admin processes ... 
     
    	Server Id = 0 Group Id = site1 Machine = site1:	shutdown succeeded 
    2 processes stopped. 
    