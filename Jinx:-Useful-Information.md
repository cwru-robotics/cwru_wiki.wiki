## Jinx: Useful Information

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

### SSH-ing into Jinx
 - To access direct files on Jinx and start base code remotely, you will need to SSH into Jinx's computer.
 - To do this, make sure that Jinx's power and computer are fully on.  This means turning on the main power (with the charger unplugged), and then turning on the computer and waiting a few minutes for the boot sequence to complete.
 - Once the computer has finished turning on and is connected to the network, a new WiFi SSID will be broadcast called "Jinx".
 - Use atlas5 (It uses a WiFi connection) to connect to Jinx's broadcasted network.
 - Try pinging Jinx by running `ping 192.168.0.200`.  If the output of the command is showing bytes received from Jinx's network card, a connection may be successfully established.
 - Connect via SSH to Jinx's computer by running `ssh -X user@192.168.0.200`.
 - You should now have command line access to Jinx.  To open up a new terminal window, you can use `xterm &`.

### Running code on Jinx
 - You will need to obtain Jinx's IP address for this step.
 - Turn on Jinx using the safe procedure described above with the monitor / keyboard hooked up.
 - Once you log in, open up a new terminal (`ctrl+alt+t`).  Jinx's IP should be displayed immediately.
 - At this point, you should also start cwru_base on Jinx. `roslaunch cwru_base start_base.launch`
 - Once you have the IP, you can disconnect all peripherals from Jinx.
 - (Hopefully we'll have an easier step for getting the IP in the future :smile: )
 - From the Atlas workstation set up for use with Jinx (atlas5), open a new terminal and do `jinx_master`.
 - Type in jinx's IP and press return
 - You now have Jinx set as a remote ROS master **for the terminal you ran this command from**
 - You can now run code / rviz, etc from that terminal and it will be as if you are running it on Jinx (since you have access to all of Jinx's topics)
