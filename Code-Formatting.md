# Code Formatting

As long term support ends for ROS1 developers will want to migrate their code from ROS1 to ROS2. This will allow for the best ability to keep pace with ROS development from the community. This section provides a basic understanding of how to take your currently existing ROS packages and migrate them to ROS2 in an effort to minimize the effort of rewriting your code

__The Unfortunate Truth...and some hope__

I have good news and bad news. The bad news is that unless your Node acomplishes a very simple task (such as a simple message publisher), no package will be able to fully harness the power of ROS2 without a conceptual rewriting from the ground up, with an aim to incorporate new features. Essentialy, these are not the Nodes you're lookling for. They are brand new nodes entirely. The good news is that if you have a system that runs on ROS1 and you simply want to rewrite your packages so they can smoothly run in ROS2 and interact with other ROS2 packages, (without using something fancy like the ROS1 bridge) ROS2 has all the functionality of ROS1 built in; sometimes it's just implemented in a slight different way.

If you're looking for a mentor in the art of ROS2, this is not that guide. However if your aim is to modify your code minimally and get it running in ROS2? Read on!

__Scope__

As metioned on the wiki homepage, this guide assumes you have familiarity with OOP concepts and a working knowledge of the target language in which you ar programming. The format is somewhat of a tutorial starting with the most basic of programs, walking thorugh them line by line, and getting more advanced working through more complicated topics.

Some example code manipulating the turtlesim package in an identical manner in both ROS and ROS2 will be posted on the code tab of the git to demonstrate how you might arrange an entire package in ROS2.


## Python

### A Basic Node

First the code:

__ROS1__


```python
#!/usr/bin/env python3

import rospy

if __name__ == "__main__":
    counter = 0

    rospy.init_node('python_node')

    rospy.loginfo("start python node")


    rate = rospy.Rate(5)

    while not rospy.is_shutdown():
        counter += 1
        rospy.loginfo("Hello " + str(counter))
        rate.sleep()
  ```

__ROS2__

```python
#!/usr/bin/env python3
import rclpy
from rclpy.node import Node

class MyNode(Node):

    def __init__(self):
        super().__init__("python_node")
        self.counter_ = 0
        self.get_logger().info("start python node")
        self.create_timer(0.5, self.timer_callback)

    def timer_callback(self):
        self.counter_ += 1
        self.get_logger().info("Hello " + str(self.counter_))


def main(args=None):
    rclpy.init(args=args)
    node = MyNode()
    rclpy.spin(node)
    rclpy.shutdown()

if __name__ == "__main__":
    main()
```

These two nodes do the exact same thing!...sort of. The key difference you can spot right away is that the ROS2 node uses Object oriented programming. While all objects in python are inherently object anyway, when creating a node in python you must create a subclass for your node that inherets the main 'Node' class functionalities.

Let's look at some specific lines.

#### rospy vs. rclpy

__ROS1__

```python
import rospy
```
__ROS2__

```python
import rclpy
```
Since ROS2 aims to be language agnostic, all of ROS runs off of the 'ROS client libraries' (or 'rcl', written in C) where core functions are first implemented. From there, specific libraries for a language are instantiated such as 'rclpy' for python and 'rclcpp' for C++ which operate on top of the rcl without recreating the work. This allows for adding additional languages to ROS (rclrust, rclnodejs, etc.) with minimal overhead for rewriting core functionality.

#### init

__ROS1__
```python
rospy.init_node('python_node')
```

__ROS2__
```python
class MyNode(Node):

    def __init__(self):
        super().__init__("python_node")
```



## C++

__IN PROGRESS - COME BACK SOON!__
