## Modern Robotic Programming: First Time Login

When logging in to your Jennings lab account or one of the atlas machines, you will need to run a setup script.

 - After logging in to the machine, open up a new terminal.  You can do this by finding the "Terminal" application through the Ubuntu search feature, or by pressing `ctrl+alt+t`.
 - You will need the script to setup your machine, so you need to clone the repository.  `git clone https://github.com/wsnewman/learning_ros_setup_scripts.git`
 - Go inside the _learning_ros_setup_scripts_ directory by typing `cd learning_ros_setup_scripts`
 - You will then need to make the script you want to run executable.  Do this by typing `chmod +x setup_workspace_learning_ros.sh`
 - If you type `ls`, you should see _setup_workspace_learning_ros.sh_ as a different color in your terminal window.  This indicates it is ready to run.
 - Run the script.  You will need to run it your github username and email as arguments.  For example, if your github username is **abc123** and your github email is **abc123@case.edu** you should run the script as `./setup_workspace_learning_ros.sh abc123 abc123@case.edu`.  So, do that with your appropriate information.
 - catkin_make should start running and things should begin to be automatically cloned to your new fancy ROS workspace.  This may take a while, especially for a first time build.
 - If everything went correctly, you should now be able to use all of the _learning_ros_ code.