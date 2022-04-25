# ROS Command Line Interface

__TL;DR: if the command was `ros***`, try `ros2 ***` and it will likely work. If it doesn't read more below.__

The ROS command line interface provides a collection of helpful tools and essential commands to quickly navigate and deploy ROS nodes and programs. While many of the utility commands from ROS1 carried over to ROS2, a number were re-classified to accommodate the added functionalities of ROS2 or to conform to a more holistic style.

Below you will find a quick list of identical commands in both ROS1 and ROS2. While not an exhaustive list of all options commands and arguments, using the help option `-h` in the command line can clear up many questions. Additionally for some specific commands, especially those that are related to new ROS2 features, I have included more detailed descriptions, linked below.

## Quick List

__ROS CLI Navigation (No Changes to ROS2)__

| ROS1 Command | Description
| ---| ---|
| `rosdep` | download and install ROS dependencies
| `rospack`  | find ROS package|
| `roscd`  | change directory to a ROS package |
| `rosls`  | list contents of a ROS package|

__ROS production tools__

| ROS1 Command | ROS2 Command | Description
| ---| ---|---|
| `catkin_make` | `colcon build` | [Create Workspace/Build project](https://github.com/ninjajoe9/ROS-ROS2-Guide/wiki/ROS-CLI#create-workspace) |
| `catkin_create_pkg` | `ros2 pkg create` | [Create Package](https://github.com/ninjajoe9/ROS-ROS2-Guide/wiki/ROS-CLI#create-package) |

__ROS execution/debugging tools__

| ROS1 Command      | ROS2 Command | Description
| ---| ---|---|
| `roscore` | N/A ([See ROS2 Structure](https://github.com/ninjajoe9/ROS-ROS2-Guide/wiki/ROS2-Features#no-roscore)) | initiate master node |
| `rosrun <package> <executable>` | `ros2 run <package> <executable> <args>` | [run package execution](https://github.com/ninjajoe9/ROS-ROS2-Guide/wiki/ROS-CLI#ros2-run)|
| `rosnode` | `ros2 node` | [Node](https://github.com/ninjajoe9/ROS-ROS2-Guide/wiki/ROS-CLI#node-commands) viewer and utilities|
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

| ROS1 Command      | ROS2 Command | Description
| ---| ---|---|
|`rqt`|`rqt`|ROS QT utility|
|`rqt_graph`|`rqt_graph`|ROS Node Graph

___

## Command Specifics

Below are listed some specifics for some of these commands that have nuanced options which must be used often in their execution. This list will not cover all the quick commands above, but if not covered, it is likely the options have remained the same after the initial change of command syntax.

### Create workspace

`colcon` is new to ROS2 and made to specifically differentiate from `catkin` in ROS1 (and `rosbuild` in older versions). While it functions the same, there are many new options to expedite build time. Use the -h option to see a detailed description, but two particularly useful options are `--packages-select` to just rebuild a specific package you have been working on instead of all packages, and `--symlink-install` which, when creating python packages, allows continuous development, skipping the build step in between iterations of your code.

### Create package

Since ROS2 is language agnostic you need to specify the build type to tell they system to build you a package specific to the language.

Example:

`ros2 pkg create my_python_robot --build-type ament_python --dependancies rclpy`

this would be different for C++ and any other language you wish to use.

see [ROS2 Build System](https://docs.ros.org/en/foxy/Concepts/About-Build-System.html) for more information

### ros2 run

ROS2 allows for a variety of renaming/remapping options at runtime. See [Remapping vs. Anonymous Nodes](https://github.com/ninjajoe9/ROS-ROS2-Guide/wiki/ROS2-Features#remapping-vs-anonymous-nodes) for more info. some of the more useful options include `--ros-args` further allowing for `-r __node:=<new_node_name>` to rename a node, `-r <topic_or_service_name>:=<new_topic_or_service_name>` to rename a topic, and `-p <parameter_name>:=<parameter_value>` to set parameter values something other than the default.

### Node commands

While most options from ROS1 commands exist in the ROS2 version, Node options are limited to `info` and `list`. Most of the other functions can be emulated in some other command but one that is noticeably missing is `kill`. (see [zombie rant](https://github.com/ninjajoe9/ROS-ROS2-Guide/wiki/ROS2-Features#rosnode-kill-node-name) for more gripes about this missing feature)
