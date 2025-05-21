# What is this project?
This project is a turltlebot3 burger type line following simulation. While it follows a line in a gazebo world, it can detect and store the locations of ruptures in the line. The mapping and break detection is done by rviz. The line following node is using a convolutional neural network. This project is based on the [Week-1-8-Cognitive-robotics](https://github.com/MOGI-ROS/Week-1-8-Cognitive-robotics.git) repository. If you want to see the project in action watch the video below:  [Youtube link](https://youtu.be/4lzb9FwExe8)  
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
``` bash
\\wsl.localhost\Ubuntu-24.04\home\rotidronik\ros2_ws\src\Week-1-8-Cognitive-robotics\turtlebot3_mogi\gazebo_models\track2 
```
The file was saved as model2.sdf.  

#### Modify the SDF file  

I opened the `model2.sdf` file in Visual Studio Code, where I made the following changes:

1. Removed the sections containing the material and display settings for the 3D objects

2. I set the static variable to 1 to make the path static and not fall to infinity
![GazeboCreation3](./images/GazeboCreation3.png)

#### Model configuration

I also created a model.config file in the track2 folder to store the metadata for the model.

#### Create a world file

I created a world file called `track_world.dae`, which:
* Loads the `track2.dae` file (the track)
* Attaches the track to the world  
![GazeboCreation1](./images/GazeboCreation2.png)

#### Start-up process

The microbi_linefollow.launch file calls the `track_world.sdf` file, so that when the launch file is started, the corresponding track is automatically loaded into the simulation environment.

It is important to note that the `track_world.sdf` file:

* Only defines and places the track (track2 model) in the world

* It does not include the TurtleBot3 model

The robot must be added to the world separately, which is done in the launch file. The spawn_turtlebot_cmd code fragment is used to "spawn" the robot to the specified position on the track.
This process ensures that both the track and the robot are properly loaded and positioned in the virtual environment when the simulation is started.
![GazeboCreation1](./images/GazeboCreation1.png)

***
### Mapping and break detection
#### General operation 

The LineMapper is a ROS2 node that is capable of line tracking in the TurtleBot3 trajectory: 

* place markers when detecting line breaks (gaps), 

* draw a trajectory (path) based on the current SLAM-based position of the robot, 

* and publish it in real time for visualization in RViz. 

The purpose of the system is: to provide accurate position-based marking of visual anomalies (e.g. broken line) encountered by the robot and to ensure traceability of the motion process. 
#### Image-based gap detection 

Based on the robot's camera image, a simple binary thresholding method detects if the white line being tracked runs into a gap. 

Process: 

1. The lower 1/3 region of the current camera frame is processed (ROI). 

2. The region is binarized with a fixed threshold. 

3. The white pixel ratio (white_ratio) is determined. 

    * If this value drops below 18%, the system considers it as a discontinuity. 

    * If it later rises above 20%, it returns to the default state (i.e. it works with hysteresis). 
#### Marker placement rules 

The purpose of marker placement is to provide visual feedback on line break points on the RViz surface.  

Placement rules: 

* Marker is placed ONLY when a new tear is detected. 

* When a marker is newly placed, the terminal will print line break detected, marker published and the x y coordinate where it was placed 

* If it detects a break but there is already a marker, it will say line break detected marker already published, skipping (or something like that) 

* If the break_detected variable is active (True), no new marker is published until it is reset. 

* The position of each marker is determined by the base_link → map transformation. 

* The marker type is CUBE, size is 0.1 × 0.1 × 0.1 × 0.1, and color is purple. 

* The marker id number is incremented for each new event (break_id), so it is unique. 

#### Trajectory plotting (Path) 

The robot's real-time trajectory is published in nav_msgs/Path (not sure and I'm not booted into Linux to look at it). 

Function: 

* The base_link position transformed into a map frame is periodically fetched (TF buffer). 

* The retrieved PoseStamped data points are timestamped into the Path object. 

* This path is continuously incremented and can be visually displayed in RViz as a green line.  

#### TF treatment 

