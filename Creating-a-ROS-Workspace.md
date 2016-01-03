### Creating a ROS Workspace

In order to develop code that will run using ROS, you will need to create a ROS workspace.  After installing ROS from ros.org, you should open up terminal and execute the following commands.

 - `mkdir -p ~/indigo/src`
 - `cd ~/indigo/src/`
 - `catkin_init_workspace`
 - `cd ../`
 - `catkin_make`

You've just created and compiled a new empty workspace called 'indigo'.