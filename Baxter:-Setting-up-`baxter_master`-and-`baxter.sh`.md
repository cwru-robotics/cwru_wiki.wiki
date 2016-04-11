### Setting up `baxter_master` and `baxter.sh`
To use the terminal command `baxter_master` to set your `ROS_MASTER_URI` to Merry's ROS master, you will need to do a few things.
 - Get the baxter.sh file and set it up according to this page: http://sdk.rethinkrobotics.com/wiki/RSDK_Shell
 - For the `baxter_hostname`, enter `baxter01.case.edu`
 - For the `your_ip` field, do not enter anything.
 - For the `your_hostname` field, enter `atlasN.case.edu` for whichever atlas machine you are using.
If you are using your own computer, use your own CWRUNet hostname, or your IP.  **You cannot use both a ROS_IP and a ROS_HOSTNAME, so pick one or the other.**
 - Open up your `~/.bashrc` and make a new alias to your baxter.sh file.  Do something like this: `alias baxter_master='(cd ~/ros_ws && ./baxter.sh)'`
 - In the case above, my baxter.sh file is located inside the directory `~/ros_ws`.  If yours is, too; you can use this exact command.
 - Source your bashrc, and you should now have access to baxter_master.