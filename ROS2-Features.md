# ROS2 Features

## Why ROS2?

ROS1 reaches its End-of-life (EOL) support in May 2025, specifically for ROS Noetic. No 'O' version of ROS1 is in development. ROS Melodic reaches EOL in May 2023. Melodic happened to be the last distribution supporting python2 which reached its EOL at the beginning of 2020. ROS2 has slowly been under development and getting better since 2014. Currently, ROS2 Foxy Fitzroy is the most recent stable release but also reaches its EOL in May 2023.

_"I've been using ROS for years and all my packages work on my specific robot so why take the time to learn a whole new system?"_ you ask? Well, a lot of that is true. If you continue to use legacy code, it is entirely likely that your code will continue to work in its own bubble. However, allow me to point out some advantages to updating.

- __Community support__ - This is the largest advantage. Your code may work in a bubble, but the community will continue to move on and create cool new things so you don't have to.
- __Streamlined code__ - Especially with the object-oriented focus, ROS2 allows for more modular code that can be shared and used in different circumstances much more easily.
- __Additional Features__ - ROS2 was developed to address a number of holes that were somewhat implemented in ROS1 through patches created by community developers, but not included in the core libraries. Some of these problems to address are Security, Safety Operations, Certification and Real Time operations. This would allow ROS to be implemented more broadly across industry.
- __Language Agnostic__ - While python3 and C++ remain the predominate languages for ROS development, the ROS Client Library (RCL) is a unified underpinning written in C to accommodate any language adaptation to develop ROS applications.
- __System Agnostic__ - While ROS1 was originally developed for Ubuntu Linux distributions, ROS2 aims to become truly multi-platform including the ability to install plugins on microcontrollers and embedded systems

### ROS versions and Ubuntu versions

ROS releases pair with Ubuntu Distributions intentionally and release a stable version around the same time (about every 2 years). In addition to the reasons listed above, keeping up with the latest ROS distro will work nicely keeping up with the most up to date and secure operating systems.

|ROS1 Distro | EOL | ROS2 Distro | EOL | Ubuntu Distro| EOL |
|---|---|---|---|---|---|
|~~Kinetic~~ |April 2021|~~Crystal~~|December 2019|~~16.04~~|April 2021||
|Melodic|May 2023|~~Dashing~~|May 2021|18.04| April 2028|
|Noetic|May 2025|Foxy|May 2023|20.04|April 2030|

