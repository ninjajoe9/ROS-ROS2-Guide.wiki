# ROS Command Line Interface

__TL;DR: if the command was `ros***`, try `ros2 ***` and it will likely work. If it doesn't read more below.__

The ROS command line interface provides a collection of helpful tools and essential commands to quickly navigate and deply ROS nodes and programs. While many of the utility commands from ROS1 carried over to ROS2, a number were re-classified to accomadte the added functionalities of ROS2 or to conform to a more holistic style.

Below you will find a quick list of identical commands in both ROS1 and ROS2. While not an exhaustive list of all options commands and arguments, using the help option `-h` in the command line can clear up many questions. Additionally for some specific commands, especially those that are relted to new ROS2 features, I have included more detailed descriptions, linked below.

## Quick List

__ROS CLI Navigation (No Changes to ROS2)__

| ROS1 Command | Discription
| ---| ---|
| `rosdep` | download and install ROS dependancies
| `rospack`  | find ROS package|
| `roscd`  | change directory to a ROS package |
| `rosls`  | list contents of a ROS package|

__ROS production tools__

| ROS1 Command | ROS2 Command | Discription
| ---| ---|---|
| `catkin_make` | `colcon build` | [Create Workspace/Build project](https://github.com/ninjajoe9/ROS-ROS2-Guide/wiki/ROS-CLI#create-workspace) |
| `catkin_create_pkg` | 'ros2 pkg create' | Create Package |

__ROS execution/debugging tools__

| ROS1 Command      | ROS2 Command | Discription
| ---| ---|---|
| `roscore` | N/A ([See ROS2 Structure](https://github.com/ninjajoe9/ROS-ROS2-Guide/wiki/ROS2-Features#no-roscore)) | initiate master node |
| `rosrun <package> <executable>` | `ros2 run <package> <executable> <args>` | run package execution|
| `rosnode` | `ros2 node` | Node viewer and utilities|
| `rostopic` | `ros2 topic` | Topic viewer and utilities|
| `rossrvice` | `ros2 service` | Service viewer and utilities|
| `rosbag` | `ros2 bag` | Record and replay utilities|
| `roslaunch` | `ros2 launch` | Launch a ROS program|
|`rosmsg`| `ros2 interface`| view installed messages/interfaces (msg is a subset of interface in ROS2)|
|`rosmsg`| `ros2 interface`| view installed messages/interfaces (srv is a subset of interface in ROS2)|
|`rosparam`|`ros2 param`| view and interact with parameters|
|`rosbag`|`ros2 bag`| Data recording and replay utility|
|`roswtf`|`ros2 wtf`| General connectivity debugging tool|


__ROS Utilities__

| ROS1 Command      | ROS2 Command | Discription
| ---| ---|---|
|`rqt`|`rqt`|ROS QT utility|
|`rqt_graph`|`rqt_graph`|ROS Node Graph

___

## Command Specifics

Below are listed some specifics for some of these commands that have nuanced options which must be used often in their execution. This list will not cover all the quick commands above, but if not covered, it is likely the options have remained the same after the initial change of command syntax.

### Create workspace

### Create package

Since ROS2 is language agnostic you need to specifiy the build type to tell they system to build you a package specific to the language.

Example:

`ros2 pkg create my_python_robot --build-type ament_python --dependancies rclpy`

this would be different for C++ and any other language you wish to use.

see [ROS2 Build System](https://docs.ros.org/en/foxy/Concepts/About-Build-System.html) for more information

### rosrun

remapping syntax

### Node commands
