### Baxter Usage
For your final assignment, you will need control of the Baxter robot, Merry.  Currently, Jinx and Merry are de-coupled and run separate ROS cores.  We will soon hopefully solve this issue by having a direct connection from Baxter to Jinx.

For now, here's what you gotta do.
 - Operate Jinx normally.  Jinx should use whatever techniques you develop to find a table that is a candidate for having a beer on it.  This will likely use the laser scanner.
 - When Jinx is 'mobile', make sure Merry is plugged in to Jinx's inverter. ** It is important to follow the written power guidelines on the inverter.**  Note: It is normal to hear buzzing from Merry while plugged into the inverter.
 - When Jinx is stationary and you are working on code that only will be making Merry move, please have the power strip plugged into wall power.
 - Do not use Merry's e-stop unless there is a real emergency.  If you do, you will need to go through the temporary [e-stop reset procedure](https://github.com/cwru-robotics/cwru_wiki/wiki/Baxter:-E-stop-Reset-Procedure) because of a bug caused by a recent firmware update.
 - Operate Baxter by using a wired workstation.  This means you cannot use atlas5.
  - Set up your 'baxter shell' by following [this guide](https://github.com/cwru-robotics/cwru_wiki/wiki/Baxter:-Setting-up-%60baxter_master%60-and-%60baxter.sh%60).
  - Type in `baxter_master` into a terminal to get on Merry's ROS master.
  - Enable the robot by running `rosrun baxter_tools enable_robot.py -e`.  If this doesn't work, [try this.](https://github.com/cwru-robotics/cwru_wiki/wiki/Baxter:-E-stop-Reset-Procedure)
  - You should now be able to run your code to control Merry!

We are working to get the two robots to be on the same master.  This functionality should be coming soon, but if your group is super fast or something, you may need to input "can coordinates" into your program for Merry to go to the can, and breakpoints in when she should pick up the can on the Jinx machine.  This is sloppy, we know.  We're working on it. :sweat_smile: 