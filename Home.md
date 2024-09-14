![dhanush shettigar ros2 cover on ubuntu](https://raw.githubusercontent.com/dhanushshettigar/Getting-Started-With-ROS2/master/cover-image.png)

# ROS 2 Installation Guide for Ubuntu

Welcome to the ROS 2 Installation Guide for Ubuntu! This wiki provides a comprehensive step-by-step guide to help you install and set up ROS 2 on your Ubuntu system. Whether you're a beginner or an experienced developer, you'll find the information you need to get started with ROS 2.

## Table of Contents

1. [Introduction](#introduction)
2. [Prerequisites](#prerequisites)
3. [Installation Instructions](#installation-instructions)
   - [Enable required repositories](#1-enable-required-repositories)
   - [Install development tools](#2-install-development-tools)
   - [Install ROS 2](#3-install-ros-2)
4. [Post-Installation Setup](#post-installation-setup)
   - [Set Up Your Environment](#set-up-your-environment)
5. [Troubleshooting](#troubleshooting)
6. [Resources and References](#resources-and-references)

## Introduction

ROS 2 (Robot Operating System 2) is an open-source robotics middleware suite that provides libraries and tools for building robot applications. This guide will walk you through the process of installing ROS 2 on Ubuntu, including setting up your environment and verifying the installation.

## Prerequisites

Before you begin, make sure you have the following:

- An Ubuntu system.
- A user account with sudo privileges.
- Basic knowledge of using the terminal.

## Installation Instructions

### 1. **Enable required repositories**

You will need to add the ROS 2 apt repository to your system.

1. First ensure that the Ubuntu Universe repository is enabled
    ```bash
    sudo apt install software-properties-common
    ```

    ```bash
    sudo add-apt-repository universe
    ```
2. Now add the ROS 2 GPG key with apt
    ```bash
    sudo apt update && sudo apt install curl -y
    ```

    ```bash
    sudo curl -sSL https://raw.githubusercontent.com/ros/rosdistro/master/ros.key -o /usr/share/keyrings/ros-archive-keyring.gpg
    ```
3. Then add the repository to your sources list
    ```bash
    echo "deb [arch=$(dpkg --print-architecture) signed-by=/usr/share/keyrings/ros-archive-keyring.gpg] http://packages.ros.org/ros2/ubuntu $(. /etc/os-release && echo $UBUNTU_CODENAME) main" | sudo tee /etc/apt/sources.list.d/ros2.list > /dev/null
    ```

### 2. **Install development tools**

If you are going to build ROS packages or otherwise do development, you can also install the development tools:
    ```bash
    sudo apt update && sudo apt install ros-dev-tools
    ```

### 3. **Install ROS 2**

1. Update your apt repository caches after setting up the repositories.

    ```bash
    sudo apt update
    ```
2. ROS 2 packages are built on frequently updated Ubuntu systems. It is always recommended that you ensure your system is up to date before installing new packages

    ```bash
    sudo apt upgrade
    ```
3. Desktop Install (Recommended): ROS, RViz, demos, tutorials.

    ```bash
    sudo apt install ros-jazzy-desktop
    ```
4. ROS-Base Install (Bare Bones): Communication libraries, message packages, command line tools. No GUI tools.

    ```bash
    sudo apt install ros-jazzy-ros-base
    ```

## Post-Installation Setup

### **Set Up Your Environment**

1. **Source the setup files**

You will need to run this command on every new shell you open to have access to the ROS 2 commands, like so:

    ```bash
    source /opt/ros/jazzy/setup.bash
    ```
**or**

2. **Add sourcing to your shell startup script**

If you don’t want to have to source the setup file every time you open a new shell (skipping task 1), then you can add the command to your shell startup script:

    ```bash
    echo "source /opt/ros/jazzy/setup.bash" >> ~/.bashrc
    ```

To undo this, locate your system’s shell startup script and remove the appended source command.

## Troubleshooting

- **Issue: `ros2` command not found**  
  Solution: Ensure that you've sourced the setup script and that it's correctly added to your shell's startup script.

- **Issue: Packages not found**  
  Solution: Verify that you've installed the correct ROS 2 distribution and that your environment is properly set up.

For more detailed troubleshooting, check the [ROS 2 documentation](https://docs.ros.org/en/jazzy/Tutorials/Beginner-CLI-Tools/Configuring-ROS2-Environment.html).

## Resources and References

- [Official ROS 2 Documentation](https://docs.ros.org/en/jazzy/)
- [ROS 2 Installation Guide](https://docs.ros.org/en/jazzy/Installation/Ubuntu-Install-Debs.html)
- [ROS 2 Github](https://github.com/ros2)

