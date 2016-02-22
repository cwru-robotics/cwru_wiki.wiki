## Jinx Setup Instructions

### Important reminders
 - Do not have the charger connected while Jinx is powered on.
 - While Jinx is not powered on, always be sure to have the charger in.

### Jinx setup
 - Unplug the charger
 - Turn on the main robot power by turning the breaker on.  ([Reference Picture](http://i.imgur.com/jsq6sGQ.png))
 - Check the battery voltage indicator.  It should be on the side of the robot either dangling a bit or attached (it will be eventually).  If the voltage is less than 23 volts, the robot should ideally not be used.
 - If you are not planning on SSHing into Jinx, you may wish to connect the DVI cord from the monitor on the mobile cart to the GPU in Jinx's computer.
 - Additionally, you may wish to connect the USB hub for mouse and keyboard control to a USB port on Jinx's computer.  Sometimes, the front panel USB ports do not work so you may need to connect it to a motherboard port.
 - Once everything is connected, you may turn on the computer by pressing the circular power button on the case.
 - After a few minutes, you should be presented with a login screen on the monitor.  You can log in with the standard lab password.

### cwru_base startup
 - Open a terminal and run `chmod a+rw /dev/ttyUSB0` (hopefully you wont need to do this soon)
 - Run cwru_base by running `roslaunch cwru_base start_base.launch`
 - You should now have control of the robot.

### E-stop and safe control
 - One person will have the E-stop remote at all times while using Jinx.  Return the remote to its proper storage place when finished with operation.
 - The chassis e-stop must also be disengaged before running any driving code.