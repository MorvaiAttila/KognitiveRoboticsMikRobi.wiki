# What is this project?
This project is a turltlebot3 burger type line following simulation. While it follows a line in a gazebo world, it can detect and store the locations of ruptures in the line. The mapping and break detection is done by rviz. The line following node is using a convolutional neural network. This project is based on the [Week-1-8-Cognitive-robotics](https://github.com/MOGI-ROS/Week-1-8-Cognitive-robotics.git) repository.   
The following two pictures illustrate the path, the mapping and the line tracking:
![GazeboWorld](./images/GazeboWorld.png)
![Rviz_CNN](./images/Rviz_CNN.png)

## Content points  

[Creating a gazebo world](#creating-a-gazebo-world)  
[Mapping and break detection](#mapping-and-break-detection)  
[Implementation of line tracking](#implementation-of-line-tracking)  
[How to start the simulation?](#how-to-start-the-simulation)  
***
### Creating a gazebo world

### Mapping and break detection

### Implementation of line tracking

### How to start the simulation?

The first step is to install ros2 as described in [Week-1-8-Cognitive-robotics](https://github.com/MOGI-ROS/Week-1-8-Cognitive-robotics.git). Then copy the entire src folder into your work folder and start a colcon build. You will then be able to run the simulation environment and the mapping algorithm. However, you will need a virtual machine to run the CNN line tracing. I recommend the setup used in the [Week-1-8-Cognitive-robotics](https://github.com/MOGI-ROS/Week-1-8-Cognitive-robotics.git) documentation, which implements a tensor flow. We will then be able to run the full simulation.  

How to build your work folder:

`cd your_workfolder`  
`colcon build `

How to start the simulation enviroment and the mapping:  

`ros2 launch turtlebot3_mogi mikrobi_linefolow.launch.py`

Open an another terminal with the virtual machine and strart the line following:  

`workon tf`  
`ros2 run turtlebot3_mogi_py line_follower_cnn`  

And thats it.





