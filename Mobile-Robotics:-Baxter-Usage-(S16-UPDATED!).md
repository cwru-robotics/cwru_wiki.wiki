### Baxter Usage (Updated)
Update!  To get everything on the same master...
 - `ssh user@jinx-usb` with regular user password on jinx.
 - do a `baxter_master`
 - `roslaunch cwru_base start_base_jinx.launch`
 - Jinx's base should now be on baxter's ROS_MASTER_URI
 - From any wired computer, do baxter_master
 - You should be able to enable and control baxter and drive jinx's motors, etc from this terminal publishing to Baxter's ROS_MASTER_URI