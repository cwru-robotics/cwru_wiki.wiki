## Running Alexa Demo (ROS Side)
To run the Alexa demo, you will need to start a few nodes.
 - First, connect to Baxter's ROS master.  Use `baxter_master` or `./baxter.sh`
 - Then, start the trajectory interpolator: `rosrun baxter_traj_streamer traj_interpolator_as`
 - Then, cd to baxter_playfiles `roscd baxter_playfiles`
 - Then, run the baxter_multitraj_player: `rosrun baxter_playfile_reader baxter_multitraj_player`
 - These should all be run on a Baxter master URI.