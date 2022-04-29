As long-term support ends for ROS1 developers will want to migrate their code from ROS1 to ROS2. This will allow for the best ability to keep pace with ROS development from the community. This section provides a basic understanding of how to take your currently existing ROS packages and migrate them to ROS2 in an effort to minimize the effort of rewriting your code

__The Unfortunate Truth...and some hope__

I have good news and bad news. The bad news is that unless your Node accomplishes a very simple task (such as a simple message publisher), no package will be able to fully harness the power of ROS2 without a conceptual rewriting from the ground up, with an aim to incorporate new features. Essentially, _these are not the Nodes you're looking for_. They are brand new nodes entirely. The good news is that if you have a system that runs on ROS1 and you simply want to rewrite your packages so they can smoothly run in ROS2 and interact with other ROS2 packages, (without using something fancy like the ROS1 bridge) ROS2 has all the functionality of ROS1 built in; sometimes it's just implemented in a slightly different way.

If you're looking for a mentor in the art of ROS2, this is not that guide. However, if your aim is to modify your code minimally and get it running in ROS2? Read on!

__Scope__

As mentioned on the wiki homepage, this guide assumes you have familiarity with OOP concepts and a working knowledge of the target language in which you are programming. The format is somewhat of a tutorial starting with the most basic of programs, walking through them line by line, and getting more advanced working through more complicated topics.

Some example code manipulating the turtlesim package in an identical manner in both ROS and ROS2 will be posted on the code tab of the git to demonstrate how you might arrange an entire package in ROS2.

_____
## Python

### A Basic Node

First the code:

__ROS1 Node__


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

__ROS2 Node__

```python
#!/usr/bin/env python3
import rclpy
from rclpy.node import Node

class MyNode(Node):

    def __init__(self):
        super().__init__("python_node")
        self.counter_ = 0
        self.get_logger().info("start python node")
        self.create_timer(0.2, self.timer_callback)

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

These two nodes do the exact same thing! ...sort of. The key difference you can spot right away is that the ROS2 node uses Object oriented programming. While all objects in python are inherently object anyway, and you _can_ write ROS1 nodes with OOP, ROS2 essentially requires it and really makes the code much more modular.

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
When creating a ROS2 node in python you must create a subclass for your node that inherits the main 'Node' class functionalities.

#### log info

__ROS1__
```python
rospy.loginfo("start python node")
```

__ROS2__
```python
self.get_logger().info("start python node")
```

The main difference in ROS2 is that every console log message is a sub-method of the `get_logger()` method and allows you to easily pick between [severity levels](https://docs.ros.org/en/foxy/Concepts/About-Logging.html) (`DEBUG`, `INFO`, `WARN`, `ERROR`, `FATAL`)

#### Timers

__ROS1__
```python
rate = rospy.Rate(5)
```

__ROS2__
```python
self.create_timer(0.2, self.timer_callback)
```
This is the first part where in this instance we have similar functionality, but we are really doing two different things. In the ROS1 example, we are creating a rate in Hertz (Hz) that we want to use later for some function to use. We then use that rate to constrain the while loop to execute in as close to that time as ROS can manage (while executing all the other items in the loop). Since in this loop it's pretty simple, it has no problem doing this with a high degree of accuracy. In the ROS2 example we are creating a timer that calls another function every time the timer expires (in a similar manner to subscriber callbacks, outlined below). This is conceptually entirely different because it uses threading and doesn't measure execution time to know when to call the function again. It just calls it, and counts away until it's ready to call it again. (Since we, again, have a simple function, it is complete well within the time frame before the timer counts down again). This is useful because we can now have conditionals and logic that dictate what should happen after the timer has elapsed. One final note, the first argument of `create_timer()` is the time period between executions (the reciprocal of the frequency). 1/5hz = 0.2s

#### Other ROS2 features

```python
rclpy.spin(node)
rclpy.shutdown()
```

ROS2 Nodes don't communicate through a master node that is always running, so the communication management has to be handled within every node. This also means the node cannot just stop and start again and count on the ROS master node to handle the traffic. This is managed by causing the node to standby or _spin_ as long as the node is required so other nodes can reach it. The shutdown command cleans up all of the background requirements of the node after it is terminated through either the command line or some process in your packages.


### Topics- Publisher and Subscriber

__ROS1 Publisher__
```python
#!/usr/bin/env python3

