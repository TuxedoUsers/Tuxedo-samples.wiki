# Dockerizing Tuxedo

[Docker](https://www.docker.com/) is a popular tool for helping make use of [Linux containers](http://en.wikipedia.org/wiki/LXC).  Linux containers are basically a lightweight virtualization facility provided in more recent Linux kernels that allow isolated applications to run on a common Linux kernel as though they were in totally separate environments.  As well the containers can have resource constraints put on them to limit memory and CPU utilization making for a better environment for sharing.

There is a start at dockerizing Tuxedo in the docker folder.  It is basically modeled after the work Bruno Borges did in [dockerizing WebLogic Server](https://github.com/weblogic-community/weblogic-docker).  One of the issues is that you can't really create a docker image that contains Oracle software that you plan to distribute.  So what Bruno did was to create a script that basically automates the creation of a docker image containing WLS.  That's basically where the stuff in the docker folder sits.

It might be interesting to automate the creation of a docker image that contains the necessary components to 