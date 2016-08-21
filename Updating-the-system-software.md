#Updating system software
VBIT may be updated from time to time. The latest version will always be on Github. In July 2016 the installation procedure was changed to clone the Github project. This makes it easier to update vbit.

Open a console and type these commands:

    cd vbit
    ./updatesystem

The next time that you start vbit the new software should run. If you have installed the vbit service as detailed in the Teefax section of the Wiki you can use these commands to restart the service

    sudo /etc/init.d/vbit.sh stop
    sudo /etc/init.d/vbit.sh start

Warning. If you have a system that was not installed from Github then the updatesystem script will be missing or won't work. In that case the system should be re-installed. 