import rospy
from std_msgs.msg import String

if __name__ == "__main__":

    rospy.init_node('example_publisher')

    pub = rospy.Publisher("/example_topic", String, queue_size=10)
    rate = rospy.Rate(1)
    rospy.loginfo("Example publisher started")

    while not rospy.is_shutdown():
        msg = String()
        msg.data = "This is a test message"
        pub.publish(msg)
        rate.sleep()
```
__ROS2 Publisher__
```python
#!/urs/bin/env python3
import rclpy
from rclpy.node import Node

from example_interfaces.msg import String

class ExamplePublisher(Node):
    def __init__(self):
        super().__init__("example_publisher")

        self.publisher_ = self.create_publisher(String, "example_topic", 10)
        self.timer_ = self.create_timer(0.5, self.publish_message)
        self.get_logger().info("Example publisher started")

    def publish_message(self):
        msg = String()
        msg.data = "This is a test message"
        self.publisher_.publish(msg)


def main(args=None):
    rclpy.init(args=args)
    node = ExamplePublisher()
    rclpy.spin(node)
    rclpy.shutdown()

if __name__ == "__main__":
    main()
```

__ROS1 Subscriber__
```python
#!/usr/bin/env python3

import rospy
from std_msgs.msg import String

def callback_recieve_message_data(msg):
    rospy.loginfo("Message recieved: ")
    rospy.loginfo(msg)

if __name__ == "__main__":
    rospy.init_node('example_subscriber')

    sub = rospy.Subscriber("/example_topic", String, callback_recieve_message_data)

    rospy.spin()
```

__ROS2 Subscriber__
```python
#!/urs/bin/env python3
import rclpy
from rclpy.node import Node

from example_interfaces.msg import String

class ExampleSubscriber(Node):
    def __init__(self):
        super().__init__("example_subscriber")
        self.subscriber_ = self.create_subscription(String, "example_topic", self.callback_robot_info, 10)
        self.get_logger().info("Example subscriber started")

    def callback_robot_info(self, msg):
        self.get_logger().info("Message Recieved: ")
        self.get_logger().info(msg.data)

def main(args=None):
    rclpy.init(args=args)
    node = ExampleSubscriber()
    rclpy.spin(node)
    rclpy.shutdown()


if __name__ == "__main__":
    main()
```
Again, we have a pair of ROS1 and ROS2 nodes that behave in the exact same way. Aside from the OOP difference already discussed, the structure between the two is more similar so we mainly need to worry about the syntax.
#### Standard messages

__ROS1__
```python
from std_msgs.msg import String
```

__ROS2__
```python
from example_interfaces.msg import String
```
These lines are almost the same. The only thing to point out is that ROS1 specifically has a standard messages library where ROS2 doesn't. You are expected to create your own (more on that [below](TODO INSERT ANCHOR LINK HERE)) however the `example_interfaces` library has almost all the standard messages from `std_msg` so it's a small issue.

#### Publisher object

__ROS1__
```python
pub = rospy.Publisher("/example_topic", String, queue_size=10)
```

__ROS2__
```python
self.publisher_ = self.create_publisher(String, "example_topic", 10)
```

Key differences for ROS2 here include OOP usage inside a Node class, The order of the arguments is `(<msg_type>,<topic_name>,<queue_size>)`, topic names no longer need to be preceeded by a `/` and the third arg is `queue_size` by default so it doesn't need to be specified.

#### Subscriber object

__ROS1__
```python
sub = rospy.Subscriber("/example_topic", String, callback_recieve_message_data)
```

__ROS2__
```python
self.subscriber_ = self.create_subscription(String, "example_topic", self.callback_robot_info, 10)
```
The differences for the subscriber are similar to the publisher, except now you also need to specify a `queue_size` as the fourth arg.

_NOTE: Unlike both ROS1 and ROS2 use the `spin()` method to keep a subscriber node 'alive' while listening to a topic for messages._


### Services

__ROS1 Service Server__
```python
#!/usr/bin/env python3

import rospy
from rospy_tutorials.srv import AddTwoInts

def handle_add_two_ints(request):
    result = request.a + request.b
    rospy.loginfo(str(request.a) + " + " + str(request.b) + " = " + str(result))
    return result

