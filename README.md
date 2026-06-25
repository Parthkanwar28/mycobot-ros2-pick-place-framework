# myCobot ROS 2 Pick-and-Place Framework

A complete ROS 2 Jazzy framework for autonomous pick-and-place operations using the Elephant Robotics myCobot manipulator. The project integrates simulation, motion planning, perception, and task execution into a unified pipeline.

## Features

* Gazebo Harmonic simulation of the myCobot robotic arm
* RViz visualization for robot state and motion planning
* MoveIt 2 integration for motion planning and control
* Pick-and-place implementation using MoveIt Task Constructor (MTC)
* 3D perception and object segmentation using point cloud data
* Automatic planning scene generation from perceived objects
* Support for primitive object detection (cylinders and boxes)
* tf2 integration for coordinate transformations
* Custom services for planning scene information retrieval
* RANSAC-based robust model fitting
* Hough Transform-based shape recognition
* CPU-only implementation (no GPU required)
* Real-time perception and planning capabilities

## System Architecture

Perception Pipeline:
Camera → Point Cloud → Segmentation → Object Detection → Planning Scene → Motion Planning → Pick and Place Execution

## Repository Structure

```text
mycobot_ros2/
├── mycobot_bringup/
├── mycobot_description/
├── mycobot_gazebo/
├── mycobot_moveit_config/
├── mycobot_mtc_pick_place_demo/
├── mycobot_interfaces/
├── docker/
├── README.md
└── LICENSE
```

## Requirements

* Ubuntu 24.04 LTS
* ROS 2 Jazzy Jalisco
* Gazebo Harmonic
* MoveIt 2
* ros2_control
* PCL (Point Cloud Library)
* tf2

## Installation

```bash
mkdir -p ~/ros2_ws/src
cd ~/ros2_ws/src
git clone https://github.com/ParthKanwar28/mycobot-ros2-pick-place-framework.git
cd ~/ros2_ws
source /opt/ros/jazzy/setup.bash
colcon build --symlink-install
source install/setup.bash
```

## Launch Gazebo Simulation

```bash
robot
```

or

```bash
ros2 launch mycobot_gazebo mycobot.gazebo.launch.py
```

## Launch Pick-and-Place Demo

```bash
ros2 launch mycobot_mtc_pick_place_demo demo.launch.py
```

## Project Highlights

* End-to-end autonomous manipulation pipeline
* Real-time perception and motion planning
* CPU-efficient object detection and segmentation
* Modular ROS 2 package structure
* Easily extensible for additional object types and manipulation tasks

## Future Work

* Deep-learning-based object detection
* Grasp pose estimation for arbitrary objects
* Multi-object task planning
* Real robot deployment and benchmarking

## Authors

Parth Kanwar
Mechatronics Engineering, Thapar Institute of Engineering and Technology

## License

This project is released under the MIT License.


![mycobot280_rviz](./mycobot_description/urdf/mycobot280_rviz.png)