* The system performs reliable position detection for the next transformation: 

map -> base_link 

To do this: 

* The tf2_ros.Buffer and TransformListener components are used. 

* The query is always done for the current time (rclpy.time.Time()). 

* Any TF error (e.g. no transform available) generates a warning in log. 
#### Configuration - SLAM Toolbox optimised parameters 

The following key parameters have been set for the line tracking orbit in the SLAM Toolbox YAML: 

|Parameter |Value |Meaning |  
|---|---|---|  
|minimum_travel_distance |0.05 |Very dense SLAM update - detailed track |  
|loop_match_minimum_response_fine |0.6 |Only exact loop closure allowed |  
|loop_search_maximum_distance |1.5 |Locks back within a restricted environment |  
|do_loop_closing |true |Closing correction is enabled |  
|scan_buffer_size |10 |Historically store 10 scans for accuracy |  

***

### Implementation of line tracking
#### Overview

* Purpose: Processes TurtleBot3's camera images using a pre-trained Convolutional Neural Network (CNN) to make navigation decisions.

* Functionality: Follows a line based on camera input and continuously publishes movement commands to the `cmd_vel` topic.

* Publishing Rate: Motion commands are published in a separate thread at 50 Hz for smooth, uninterrupted motion.

#### System Components

* Platform: TurtleBot3 tested in the Gazebo simulation environment.

* Programming Language: Python.

* Image Processing: Handled by OpenCV.

* Model Loading: CNN model loaded with TensorFlow/Keras.

#### ROS Topics

* Image input: Subscribes to `/image_raw/compressed` for camera images.

* Robot pose tracking: Subscribes to `/turtlebot3/pose` (type: `PoseStamped`).

* Motion command output: Publishes velocity commands to `cmd_vel`.

#### Image Preprocessing

* Input images are resized to 24×24 pixels, converted to grayscale, and normalized using z-score normalization (mean and standard deviation).

* Processed images are converted to arrays via `img_to_array()` for CNN input.

#### CNN Prediction & Motion

* The CNN outputs one of the following classes: "Left", "Right", "Forward", or "Nothing".

* Decisions are smoothed using a buffer of recent predictions.

* Default motion settings:

    * Linear velocity: 0.12 m/s (forward)

    * Angular velocity: Based on prediction

        * "Left" → positive angular speed

        * "Right" → negative angular speed

        * "Forward" → zero angular speed

* If "Nothing" is predicted multiple times in a row, the robot continues in the last known direction.

* The system handles occasional frame loss while maintaining continuous motion.
#### Additional Details

* cv_bridge: Converts ROS `CompressedImage` messages into OpenCV-compatible images.

* cv2.imshow: Used for visual debugging by displaying processed frames.

* Pose tracking: Uses `PoseStamped` messages to track the robot’s position during simulation.
***

### How to start the simulation?

The first step is to install ros2 as described in [Week-1-8-Cognitive-robotics](https://github.com/MOGI-ROS/Week-1-8-Cognitive-robotics.git). Then copy the entire src folder into your work folder and start a colcon build. You will then be able to run the simulation environment and the mapping algorithm. However, you will need a virtual machine to run the CNN line tracing. I recommend the setup used in the [Week-1-8-Cognitive-robotics](https://github.com/MOGI-ROS/Week-1-8-Cognitive-robotics.git) documentation, which implements a tensor flow. We will then be able to run the full simulation.  

How to build your work folder:
```bash
cd your_workfolder
colcon build
```
How to start the simulation enviroment and the mapping:  
```bash
ros2 launch turtlebot3_mogi mikrobi_linefolow.launch.py
```
Open an another terminal with the virtual machine and strart the line following:  
```bash
workon tf
ros2 run turtlebot3_mogi_py line_follower_cnn 
```
And thats it.

## Development opportunities:

* Currently, rupture detection is based on image processing; this could be modified by adding an extra class to the CNN to detect ruptures
* Remove the rupture-indicating marker after each lap
* On straight, rupture-free segments, the robot could speed up because it follows a circular path
