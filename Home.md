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
#### Create and export a track  
The track was modelled in Blender 3D and exported to a track.dae file. This file was imported into the Gazebo simulation environment and saved to the next location:  
`\\wsl.localhost\Ubuntu-24.04\home\rotidronik\ros2_ws\src\Week-1-8-Cognitive-robotics\turtlebot3_mogi\gazebo_models\track2`  
The file was saved as model2.sdf.  
#### Modify the SDF file  

I opened the model2.sdf file in Visual Studio Code, where I made the following changes:

1. Removed the sections containing the material and display settings for the 3D objects

2. I set the static variable to 1 to make the path static and not fall to infinity

#### Model configuration

I also created a model.config file in the track2 folder to store the metadata for the model.

#### Create a world file

I created a world file called track_world.dae, which:
* Loads the track2.dae file (the track)
* Attaches the track to the world

#### Start-up process

The microbi_linefollow.launch file calls the track_world.sdf file, so that when the launch file is started, the corresponding track is automatically loaded into the simulation environment.

It is important to note that the track_world.sdf file:

* Only defines and places the track (track2 model) in the world

* It does not include the TurtleBot3 model

The robot must be added to the world separately, which is done in the launch file. The spawn_turtlebot_cmd code fragment is used to "spawn" the robot to the specified position on the track.
This process ensures that both the track and the robot are properly loaded and positioned in the virtual environment when the simulation is started.
***
### Mapping and break detection
***

### Implementation of line tracking
***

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





