# Launching a Differential Drive Robot in a Custom Gazebo World with ROS 2

## Table of Contents:
1. [Package Overview](#1-package-overview)
2. [Package Creation](#2-package-creation)
3. [Vehicle Model Creation](#3-vehicle-model-creation)
4. [World SDF File Configuration](#4-world-sdf-file-configuration)
5. [Launch File Creation](#5-launch-file-creation)
6. [Modifying the Setup File](#6-modifying-the-setup-file)
7. [Package Dependencies and Installation](#7-package-dependencies-and-installation)
8. [Building and Sourcing the Package](#8-building-and-sourcing-the-package)
9. [Launching the Package](#9-launching-the-package)
10. [Teleoperation for Robot Control](#10-teleoperation-for-robot-control)

---

## 1. Package Overview
This guide explains the process of creating a custom ROS 2 package for a differential drive robot. It covers the steps required to configure the vehicle model, define the simulation world in Gazebo, and integrate the necessary launch files to launch the simulation.

---

## 2. Package Creation

### 1. Create the ROS 2 Package:
To begin, create a new ROS 2 package in ros2 worskpase using the following command:

```bash
ros2 pkg create diff_robot_custom_world --build-type ament_python
```

### 2. Navigate to the Package Directory:
After creating the package, navigate to the package directory:

```bash
cd diff_robot_custom_world && code .
```

### 3. Create Directories for Models and Worlds:

In the VS Code editor, create two new directories under the package: `models` and `worlds`.

## 3. Vehicle Model Creation

### 1. Create Vehicle Model Directory:
Inside the `models` directory, create a folder named `vehicle` and a file named `model.sdf`.

### 2. File Structure:
The directory structure should look like this:

```bash
Models
  └── vehicle
      ├── model.sdf
      └── model.config
```
### 3. Define the Model in SDF:
Add the following SDF (Simulation Description Format) content to `model.sdf` to describe the vehicle and its components.

```xml
<?xml version="1.0" ?>
<sdf version="1.8">
    <model name='vehicle'>
      <link name='chassis'>
        <pose>-0.151427 -0 0.175 0 -0 0</pose>
        <inertial>
          <mass>1.14395</mass>
          <inertia>
            <ixx>0.126164</ixx>
            <ixy>0</ixy>
            <ixz>0</ixz>
            <iyy>0.416519</iyy>
            <iyz>0</iyz>
            <izz>0.481014</izz>
          </inertia>
        </inertial>
        <visual name='visual_chassis'>
          <geometry>
            <box>
              <size>2.01142 1 0.568726</size>
            </box>
          </geometry>
          <material>
            <ambient>0.5 0.5 1.0 1</ambient>
            <diffuse>0.5 0.5 1.0 1</diffuse>
            <specular>0.0 0.0 1.0 1</specular>
          </material>
        </visual>
        <collision name='collision_chassis'>
          <geometry>
            <box>
              <size>2.01142 1 0.568726</size>
            </box>
          </geometry>
        </collision>
      </link>

      <link name='left_wheel'>
        <pose>0.554283 0.625029 -0.025 -1.5707 0 0</pose>
        <inertial>
          <mass>2</mass>
          <inertia>
            <ixx>0.145833</ixx>
            <ixy>0</ixy>
            <ixz>0</ixz>
            <iyy>0.145833</iyy>
            <iyz>0</iyz>
            <izz>0.125</izz>
          </inertia>
        </inertial>
        <visual name='visual_left_wheel'>
          <geometry>
            <sphere>
              <radius>0.3</radius>
            </sphere>
          </geometry>
          <material>
            <ambient>0.2 0.2 0.2 1</ambient>
            <diffuse>0.2 0.2 0.2 1</diffuse>
            <specular>0.2 0.2 0.2 1</specular>
          </material>
        </visual>
        <collision name='collision_left_wheel'>
          <geometry>
            <sphere>
              <radius>0.3</radius>
            </sphere>
          </geometry>
        </collision>
      </link>

      <link name='right_wheel'>
        <pose>0.554282 -0.625029 -0.025 -1.5707 0 0</pose>
        <inertial>
          <mass>2</mass>
          <inertia>
            <ixx>0.145833</ixx>
            <ixy>0</ixy>
            <ixz>0</ixz>
            <iyy>0.145833</iyy>
            <iyz>0</iyz>
            <izz>0.125</izz>
          </inertia>
        </inertial>
        <visual name='visual_right_wheel'>
          <geometry>
            <sphere>
              <radius>0.3</radius>
            </sphere>
          </geometry>
          <material>
            <ambient>0.2 0.2 0.2 1</ambient>
            <diffuse>0.2 0.2 0.2 1</diffuse>
            <specular>0.2 0.2 0.2 1</specular>
          </material>
        </visual>
        <collision name='collision_right_wheel'>
          <geometry>
            <sphere>
              <radius>0.3</radius>
            </sphere>
          </geometry>
        </collision>
      </link>

      <link name='caster'>
        <pose>-0.957138 -0 -0.125 0 -0 0</pose>
        <inertial>
          <mass>1</mass>
          <inertia>
            <ixx>0.1</ixx>
            <ixy>0</ixy>
            <ixz>0</ixz>
            <iyy>0.1</iyy>
            <iyz>0</iyz>
            <izz>0.1</izz>
          </inertia>
        </inertial>
        <visual name='visual_caster'>
          <geometry>
            <sphere>
              <radius>0.2</radius>
            </sphere>
          </geometry>
          <material>
            <ambient>0.2 0.2 0.2 1</ambient>
            <diffuse>0.2 0.2 0.2 1</diffuse>
            <specular>0.2 0.2 0.2 1</specular>
          </material>
        </visual>
        <collision name='collision_caster'>
          <geometry>
            <sphere>
              <radius>0.2</radius>
            </sphere>
          </geometry>
        </collision>
      </link>

      <joint name='left_wheel_joint' type='revolute'>
        <parent>chassis</parent>
        <child>left_wheel</child>
        <axis>
          <xyz>0 0 1</xyz>
          <limit>
            <lower>-1.79769e+308</lower>
            <upper>1.79769e+308</upper>
          </limit>
        </axis>
      </joint>

      <joint name='right_wheel_joint' type='revolute'>
        <parent>chassis</parent>
        <child>right_wheel</child>
        <axis>
          <xyz>0 0 1</xyz>
          <limit>
            <lower>-1.79769e+308</lower>
            <upper>1.79769e+308</upper>
          </limit>
        </axis>
      </joint>

      <joint name='caster_wheel' type='ball'>
        <parent>chassis</parent>
        <child>caster</child>
      </joint>

      <plugin
        filename="ignition-gazebo-diff-drive-system"
        name="ignition::gazebo::systems::DiffDrive">
        <left_joint>left_wheel_joint</left_joint>
        <right_joint>right_wheel_joint</right_joint>
        <wheel_separation>1.25</wheel_separation>
        <wheel_radius>0.3</wheel_radius>
        <odom_publish_frequency>1</odom_publish_frequency>
        <max_linear_acceleration>1</max_linear_acceleration>
        <min_linear_acceleration>-1</min_linear_acceleration>
        <max_angular_acceleration>2</max_angular_acceleration>
        <min_angular_acceleration>-2</min_angular_acceleration>
        <max_linear_velocity>0.5</max_linear_velocity>
        <min_linear_velocity>-0.5</min_linear_velocity>
        <max_angular_velocity>1</max_angular_velocity>
        <min_angular_velocity>-1</min_angular_velocity>
      </plugin>

    </model>
</sdf>
```
### 4. Create `model.config` File:

Define the model configuration in `model.config`:

```xml
<?xml version="1.0"?>
<model>
    <name>vehicle</name>
    <version>1.0</version>
    <sdf version="1.6">model.sdf</sdf>
    <author>
        <name>Your Name</name>
        <email>your_email@example.com</email>
    </author>
    <description>A simple vehicle model for use in custom Gazebo worlds.</description>
</model>
```

## 4. World SDF File Configuration
### 1. Create World File:
Inside the `worlds` directory, create a file named `my_world.sdf` and add your world configuration.

```xml
<sdf version='1.10'>
  <world name=”my_world”>
    <physics name='1ms' type='ignored'>
      <max_step_size>0.001</max_step_size>
      <real_time_factor>1</real_time_factor>
      <real_time_update_rate>1000</real_time_update_rate>
    </physics>
    <plugin name='gz::sim::systems::Physics' filename='gz-sim-physics-system'/>
    <plugin name='gz::sim::systems::UserCommands' filename='gz-sim-user-commands-system'/>
    <plugin name='gz::sim::systems::SceneBroadcaster' filename='gz-sim-scene-broadcaster-system'/>
    <plugin name='gz::sim::systems::Contact' filename='gz-sim-contact-system'/>
    <gravity>0 0 -9.8000000000000007</gravity>
    <magnetic_field>5.5644999999999998e-06 2.2875799999999999e-05 -4.2388400000000002e-05</magnetic_field>
    <atmosphere type='adiabatic'/>
    <scene>
      <ambient>0.400000006 0.400000006 0.400000006 1</ambient>
      <background>0.699999988 0.699999988 0.699999988 1</background>
      <shadows>true</shadows>
    </scene>
    <model name='ground_plane'>
      <static>true</static>
      <link name='link'>
        <collision name='collision'>
          <geometry>
            <plane>
              <normal>0 0 1</normal>
              <size>100 100</size>
            </plane>
          </geometry>
          <surface>
            <friction>
              <ode/>
            </friction>
            <bounce/>
            <contact/>
          </surface>
        </collision>
        <visual name='visual'>
          <geometry>
            <plane>
              <normal>0 0 1</normal>
              <size>100 100</size>
            </plane>
          </geometry>
          <material>
            <ambient>0.800000012 0.800000012 0.800000012 1</ambient>
            <diffuse>0.800000012 0.800000012 0.800000012 1</diffuse>
            <specular>0.800000012 0.800000012 0.800000012 1</specular>
          </material>
        </visual>
        <pose>0 0 0 0 0 0</pose>
        <inertial>
          <pose>0 0 0 0 0 0</pose>
          <mass>1</mass>
          <inertia>
            <ixx>1</ixx>
            <ixy>0</ixy>
            <ixz>0</ixz>
            <iyy>1</iyy>
            <iyz>0</iyz>
            <izz>1</izz>
          </inertia>
        </inertial>
        <enable_wind>false</enable_wind>
      </link>
      <pose>0 0 0 0 0 0</pose>
      <self_collide>false</self_collide>
    </model>
    <include>
      <uri>https://fuel.gazebosim.org/1.0/OpenRobotics/models/SquareShelf</uri>
      <name>SquareShelf</name>
      <pose>1.7349194288253784 -2.3901114463806152 0.039594400674104691 0 0 1.5112099915428665</pose>
    </include>
    <include>
      <uri>https://fuel.gazebosim.org/1.0/OpenRobotics/models/SquareShelf</uri>
      <name>SquareShelf_1</name>
      <pose>1.7293504476547241 -2.3891515731811523 0.8079569935798645 0 0 1.5363899893361082</pose>
    </include>
    <include>
      <uri>https://fuel.gazebosim.org/1.0/OpenRobotics/models/Reflective table</uri>
      <name>Reflective table</name>
      <pose>2.122251033782959 0 -4.6018890569922924e-19 0 2.1684043449710089e-19 0</pose>
    </include>
    <include>
      <uri>https://fuel.gazebosim.org/1.0/OpenRobotics/models/OfficeChairGrey</uri>
      <name>OfficeChairGrey</name>
      <pose>1.9308624267578125 0.63945025205612183 0 0 0 1.5665299667756876</pose>
    </include>
    <include>
      <uri>https://fuel.gazebosim.org/1.0/OpenRobotics/models/OfficeChairGrey</uri>
      <name>OfficeChairGrey_1</name>
      <pose>1.9722961266891872 -0.45148325981242099 0 0 0 1.5665299667756876</pose>
    </include>
    <light name='sun' type='directional'>
      <pose>0 0 10 0 0 0</pose>
      <cast_shadows>true</cast_shadows>
      <intensity>1</intensity>
      <direction>-0.5 0.10000000000000001 -0.90000000000000002</direction>
      <diffuse>0.800000012 0.800000012 0.800000012 1</diffuse>
      <specular>0.200000003 0.200000003 0.200000003 1</specular>
      <attenuation>
        <range>1000</range>
        <linear>0.01</linear>
        <constant>0.90000000000000002</constant>
        <quadratic>0.001</quadratic>
      </attenuation>
      <spot>
        <inner_angle>0</inner_angle>
        <outer_angle>0</outer_angle>
        <falloff>0</falloff>
      </spot>
    </light>
  </world>
</sdf>
```

### 2. Include the Vehicle Model in the World File:
Modify the `world` file to include the `vehicle` model:

```xml
    <model name="vehicle">
      <self_collide>true</self_collide>
      <pose>0 0 0 0 0 0</pose>
      <include merge="true">
        <uri>file:///<path_to_ros2_workspace>/install/diff_robot_custom_world/share/diff_robot_custom_world/models/vehicle
</uri>
      </include>

      <plugin
        filename="gz-sim-joint-state-publisher-system"
        name="gz::sim::systems::JointStatePublisher">
      </plugin>

      <plugin
        filename="gz-sim-pose-publisher-system"
        name="gz::sim::systems::PosePublisher">
        <publish_link_pose>true</publish_link_pose>
        <use_pose_vector_msg>true</use_pose_vector_msg>
        <static_publisher>true</static_publisher>
        <static_update_frequency>1</static_update_frequency>
      </plugin>

      <plugin
        filename="gz-sim-odometry-publisher-system"
        name="gz::sim::systems::OdometryPublisher">
        <odom_frame>vehicle/odom</odom_frame>
        <robot_base_frame>vehicle</robot_base_frame>
      </plugin>

    </model>
```

## 5. Launch File Creation

Inside the `launch` directory, create a Python launch file `diff_drive.launch.py` to start the simulation.

```python
import os
from ament_index_python.packages import get_package_share_directory
from launch import LaunchDescription
from launch.actions import DeclareLaunchArgument
from launch.actions import IncludeLaunchDescription
from launch.conditions import IfCondition
from launch.launch_description_sources import PythonLaunchDescriptionSource
from launch.substitutions import LaunchConfiguration
from launch_ros.actions import Node


def generate_launch_description():


   # Get the share directories for the required packages
   pkg_ros_gz_sim = get_package_share_directory('ros_gz_sim')
   pkg_diff_robot_custom_world = get_package_share_directory('diff_robot_custom_world')


   # Specify the world file for your custom world
   world_file = os.path.join(pkg_diff_robot_custom_world, 'worlds', 'my_world.sdf')


   # Gazebo simulation launch
   gz_sim = IncludeLaunchDescription(
       PythonLaunchDescriptionSource(
           os.path.join(pkg_ros_gz_sim, 'launch', 'gz_sim.launch.py')),
       launch_arguments={
           'gz_args': '-r ' + world_file
       }.items(),
   )


   # RViz Node
   rviz_node = Node(
       package='rviz2',
       executable='rviz2',
       output='screen',
   )


   # Bridge for communication
   bridge = Node(
       package='ros_gz_bridge',
       executable='parameter_bridge',
       arguments=[
           '/model/vehicle/cmd_vel@geometry_msgs/msg/Twist@gz.msgs.Twist',
           '/model/vehicle/odometry@nav_msgs/msg/Odometry@gz.msgs.Odometry',
       ],
       parameters=[{
           'qos_overrides./model/vehicle.subscriber.reliability': 'reliable',
       }],
       output='screen'
   )


   return LaunchDescription([
       gz_sim,  # Start Gazebo with custom world
       DeclareLaunchArgument('rviz', default_value='true', description='Open RViz.'),
       bridge,  # Start the ROS 2 to Gazebo bridge
       rviz_node  # Start RViz
   ])
```

## 6. Modifying the Setup File

Modify your `setup.py` to include the `model` and `world` files:

```python
data_files=[
    ('share/ament_index/resource_index/packages', ['resource/' + package_name]),
    ('share/' + package_name, ['package.xml']),
    ('share/' + package_name + '/models/vehicle', [
        'models/vehicle/model.sdf',
        'models/vehicle/model.config'
    ]),
    ('share/' + package_name + '/worlds', ['worlds/my_world.sdf']),
    ('share/' + package_name + '/launch', ['launch/diff_drive.launch.py']),
],
```

## 7. Package Dependencies and Installation

Ensure that you install the necessary dependencies before building the package:

```bash
sudo apt update
sudo apt install ros-jazzy-ros-gz-sim
sudo apt install ros-jazzy-ros-gz-bridge
```

## 8. Building and Sourcing the Package
### 1. Build the Package:
Build the ROS 2 package with the following command:

```bash
colcon build --packages-select diff_robot_custom_world
```

### 2. Source the Package:
Source the package to make it available for use:

```bash
source install/setup.bash
```

## 9. Launching the Package

To launch the custom world with your differential drive robot, use:

```bash
ros2 launch diff_robot_custom_world diff_drive.launch.py
```

## 10. Teleoperation for Robot Control

**Use teleop_twist_keyboard to Control the Robot:**