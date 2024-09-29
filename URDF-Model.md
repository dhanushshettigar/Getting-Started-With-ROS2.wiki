# Creating URDF Model and Launch Files

This guide explains how to create a basic URDF model and launch it in ROS2 using RViz. You'll learn how to build a ROS2 package, write a URDF file, and set up a launch file to visualize the robot in RViz.
RViz
## Table of Contents

1. [Prerequisites](#prerequisites)
2. [Step 1: Create a ROS2 Package](#create-a-ros2-package)
3. [Step 2: Create Directory Structure](#create-directory-structure)
4. [Step 3: Write the URDF File](#write-the-urdf-file)
5. [Step 4: Package XML Configuration](#package-xml-configuration)
6. [Step 5: Modify setup.py](#modify-setup.py)
7. [Step 6: Create a Launch File](#create-a-launch-file)
8. [Step 7: Build the Package](#build-the-package)
9. [Step 8: Launch the URDF File](#launch-the-urdf-in-rviz)

## Prerequisites

Ensure the following ROS2 packages are installed before proceeding:

```bash
sudo apt-get install gedit
sudo apt install ros-jazzy-joint-state-publisher
sudo apt install ros-jazzy-joint-state-publisher-gui
sudo apt install ros-jazzy-xacro
```

- **gedit:** A text editor for editing files.
- **joint-state-publisher:** Publishes joint states for your URDF model.
- **joint-state-publisher-gui:** Provides a GUI for modifying joint positions interactively.
- **xacro:** A macro language for creating more flexible URDFs.

## Create a ROS2 Package

First, create a ROS2 package where we will store the **URDF** model, launch files, and configuration.

```bash
ros2 pkg create --build-type ament_python urdf_test
```

This creates a package named `urdf_test` using the `ament_python` build type, which is common for Python-based ROS2 packages.

## Create Directory Structure

Inside the new `urdf_test` package, create two directories — one for launch files and one for the URDF files.

```bash
cd urdf_test
mkdir launch urdf
```

- **launch:** Stores the launch files to initialize the URDF model.
- **urdf:** Stores the URDF model file.

## Write the URDF File

The URDF (**Unified Robot Description Format**) file describes the robot's physical structure. In this example, we create a basic robot with a cylindrical body.

Navigate to the `urdf` folder and create a file named `model.urdf`:

```bash
cd urdf
gedit model.urdf
```

Insert the following content into `model.urdf`:

```bash
<?xml version="1.0"?>
<robot name="Robot1">
  <link name="base_link">
    <visual>
      <geometry>
        <cylinder length="1" radius="0.4"/>
      </geometry>
    </visual>
  </link>
</robot>
```

This URDF file defines a robot called "Robot1" with a single link (`base_link)` that has a visual geometry in the shape of a cylinder (length: 1m, radius: 0.4m).

## Package XML Configuration

Now, we need to ensure that the package's `package.xml` file includes the necessary dependencies for publishing and visualizing the URDF model.

Open the `package.xml` file:

```bash
cd ..
gedit package.xml
```

Replace the content with the following:

```bash
<package format="3">
  <name>urdf_test</name>
  <version>0.0.0</version>
  <description>Simple URDF example package</description>
  <maintainer email="dhanushshettigar90@gmail.com">dhanush</maintainer>
  <license>TODO: License declaration</license>

  <exec_depend>joint_state_publisher</exec_depend>
  <exec_depend>robot_state_publisher</exec_depend>
  <exec_depend>rviz2</exec_depend>

  <export>
    <build_type>ament_python</build_type>
  </export>
</package>

```

- **joint_state_publisher:** Publishes the state of joints in your URDF.
- **robot_state_publisher:** Publishes the transforms (TFs) of the robot to describe its configuration.
- **rviz2:** A visualization tool for ROS2.

## Modify setup.py

To ensure the package installs correctly with URDF and launch files, modify the setup.py file.

Open `setup.py`:

```bash
gedit setup.py
```

Replace the content with:

```bash
from setuptools import find_packages, setup
import os
from glob import glob

package_name = 'urdf_test'

setup(
    name=package_name,
    version='0.0.0',
    packages=find_packages(exclude=['test']),
    data_files=[
        # Install launch files
        (os.path.join('share', package_name, 'launch'), glob('launch/*.py')),
        # Install URDF files
        (os.path.join('share', package_name, 'urdf'), glob('urdf/*.urdf')),
        # Install package.xml
        (os.path.join('share', package_name), ['package.xml']),
    ],
    install_requires=['setuptools'],
    zip_safe=True,
    maintainer='dhanush',
    maintainer_email='dhanushshettigar90@gmail.com',
    description='Simple URDF example package',
    license='TODO: License declaration',
    tests_require=['pytest'],
    entry_points={
        'console_scripts': [],
    },
)

```

This file defines how the package will be installed, including:

- Launch files in the `launch` folder.
- URDF files in the `urdf` folder.
- The package metadata, such as `package.xml`.

## Create a Launch File

To visualize the robot in **RViz**, create a `launch` file. This file will load the `URDF`, start the necessary `publishers`, and open `RViz`.

Navigate to the launch folder and create a file named `display.launch.py`:

```bash
cd launch
gedit display.launch.py
```
Add the following content:

```bash
import launch
from launch import LaunchDescription
from launch.actions import DeclareLaunchArgument
from launch.conditions import IfCondition, UnlessCondition
from launch.substitutions import LaunchConfiguration
import launch_ros.actions
import os


def generate_launch_description():
    pkgPath = launch_ros.substitutions.FindPackageShare(package='urdf_test').find('urdf_test')
    urdfModelPath = os.path.join(pkgPath, 'urdf/model.urdf')
    
    with open(urdfModelPath, 'r') as infp:
        robot_desc = infp.read()
    
    params = {'robot_description': robot_desc}
    
    robot_state_publisher_node = launch_ros.actions.Node(
        package='robot_state_publisher',
        executable='robot_state_publisher',
        output='screen',
        parameters=[params]
    )
    
    joint_state_publisher_node = launch_ros.actions.Node(
        package='joint_state_publisher',
        executable='joint_state_publisher',
        name='joint_state_publisher',
        parameters=[params],
        condition=launch.conditions.UnlessCondition(LaunchConfiguration('gui'))
    )
    
    joint_state_publisher_gui_node = launch_ros.actions.Node(
        package='joint_state_publisher_gui',
        executable='joint_state_publisher_gui',
        name='joint_state_publisher_gui',
        condition=launch.conditions.IfCondition(LaunchConfiguration('gui'))
    )
    
    rviz_node = launch_ros.actions.Node(
        package='rviz2',
        executable='rviz2',
        name='rviz2',
        output='screen'
    )

    return launch.LaunchDescription([
        DeclareLaunchArgument(name='gui', default_value='True', description='Flag to enable joint_state_publisher_gui'),
        DeclareLaunchArgument(name='model', default_value=urdfModelPath, description='Path to the URDF model file'),
        robot_state_publisher_node,
        joint_state_publisher_node,
        joint_state_publisher_gui_node,
        rviz_node
    ])

```

This launch file performs the following:

- Loads the `URDF` model from the `urdf/model.urdf` file.
- Starts the `robot_state_publisher` to publish robot transforms.
- Starts the `joint_state_publisher` and its GUI if needed.
- Launches `RViz2 `for visualizing the robot.


## Build the Package

Once the files are ready, navigate to the root of your workspace and build the package:

```bash
cd ../..
colcon build --packages-select urdf_test
```
`colcon build` compiles and installs your package into the workspace, making it ready for use.

## Launch the URDF in RViz

To visualize the robot in **RViz**, launch the URDF model using the command below:

```bash
source install/setup.bash
```
Run launch command

```bash
ros2 launch urdf_test display.launch.py
```

This command launches the `display.launch.py` file, opening RViz and visualizing the URDF model.

Once everything is set up correctly and launched in RViz, you should have an image like the one below:

![URDF Demo Model](https://raw.githubusercontent.com/dhanushshettigar/Getting-Started-With-ROS2/refs/heads/master/Screenshot%20from%202024-09-29%2019-41-53.png)

This confirms that your URDF model is correctly visualized in RViz. If you encounter any issues or errors, make sure to revisit each step to ensure all files are configured properly.

