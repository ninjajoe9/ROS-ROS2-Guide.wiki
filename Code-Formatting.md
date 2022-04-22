# Code Formatting

As long term support ends for ROS1 developers will want to migrate their code from ROS1 to ROS2. This will allow for the best ability to keep pace with ROS development from the community. This section provides a basic understanding of how to take your currently existing ROS packages and migrate them to ROS2 in an effort to minimize the effort of rewriting your code

__The Unfortunate Truth...and some hope__

I have good news and bad news. The bad news is that unless your Node acomplishes a very simple task (such as a simple message publisher), no package will be able to fully harness the power of ROS2 without a conceptual rewriting from the ground up, with an aim to incorporate new features. Essentialy, these are not the Nodes you're lookling for. They are brand new nodes entirely. The good news is that if you have a system that runs on ROS1 and you simply want to rewrite your packages so they can smoothly run in ROS2 and interact with other ROS2 packages, (without using something fancy like the ROS1 bridge) ROS2 has all the functionality of ROS1 built in; sometimes it's just implemented in a slight different way.

If you're looking for a mentor in the art of ROS2, this is not that guide. However if your aim is to modify your code minimally and get it running in ROS2? Read on!

__Scope__

As metioned on the wiki homepage, this guide assumes you have familiarity with OOP concepts and a working knowledge of the target language in which you ar programming.

##Python

##C++
