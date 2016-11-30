### E-stop reset procedure [no longer needed]
To make Baxter work after the emergency stop has been pressed, you will need to do the following because of a bug introduced in firmware version 1.2.0.
 - Release the e-stop after you have engaged it.
 - Power off the robot.
 - When the robot is fully off, unplug the robot from AC power.
 - Wait 10 minutes.
 - Plug the robot back in and power on.  All should work now.  Do not engage the e-stop again unless absolutely necessary.