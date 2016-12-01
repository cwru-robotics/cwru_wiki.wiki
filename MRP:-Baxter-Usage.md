# Baxter Usage for Modern Robotic Programming
1. Make sure Baxter is on.  The robot may be turned on by pressing the large button on the back of the base.
2. Make sure Baxter is connected to CWRUNet via the Ethernet connection on the back.
3. Baxter will be ready for use once the Rethink Robotics logo is on the screen and the Halo on it's head is green.
4. To access Baxter's ROS topics, you must set the `ROS_MASTER_URI` environment variable on your machine to Baxter's IP and `roscore` port.  Since it has a static IP, it's: `129.22.149.130:11311`.  Additionally, your `ROS_IP` must be set to your IP.  To do this, first check to see if anything has already been set by running `env | grep ROS`.
5. To make sure your ROS_IP is set, type `echo $ROS_IP`.  If it isn't set, add the following line to your `~/.bashrc` after using `ifconfig` or `hostname -I` to find your IP.  It will help if you are using a static IP on CWRUNet.  All atlas machines should have static IPs.  The command that should be added to your ~/.bashrc is: `export ROS_IP='x.x.x.x'`.
6. To manually set your `ROS_MASTER_URI` to Baxter's, you may type `export ROS_MASTER_URI='http://129.22.149.130:11311'`.  It may be useful to [set up an alias](http://www.computerhope.com/unix/ualias.htm) to this command to `baxter_master`.  In fact, you may already have it set up as an alias on your machine.  So, you may type `baxter_master` in your terminal to set this.
7. To make sure everything is correctly set up, try typing `rostopic list`.  If you see topics, you're halfway there.  Next, type `rostopic echo /robot/joint_states`.  If a whole load of information pops up, you should be good to go.
8. Make sure to run baxter_master in each terminal you use to run anything related to Baxter.

## Running a playfile
 - "learning ros"
 - `roslaunch baxter_launch_files baxter_playfile_nodes.launch`
 - E.g.: `rosrun baxter_playfile_nodes baxter_playback baxter_r_arm_traj.jsp` (to move just the right arm). Or, `rosrun baxter_playfile_nodes baxter_playback baxter_r_arm_traj.jsp baxter_l_arm_traj.jsp` to move both arms.

## Special Notice on Safety
1. Please always have one of your group members on 'e-stop duty'.
2. Make sure that the arm's workspace is clear of any obstacles.