if __name__ == "__main__":
    rospy.init_node("add_two_int_server")
    service = rospy.Service("/add_two_ints", AddTwoInts, handle_add_two_ints)
    rospy.loginfo("Add two ints server node started")

    rospy.spin()
```
__ROS2 Service Server__
```python
#!/urs/bin/env python3
import rclpy
from rclpy.node import Node

from example_interfaces.srv import AddTwoInts

class AddTwoIntsServerNode(Node):
    def __init__(self):
        super().__init__("add_two_ints_server")
        self.server_ = self.create_service(AddTwoInts, "add_two_ints", self.callback_add_two_ints)
        self.get_logger().info("Add two ints server node started")

    def callback_add_two_ints(self, request, response):
        response.sum = request.a + request.b
        self.get_logger().info(str(request.a) + " + " + str(request.b) + " = " + str(response.sum))
        return response


def main(args=None):
    rclpy.init(args=args)
    node = AddTwoIntsServerNode()
    rclpy.spin(node)
    rclpy.shutdown()


if __name__ == "__main__":
    main()
```

__ROS1 Service Client__
```python
#!/usr/bin/env python3

import rospy
from rospy_tutorials.srv import AddTwoInts

if __name__ == "__main__":
    rospy.init_node("add_two_ints_client")

    rospy.wait_for_service("/add_two_ints")

    try:
        add_two_ints = rospy.ServiceProxy("/add_two_ints", AddTwoInts)
        response = add_two_ints(4,5)
        rospy.loginfo("SUm is " + str(response.sum))
    except rospy.ServiceException as e:
        rospy.logwarn("service failed" + str(e))
```
__ROS2 Service Client__
```python
#!/urs/bin/env python3
import rclpy
from rclpy.node import Node
from functools import partial

from example_interfaces.srv import AddTwoInts

class AddTwoIntsClientNode(Node):
    def __init__(self):
        super().__init__("add_two_ints_client")
        self.call_add_two_ints_server(4, 5)

    def call_add_two_ints_server(self, a, b):
        client = self.create_client(AddTwoInts, "add_two_ints")
        while not client.wait_for_service(1.0):
            self.get_logger().warn("Waiting for server Add Two Ints")

        request = AddTwoInts.Request()
        request.a = a
        request.b = b

        future = client.call_async(request)
        future.add_done_callback(partial(self.callback_call_add_two_ints, a=a, b=b))

    def callback_call_add_two_ints(self, future, a, b):
        try:
            response = future.result()
            self.get_logger().info(str(a) + " + " + str(b) + " = "  + str(response.sum))
        except Exception as e:
            self.get_logger().error("Service call failed %r", (e,))

def main(args=None):
    rclpy.init(args=args)
    node = AddTwoIntsClientNode()
    rclpy.spin(node)
    rclpy.shutdown()


if __name__ == "__main__":
    main()
```

#### Service object

__ROS1__
```python
service = rospy.Service("/add_two_ints", AddTwoInts, handle_add_two_ints)
```

__ROS2__
```python
self.server_ = self.create_service(AddTwoInts, "add_two_ints", self.callback_add_two_ints)
```

The biggest thing to worry about for ROS2 (aside from the OOP changes previously mentioned) is the order of the arguments; `<type>,<name>,<callback_function>`. For services, the code is essentially the same.

#### Callback arguments

__ROS1__
```python
def handle_add_two_ints(request):
```
__ROS2__
```python
def callback_add_two_ints(self, request, response):
```
in ROS2 you must add the `self` parameter for OOP, and _both_ the request and response parameters. (OOP considerations)

#### Client object

__ROS1__

```python
rospy.wait_for_service("/add_two_ints")
```

__ROS2__
```python
client = self.create_client(AddTwoInts, "add_two_ints")
```
In ROS1 you don't need a client object. Rather, your 'client' script just needs to wait for the service to become active before making a call to the service. In ROS2 you need to deliberately define a client Node.  

#### Calling Service

__ROS1__
```python
add_two_ints = rospy.ServiceProxy("/add_two_ints", AddTwoInts)
```

__ROS2__
```python
from functools import partial
.
.
.

def call_add_two_ints_server(self, a, b):
        .
        .
        .

        future = client.call_async(request)
        future.add_done_callback(partial(self.callback_call_add_two_ints, a=a, b=b))
