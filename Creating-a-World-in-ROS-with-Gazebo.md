# Creating a World in ROS with Gazebo

## Table of Contents
1. [Introduction](#introduction)
2. [Opening and Saving an Empty World in Gazebo](#opening-and-saving-an-empty-world-in-gazebo)
    - [Step 1: Open Gazebo Sim and Select Empty World](#step-1-open-gazebo-sim-and-select-empty-world)
    - [Step 2: Save the File in SDF Format](#step-2-save-the-file-in-sdf-format)
    - [Step 3: Inspect the Saved SDF File](#step-3-inspect-the-saved-sdf-file)
3. [Inserting External Models from Gazebo Fuel](#inserting-external-models-from-gazebo-fuel)
    - [Step 1: Search for a Model in Gazebo Fuel App](#step-1-search-for-a-model-in-gazebo-fuel-app)
    - [Step 2: Copy SDF Snippet for the Model](#step-2-copy-sdf-snippet-for-the-model)
    - [Step 3: Add the SDF Snippet to Your World File](#step-3-add-the-sdf-snippet-to-your-world-file)
    - [Step 4: Open the Modified World File in Gazebo](#step-4-open-the-modified-world-file-in-gazebo)
    - [Step 5: Customize Model Position and Properties](#step-5-customize-model-position-and-properties)

---

## Introduction
Creating a custom world in Gazebo provides a foundational setup to include models, physics, and plugins. This guide walks you through creating and saving a basic world file in Gazebo, inserting models from the Gazebo Fuel App, and inspecting your custom world.

---

## Opening and Saving an Empty World in Gazebo

### Why Are We Doing This?
Starting with an empty world gives us a simple SDF file, which we can customize with external models, physics settings, or plugins. Each world in Gazebo requires an SDF file for configuration, so this step prepares us for further modifications.

### Step 1: Open Gazebo Sim and Select Empty World
To launch Gazebo Sim, open a terminal and use the following command:

```bash
export QT_QPA_PLATFORM=xcb && gz sim
```

In the Gazebo Sim interface, select Empty World from the quick start menu.

### Step 2: Save the File in SDF Format
Once the empty world opens, save it in SDF format by following these steps:

![ROS2 World](https://raw.githubusercontent.com/dhanushshettigar/Getting-Started-With-ROS2/refs/heads/master/media/GZ_World1.png)

- Go to File > Save As and ensure the file extension is .sdf.

![ROS2 World](https://raw.githubusercontent.com/dhanushshettigar/Getting-Started-With-ROS2/refs/heads/master/media/GZ_World2.png)

**Note:** Saving in SDF format is essential for compatibility with custom models and plugins.

### Step 3: Inspect the Saved SDF File
After saving, locate the file and open it in a text editor. The initial structure of the SDF file will look like this:

```xml
<?xml version="1.0" ?>
<sdf version="1.6">
  <world name="default">
    <!-- World configuration goes here -->
  </world>
</sdf>
```
This base structure is what we'll expand upon to add models and customize the environment.

---

## Inserting External Models from Gazebo Fuel

### Step 1: Search for a Model in Gazebo Fuel App

To add models to your world, visit the [Gazebo Fuel App](https://app.gazebosim.org/) and search for the model you want to use.

![ROS2 World](https://raw.githubusercontent.com/dhanushshettigar/Getting-Started-With-ROS2/refs/heads/master/media/GZ_World3.png)

### Step 2: Copy SDF Snippet for the Model

Once you've found a model, click on it. Use the **<>** button to copy an SDF snippet of the model. 

![ROS2 World](https://raw.githubusercontent.com/dhanushshettigar/Getting-Started-With-ROS2/refs/heads/master/media/GZ_World4.png)

The snippet will look like this:

```xml
<include>
  <uri>
    https://fuel.gazebosim.org/1.0/OpenRobotics/models/Mine Cart Engine
  </uri>
</include>
```

### Step 3: Add the SDF Snippet to Your World File

Open the saved SDF file from the earlier steps and paste the SDF snippet inside the **<world>** tags, like this:

```xml
<?xml version="1.0" ?>
<sdf version="1.6">
  <world name="default">
    <include>
      <uri>
        https://fuel.gazebosim.org/1.0/OpenRobotics/models/Mine Cart Engine
      </uri>
    </include>
  </world>
</sdf>
```
This addition will load the external model into your world when you start the simulation.

### Step 4: Open the Modified World File in Gazebo
To launch the modified world in Gazebo, use the following command in your terminal, replacing **<filename>** with the path to your saved SDF file:

```bash
export QT_QPA_PLATFORM=xcb && gz sim "<filename>.sdf"
```
This command opens Gazebo with your custom world, complete with external models.

### Step 5: Customize Model Position and Properties
After inserting a model, you may want to adjust its position, orientation, or other properties. In the SDF snippet, you can define these attributes within **<pose>** and other tags.

- **Position and Orientation:** To set the model’s position in the world, add a `<pose>`tag. Position values are specified in meters (x, y, z), and orientation in radians (roll, pitch, yaw).

Example:

```xml
<include>
  <uri>https://fuel.gazebosim.org/1.0/OpenRobotics/models/Mine Cart Engine</uri>
  <pose>2 0 0 0 0 1.57</pose> <!-- x=2m, y=0, z=0; yaw=1.57 radians (90 degrees) -->
</include>
```

- **Scale:** If you need to resize the model, you can use the **<scale>** tag.

Example:

```xml
<include>
  <uri>https://fuel.gazebosim.org/1.0/OpenRobotics/models/Mine Cart Engine</uri>
  <pose>2 0 0 0 0 1.57</pose>
  <scale>1.5 1.5 1.5</scale> <!-- Scales the model 1.5 times its original size in all directions -->
</include>
```

- **Other Properties:** Depending on the model, additional tags such as **<static>** can set the model to be immovable (useful for objects like buildings).

Example:

```xml
<include>
  <uri>https://fuel.gazebosim.org/1.0/OpenRobotics/models/Mine Cart Engine</uri>
  <pose>2 0 0 0 0 1.57</pose>
  <static>true</static> <!-- Sets the model as static (it won’t move or respond to physics) -->
</include>
```
After making these adjustments, save your SDF file and reopen it in Gazebo to see your changes.