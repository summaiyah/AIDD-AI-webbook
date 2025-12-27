# Quickstart Guide: Setting up for the ROS 2 Book Module

This guide provides the steps to set up your environment to run the code examples in this module and to set up the Docusaurus project.

## Prerequisites

-   **Operating System**: Ubuntu 22.04 (Jammy Jellyfish) for ROS 2.
-   **Programming Experience**: Intermediate Python knowledge is assumed.
-   **Node.js**: Required for Docusaurus. Ensure Node.js (version 16.x or higher) and npm are installed.

## 1. Install ROS 2 Humble

Follow the official ROS 2 documentation to install ROS 2 Humble Hawksbill Desktop:
[https://docs.ros.org/en/humble/Installation/Ubuntu-Install-Debians.html](https://docs.ros.org/en/humble/Installation/Ubuntu-Install-Debians.html)

Ensure you source the ROS 2 setup file in your `.bashrc` as instructed in the guide:
```bash
echo "source /opt/ros/humble/setup.bash" >> ~/.bashrc
source ~/.bashrc
```

## 2. Create a Colcon Workspace

A `colcon` workspace is where you will build and run your ROS 2 packages.

```bash
mkdir -p ~/ros2_ws/src
cd ~/ros2_ws
```

## 3. Set up Docusaurus Project

Navigate to your project's root directory (`C:\Users\CG\Desktop\AI book\BOOK1`).
Create the Docusaurus project in a directory named `my-book`:

```bash
npx create-docusaurus@latest my-book classic
cd my-book
```
Now you can start the development server to see your book:
```bash
npm start
```

## 4. Running the First ROS 2 Example (from Module 1, Chapter 1)

Once you have the code for the Chapter 1 example package (`simple_publisher`), place it in your `~/ros2_ws/src` directory.

Then, build and run the example:
```bash
cd ~/ros2_ws
colcon build --packages-select simple_publisher
source install/setup.bash
ros2 run simple_publisher publisher_node
```

In a new terminal, run the subscriber:
```bash
cd ~/ros2_ws
source install/setup.bash
ros2 run simple_publisher subscriber_node
```
You should see the "hello world" messages being printed.