```

While a service call can be written in both ROS1 and ROS2 without using object oriented programming, you lose the power of ROS2 to do it without OOP. To avoid recopying the whole script, I've only repeated the essential parts of the script that allow for generalized callbacks, in particular the `functools` library `partial` method. This is not strictly ROS related, but there aren't too many other ways around calling multiple arguments within an argument. Please see the [functools](https://docs.python.org/3/library/functools.html) documentation for more information. To better understand the logic of this script I recommend tracing it in it's entirety above.

### Additional Configuration

#### Msg and Srv Files

There is no change to the way you define messages and services between ROS1 and ROS2. The only difference is how you create a package to contain your messages and the location in your directory structure. (see [ROS2 Features](https://github.com/ninjajoe9/ROS-ROS2-Guide/wiki/ROS2-Features) for more information on how to do this)

All [primitive data types](https://wiki.ros.org/msg#:~:text=own%20message%20types.-,Built%2Din%20types%3A,-Primitive%20Type) supported in ROS1 are the same as ROS2, however some of the 'standard' data typed are no longer immediately installed.  

__ROS1 and ROS2 Messages__
```
int64 some_data
bool some_other_data
string some_data_name

```

__ROS1 and ROS2 Service__
```
int64 some_data_A
int64 some_data_B
---
bool some_result_status
string some_result_name

```

#### Parameters

__ROS1 Parameters__
```python
param_name = rospy.get_param("/parametername")
rospy.set_param("/parametername", "value")
```

__ROS2 Parameters__
```python
self.declare_parameter("parametername", "value")
.
.
self.get_parameter("parametername").value
```
Parameters work in a similar manner in ROS1 and ROS2, but the syntax is slightly different. In ROS1 you declare a parameter by "getting" the parameter and set a default value with the `set_parameter()` method. in ROS2 you use the `declare_parameter()` method and can set it's value with the second argument. later, when reffering to the parameter you can access it with the `get_parameter(*).value` method.


### Launch Files

__ROS1 Launchfile__
```xml
<launch>

    <param name="/example_parameter" type="double" value="5.0">
    <param name="/another_parameter" type="int" value="3">

    <node name="example_node" pkg="my_robot" type="python_node">
    <node name="publisher_node" pkg="my_robot" type="publisher_example">

</launch>
```

__ROS2 Launchfile__
```python
from launch import LaunchDescription
from launch_ros.actions import Node

def generate_launch_description():
    ld = LaunchDescription()

    fruit = ["apple", "banana", "grape", "pear", "pineapple"]

    fruity_nodes = []

    for name in fruit:
        fruity_nodes.append(Node(
            package="my_robot",
            executable="fuit_topic",
            name= name.lower() + "_fruit_topic",
            parameters=[{"fruit": name}]
        ))

    fruit_subscriber_node = Node(
        package="my_robot",
        executable="fruit_subscribe"
    )

    for node in fruity_nodes:
        ld.add_action(node)
    ld.add_action(fruit_subscriber_node)
    return ld
```
This is the first section where the two blocks of code don't behave identically. While you can use the same format of Launch files in ROS1 and ROS2, ROS2 also allows for python files to be used as launch files to harness the full power of function methods in programatically calling your Nodes.

ROS1 simply uses XML format to define parameters and nodes and launches them in sequential order as they come up in the list. There is some customization you can perform to make sure your nodes execute in the correct order but there isn't much flexibility. In the example above ROS1 defines two parameters and launches two nodes.

ROS2 on the other hand can use python to script launching nodes. This allows for the full conditional logical (or even object-oriented) flow of anything you could script in python. It would be possible to simply script something that brings up two parameters and launches two nodes using the last block of code `ld.add_action(node)`. However, this example shows that you can use loops and arrays to bring up five nodes of the same type, _with_ unique parameters and names, all in a few lines of code. take a moment to examine the code, but the basics to remember if you are just trying to update your ROS1 launch file to ROS2, is importing the applicable `launch` and `launch_ros` libraries, defining a `generate_launch_description` method, defining a `LaunchDescription()` object, and using the `.add_action()` method to define your nodes.
_____

## C++

__IN PROGRESS - COME BACK SOON!__
