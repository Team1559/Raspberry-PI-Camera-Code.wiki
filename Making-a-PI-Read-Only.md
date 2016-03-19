In order to not corrupt the SD boot card of the raspberry pi when it is running these scripts and being abruptly powered down. We will set up our card with a temporary file system using unionfs that will log files to the RAM on the pi. We also want to configure the pi to be able to easily switch between read only and read-write modes. 

First let's download the packages that we need
    sudo apt-get install unionfs-fuse