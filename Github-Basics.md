## Github Basics (needs updating)

Throughout much of the robotics and software development world in general, Github is one of the primary ways to share and collaborate on code in a structured environment.  While working on your assignments, you will be expected to maintain your own code repository where all of the work you will be doing will be saved.

### Workflow 

Initially, you will want to create a **fork** of the class repository.  To do this, sign in to your Github account and click the fork button in the top right corner of the repository.

After forking, you will want to **clone** the repository to your ROS workspace.  If you haven't already created a ROS workspace, [do that before cloning](https://github.com/cwru-robotics/eecs-397-f15/wiki/Creating-a-ROS-Workspace).

To clone, navigate to your fork, and find the text box in the lower right side of the page underneath the "settings" button.  It should say something like "HTTPS clone URL".  Optionally, you can set up SSH keys and clone via SSH so you won't need to enter your Github username and password each time you push.  More on that [here](https://help.github.com/articles/generating-ssh-keys/).

After finding the URL, navigate to your source directory and clone the repository.  For example, I could clone the cwru-robotics copy of eecs-397-f15 by running the following commands:

 - `cd ~/indigo/src/`
 - `git clone https://github.com/cwru-robotics/eecs-397-f15.git`

After cloning, you will want to make a **branch** of copy of the repository.  When you make a branch, you essentially make a copy of all of the code in the repository from the branch you were in.  After branching you should **checkout** the branch you created to begin working.  This allows you to work on code, and if you break something or mess up, it won't affect the master branch of working code.  

Additionally, you should always keep a clean master branch that you can sync with the origin's (the repo you forked from) master.  This is because if you were to ever create a **pull request** to contribute code back upstream, you will want to make sure you don't break anything first.

So, as an example, to branch my copy of eecs-397-f15 to work on assignment 1, I can type:

 - `git branch assgn1`
 - `git checkout assgn1`

And now I'm working on a new branch called "assgn1".  Here I can work on code for the first assignment.

The advantages of branching and pull requests are more clear when working with teammates on a group project.  For example, a group leader could have a fork of the class code that everybody might want to work on.  In order for this to work nicely, all of the team members could work on their specific features on different branches.  Once someone is finished with their feature, they can open a pull request to merge it into the branch of the actual assignment that is being worked on.  This way each team member's code can be reviewed and checked to make sure it won't break anything before finalizing the changes.