for more information about [ROS1 Distributions](http://wiki.ros.org/Distributions) and [ROS2 Distributions](https://docs.ros.org/en/rolling/Releases.html), visit docs.ros.org and wiki.ros.org

### Should I learn ROS1?

First of all, yes, if you intend to help develop ROS2 more quickly for the greater ROS community or for your organization specifically. ROS2 isn't complete yet and there are many commonly used packages that have yet to be updated. Learning ROS1 will help you with that. Unfortunately, If you know ROS2 already and want to learn ROS1, this wiki isn't specifically for you, BUT there may be some points that are still helpful. The [ROS CLI guide](https://github.com/ninjajoe9/ROS-ROS2-Guide/wiki/ROS-CLI) is useful in finding the syntax for a command in the 'other' ROS, in both directions. Second, the rest of this article is specifically for highlighting features that are unique to ROS2, so if you're trying to figure out how to implement something in ROS1 and can't find it, this article might be able to confirm that it just doesn't exist in ROS1 natively and you can move on.

### ROS1 Bridge

ROS1 bridge is package that allows you to run ROS1 packages in ROS2 while your node transition in still in progress. Unfortunately, it does not allow you to run ROS2 items that can communicate back to an independently running ROS1 instance. If ROS2 is involved, it must be the prime software.

For more information on the [ROS1 Bridge](https://index.ros.org/p/ros1_bridge/) see ros.org

#### Tips for running and sourcing ROS1 and ROS2 workspaces simultaneously in Linux

The `.bashrc` file in the home directory is commonly sighted as the easiest way to source your workspaces in many ROS1 and ROS2 tutorials. The easiest way I have found to keep them straight when developing in parallel, is simply to create multiple files names `.bashrc_ros1`, `.bashrc_ros2` etc. simply put the appropriate main distribution and `setup.bash` source commands at the end of the `.bashrc` file, rename and save them separately. Then you just need to append with the correct extension for the desired distro. Note: this can be done for multiple distros of ROS1 and ROS2 and a variety of workspaces in both versions. Just ensure you have a unique naming scheme to differentiate between them.

## ROS2 Specific changes

This guide isn't intended to teach you all of ROS2 or ROS1, just serve as a guide while updating from one system to the other to assist in rapid transition and avoid pitfalls. The information below are the more salient points and big changes to the everyday ROS user that you might come across.

### No roscore

ROS2 has no `MasterNode` and therefore no need for a roscore to manage inter Node communication. This also means there is no parameter server. All nodes handle their own TPC/UDP based messaging though inter-process communication or socket communication. The advantage is that communication can happen truly independently and there is no single point of failure in the system. The disadvantage is more overhead is generally required to run the same system, although techniques of minimizing this are also getting better.

### File system changes
ROS1 and ROS2 hold the locations of different program types in the file structure differently. This is partially because of how catkin and colcon build the packages, but also because of ROS2 aim to become language agnostic. required Below are the file trees of a ROS1 workspace as opposed to a ROS2 workspace.

__ROS1 Package File tree__
```
~/catkin_ws
├── build
├── devel
└── source
    ├── CMakeLists.txt
    ├── robot_bringup
    │   ├── CMakeLists.txt
    │   ├── launch
    │   │   └─ my_robot.launch
    │   └── package.xml
    ├── robot_msg
    │   ├── CMakeLists.txt
    │   ├── msg
    │   │   └─ Status.msg
    │   ├── package.xml
    │   └── srv
    │        └─ DoTask.srv
    └── robot_packages
        ├── CMakeLists.txt
        ├── include
        ├── package.xml
        ├── scripts
        │   ├─ package1.py
        │   ├─ package2.py
        │   └─ package3.py
        └── src
             ├─ Node1.cpp
             └─ Node2.cpp
```
Things to note in this version are that Python and C++ files are stored in the same package but under two directories `scripts` and `src` respectively. (As usual, this isn't an exhaustive file tree but I did want to present a number of common number of source directories such as launch files and message types)

__ROS2 Package File tree__
```
~/Ros2_ws
├── build
├── installed
├── log
└── source
    ├── robot_bringup
    │   ├── CMakeLists.txt
    │   ├── launch
    │   │   └─ my_robot.launch
    │   └── package.xml
    ├── robot_interfaces
    │   ├── CMakeLists.txt
    │   ├── msg
    │   │   └─ Status.msg
    │   ├── package.xml
    │   └── srv
    │        └─ DoTask.srv
    ├── robot_cpp_pkgs
    │   ├── build
    │   ├── CMakeLists.txt
    │   ├── include
    │   ├── install
    │   ├── log
    │   ├── package.xml
    │   └── src
    │        ├─ Node1.cpp
    │        └─ Node2.cpp
    └── robot_python_pkgs
        ├── my_py_pkg
        │   ├─ package1.py
        │   ├─ package2.py
        │   └─ package3.py
        ├── package.xml
        ├── resource
        ├── setup.cfg
        ├── setup.py
        └── test
```
Three main things to notice in the difference between ROS1 and ROS2. First, The Launch file tree and the interfaces file tree are internally the same. Second, C++ and Python packages are abstracted one level up and are on the same level as a whole package system unto themselves. Finally, the internal structure of the C++ and Python packages are significantly different. This is because you're able to build piecewise as you work and do not need to rebuild an entire workspace to continue development.

Since C++ and python are the two predominate ROS languages, ROS1 took the compiled nature of C++ and interpreted nature of Python and built the structure accordingly so they could execute together. ROS2 changed the architecture of ROS so everything is underpinned by a unified ROS client library, (rcl)  written in C that everything is then built on, putting both languages (and any additional languages that follow) on equal footing. These additional languages would exist along side C++ and Python and their internal structure would depend exclusivly on the method in which that language is compiled.  


### Remapping

ROS2 employs a renaming/remapping scheme to allow multiple instantiations of a package running simultaneously. See [Anonymous Nodes](https://github.com/ninjajoe9/ROS-ROS2-Guide/wiki/ROS2-Features#anonymous-nodes) below for the ROS1 functional equivalent. See [ros2 run](https://github.com/ninjajoe9/ROS-ROS2-Guide/wiki/ROS-CLI#ros2-run) to view syntax of how to rename/remap.


## ROS1 Specific Features (that you may miss)

Why does this section come after ROS2 features? This article is mainly about what you can expect out of ROS2, but I wanted to ensure I created a place to discover why the thing you are trying to do isn't working because _'surely the ROS2 developers would have included this feature if I could only find it'_. Unfortunately I have found that is not always the case. This list, again, is non-exhaustive, but will be updated to add things I miss from ROS1 as I find them. If you DO know of a way to implement these things, please leave a note in the issues and I will gladly retract any of these paragraphs.

### Anonymous Nodes

This is not a feature in ROS2. As mentioned above, ROS2 relies on remapping to name nodes differently, but also, if you DO start two nodes with the same name the system will not automatically terminate the first node. Both will exist, but you should expect erratic behavior in your system. Uses Anonymous nodes in ROS1 and take the time to rename them in ROS2 (or use launch files to rename them programmatically)

### rosnode kill \<node-name>

This does not exist in ROS2. I had a zombie node running for days that I couldn't figure out how to kill running around like a ghost in my (virtual) machine because I didn't want to reboot my system. Eventually I started killing python processes I didn't recognize until somehow, I couldn't even run `ros2 node list` anymore so I was forced to reboot. The Zombie was gone. The only method I was able to find that might handle this problem is running `ros2 lifecycle set /robot_news_station shutdown` but this only works if the node is set as a lifecycle node (a topic I am only slightly familiar with). My advice, keep track of the nodes you start and stop and be careful about how you terminate a terminal session. I suspect there was some hidden terminal in the background keeping the zombie alive from a launch file I didn't create or close properly. If you have a better solution, please let me know in the issues.
