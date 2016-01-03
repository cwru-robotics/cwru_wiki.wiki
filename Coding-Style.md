### Coding Style (needs updating)

For this class, you should write your code according to the ROS style guide. For anything not mentioned in the ROS style guide, you should write your code according to the Google style guide as this is what ROS defaults to.  (Or run a linter after writing your code!)

 - [ROS Style Guide for C++](http://wiki.ros.org/CppStyleGuide)
 - [Google Style Guide for C++](https://google-styleguide.googlecode.com/svn/trunk/cppguide.html)
 - [ROS Style Guide for Python](http://wiki.ros.org/PyStyleGuide)
 - [Google Style Guide for Python](https://google-styleguide.googlecode.com/svn/trunk/pyguide.html)

#### Linting

A linter can be useful for checking to see how far off your code is from the style guide.  If you have ROS installed, you can use the ROS linter, [roslint](http://wiki.ros.org/roslint) by running:

 - `rosrun roslint cpplint.py file.cpp`
 - `rosrun roslint pep8.py file.py`

Or, better yet, if you'd like automatic tracking of your C++ code using SublimeText 3, you can use a plugin located [here](https://github.com/lucbettaieb/SublimeLinter-roslint).