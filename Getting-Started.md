TGR requires a working installation of ROS Groovy distribution on both Workstation and Turtlebot.

The tutorials from [Ros Groovy Wiki](http://wiki.ros.org/Robots/TurtleBot/groovy) page should have been completed, up to and including [Section 4](http://wiki.ros.org/turtlebot_navigation/Tutorials/Autonomously%20navigate%20in%20a%20known%20map), before attempting the installation of TGR.

It is important that this is done as all of the dependencies that the TGR requires are enabled in those tutorials. Once completed, move on to the next section.

###Creating a workspace
[Create a Catkin workspace](http://wiki.ros.org/ROS/Tutorials/InstallingandConfiguringROSEnvironment) which will contain all your ROS packages. It is important that it be a catkin workspace, rather than another kind of workspace like rosbuild.

###Creating a package
[Create a new package](http://wiki.ros.org/ROS/Tutorials/CreatingPackage) named hermes in your catkin workspace. Remember to name the package 'hermes'.

Once created add the following dependencies your hermes/package.xml
<build_depend>message_generation</build_depend>
<run_depend>message_runtime</run_depend>    

