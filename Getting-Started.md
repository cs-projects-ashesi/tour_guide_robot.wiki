TGR requires a working installation of ROS Groovy distribution on both Workstation and Turtlebot.

The tutorials from [Ros Groovy Wiki](http://wiki.ros.org/Robots/TurtleBot/groovy) page should have been completed, up to and including [Section 4](http://wiki.ros.org/turtlebot_navigation/Tutorials/Autonomously%20navigate%20in%20a%20known%20map), before attempting the installation of TGR.

It is important that this is done as all of the dependencies that the TGR requires are enabled in those tutorials. Once completed, move on to the next section. This should be done on both TurtleBot and Workstation.

###On Workstation and TurtleBot
#####Create a workspace
[Create a Catkin workspace](http://wiki.ros.org/ROS/Tutorials/InstallingandConfiguringROSEnvironment) which will contain all your ROS packages. It is important that it be a catkin workspace, rather than another kind of workspace like rosbuild.

#####Create a package
[Create a new package](http://wiki.ros.org/ROS/Tutorials/CreatingPackage) named hermes in your catkin workspace. Remember to name the package 'hermes'. Once created add the following dependencies to hermes/package.xml if not already present.
   
```xml
<build_depend>message_generation</build_depend>
<run_depend>message_runtime</run_depend> 
```

###On Workstation
In hermes/CMakeLists.txt, uncomment the following lines of code, adding loc_and_goal.srv and std_msgs to add_service_files() and generate_messages() blocks respectively. The resultant blocks should look like this:


```xml
## Generate services in the 'srv' folder
add_service_files(
   FILES
   loc_and_goal.srv
 )

## Generate added messages and services with any dependencies listed here
 generate_messages(
   DEPENDENCIES
   std_msgs
 )
```

In hermes/CMakeLists.txt add the following block of code to the end of the file
```xml
add_executable(Loc_and_goal_response2 src/Loc_and_goal_response2.cpp)
target_link_libraries(Loc_and_goal_response2 ${catkin_LIBRARIES})
add_dependencies(Loc_and_goal_response2 hermes_gencpp)
```


###On TurtleBot