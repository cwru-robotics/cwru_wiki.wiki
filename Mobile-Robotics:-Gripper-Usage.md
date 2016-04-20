### Gripper Usage
To use the gripper, make sure the gripper's USB stick is plugged into Jinx and the power from AC is ON.
 - First, make sure [cwru_baxter](https://github.com/cwru-robotics/cwru_baxter) is cloned and compiled on Jinx.  It should be as of 4/19/16.
 - Make sure that the gripper can be written to by running `sudo chmod a+rw /dev/ttyUSB*`.  You probably don't need to do this as I added user to the `tty` and `dialout` groups, but it doesn't hurt to be sure.
 - Make sure a roscore is running.
 - Run `rosrun baxter_gripper orig_dynamixel_motor_node`
 - You can now control the gripper by publishing either a `std_msgs::Bool` (0 or 1) to `/gripper_open_close` to open or close the gripper.
 - Example: `rostopic pub gripper_open_close std_msgs/Bool 0` (for open; 1 for close)