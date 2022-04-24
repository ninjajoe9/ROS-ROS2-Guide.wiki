# ROS2 Features

## Why ROS2?

ROS1 reaches its End-of-life (EOL) support in May 2025, specifically for ROS Noetic. No 'O' version of ROS1 is in development. ROS Melodic reaches EOL in May 2023. Melodic happend to be the last distribution supporting python2 which reached it's EOL at the beginning of 2020. ROS2 has slowly been under development and getting better since 2014. Currently, ROS2 Foxey Fitzroy is the most recent stable release but also reaches it's EOL in May 2023.

_"I've been using ROS for years and all my packages work on my specific robot so why take the time to learn a whole new system?"_ you ask? Well a lot of that is true. If you continue to use legacy code it is entirely likely that your code will continue to work in it's own bubble. However allow me to point out some advantages to updating.

- __Community support__ - This is the largest advantage. Your code may work in a bubble but the community will continue to move on and create cool new things so you dont have to.
- __Streamlined code__ - Especially with the object oriented focus, ROS2 allows for more modular code that can be shared and used in different circumstances much more easily.
- __Additional Features__ - ROS2 was developed to address a number of holes that were somewhat implemented in ROS1 through patches created by community developers, but not included in the core libraries. Some of these probelms to address are Security, Saftey Operations, Certification and Real Time operations. This would allow ROS to be implented more broadly across industry.
- __Language Agnostic__ - While python3 and C++ remain the predomonate languages for ROS development, the ROS Client Library (RCL) is a unified underpinning written in C to acomodate any language adaptation to develop ROS aplications.
- __System Agnostic__ - While ROS1 was originally developed for Ubuntu Linux distributions, ROS2 aims to become truly multi-platform including the ability to install plugins on microcontrolers and embedded systems

### ROS versions and Ubuntu versions

ROS releases pair with Ubuntu Distributions intentionally and release a stable version around the same time (about every 2 years). In addition to the reasons listed above, keeping up with the latest ROS distro will work nicely keeping up with the most up to date and secure operating systems.

|ROS1 Distro | EOL | ROS2 Distro | EOL | Ubuntu Distro| EOL |
|---|---|---|---|---|---|
|Kinetic |April 2021|Crystal|December 2019|16.04|April 2021||
|Melodic|May 2023|Dashing|May 2021|18.04| April 2028|
|Noetic|May 2025|Foxy|May 2023|20.04|April 2030|

for more information about [ROS1 Distributions](http://wiki.ros.org/Distributions) and [ROS2 Distributions](https://docs.ros.org/en/rolling/Releases.html), visit docs.ros.org and wiki.ros.org

### Should I learn ROS1?

First of all, yes, if you intend to help develop ROS2 more quickly for the greater ROS community or for your organization specifically. ROS2 isn't complete yet and there are many commonly used packages that have yet to be updated. Learning ROS1 will help you with that. Unfortunatly, If you know ROS2 already and want to learn ROS1, this wiki isn't specifically for you, BUT there may be some points that are still helpful. The [ROS CLI giude](https://github.com/ninjajoe9/ROS-ROS2-Guide/wiki/ROS-CLI) is useful in finding the syntax for a command in the 'other' ROS, in both directions. Second, rest of this article is specifically for highlighting features that are unique to ROS2, so if you're tring to figure out how to implement something in ROS1 and can't find it, this article might be able to confirm that it just doesn't exist in ROS1 natively and you can move on.

### ROS1 Bridge

ROS1 bridge is package that allows you to run ROS1 packages in ROS2 while your node transition in still in progress. Unfortunately, it does not allow you to run ROS2 items that can communicate back to an independantly running ROS1 instance. If ROS2 is involved, it must be the prime software.

For more information on the [ROS1 Bridge](https://index.ros.org/p/ros1_bridge/) see ros.org

#### Tips for running and sourcing ROS1 and ROS2 workspaces simultaniously in Linux

The `.bashrc` file in the home directory is commonly sighted as the easist way to source your workspaces in many ROS1 and ROS2 tutorials. The easiest way I have found to keep them straight when developing in parallel, is simply to create multiple files names `.bashrc_ros1`, `.bashrc_ros2` etc. simply put the apropriate main distribution and `setup.bash` source commands at the end of the `.bashrc` file, rename and save them sepoerately. Then you just need to append with the correct extension for the desired distro.

## ROS2 Specific changes

This guide isn't intended to teach you all of ROS2 or ROS1, just serve as a guide while updating from one system to the other to assist in rapid transition and avoid pitfalls. The information below are the more salient points and big changes to the everyday ROS user that you might come across.

### No roscore

ROS2 has no `MasterNode` and therefore no need for a roscore to manage inter Node communication. This also means there is no parameter server. All nodes handle their own TPC/UDP based messaging though interprocess communication or socket communication. The advantage is that communication can happen truly independantly and there is no single point of failure in the system. The disadvantage is more overhead is generally required to run the same system, although techniques of minimizing this are also getting better.

### File system changes
__catkin vs workspaces and overlays__

```
EXAMPLE FOR LATER -- NOT ACTUALY ANYTHING TO DO WITH ROS!!
.
├── _config.yml
├── _drafts
│   ├── begin-with-the-crazy-ideas.textile
│   └── on-simplicity-in-technology.markdown
├── _includes
│   ├── footer.html
│   └── header.html
├── _layouts
│   ├── default.html
│   └── post.html
├── _posts
│   ├── 2007-10-29-why-every-programmer-should-play-nethack.textile
│   └── 2009-04-26-barcamp-boston-4-roundup.textile
├── _data
│   └── members.yml
├── _site
└── index.html
```



### CMakelist and packages.xml differences

### Remapping vs. Anonymous Nodes


## ROS1 Features

### Anonymous Nodes

This is not a feature in ROS2. As mentioned above, ROS2 relies on remapping to name nodes differently, but also, if you DO start two nodes with the same name the system will not automatically terminate the first node. Both will exist, but you should expect eratic behavior in your system. Uses Anonymous nodes in ROS1 and take the time to rename them in ROS2 (or use launch files to rename them programatically)

### rosnode kill \<node-name>

This does not exist in ROS2. I had a zombie node running for days that I couldn't figure out how to kill running around like a ghost in my (virtual) machine becuase I didn't want to reboot my system. Eventually I started killing python processes I didn't recognise until somehow I couldn't even run `ros2 node list` anymore so I was forced to reboot. The Zombie was gone. The only method I was able to find that might handle this problem is running `ros2 lifecycle set /robot_news_station shutdown` but this only works if the node is set as a lifecycle node (a topic I am only slightly familiar with). My advice, keep track of the nodes you start and stop and be careful about how you terminate a terminal session. I suspect there was some hidden terminal in the background keeping the zombie alive from a launch file I didn't create or close properly. If you have a better solution please let me know in the issues.
