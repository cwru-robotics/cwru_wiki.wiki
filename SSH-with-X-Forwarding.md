### SSH with X Forwarding

If you would like to connect to a remote computer and have some graphics forward from that computer to yours, you can try this:

`ssh -X username@remotecomputer`

For example, a user with the CWRU ID abc123 connecting to the Jennings lab computer o405-u12 could use:

`ssh -X abc123@o405-u12.case.edu`

This will begin an SSH session with X forwarding.  For use in ROS, it won't be very good for most things.  Simulations will be nearly impossible, but you may be able to get away with some stuff such as *gedit*, *sublime-text*, or some other light graphical apps.