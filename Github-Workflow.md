**The practice we need to be following is:**

1. Fork the repository
2. Branch your fork of the repository
3. Work on changes in your branch
4. When you are happy with your branch, open a pull request against master
5. Assign someone to review your code
6. Once they think your code is looking good, rebase your commits down into one or a few important ones to get rid of commits like "working on stuff" or "fixed a dumb mistake" (I make commits like this a lot)
 -  You can do an interactive rebase by counting the #n of commits your branch is ahead of master and then, in your branch, doing `git rebase -i HEAD~n` where n is the # of commits your branch is ahead of master.
7. After rebasing, do a force push to your branch to rewrite the history like this: `git push origin +branch_name`
8. After rebasing your commits, the pull request can then be merged into master.

**Things reviewers need to review for:**

1. Style (does the code follow the ROS or Google styleguide?)  You can run a linter on your code to find out!
2. Good APIs
3. Well commented code
4. Doxygen-commented code if applicable
5. Weird math explained and reviewed to be sure it is correct
6. Un-used variables removed
7. Other small catches