# ROS 2 Interfaces for Book Module Examples

This file documents the ROS 2 topics and services that will be used as the "contracts" for the examples.

## Chapter 1: Introduction to ROS 2

-   **Topic**: `/chatter`
    -   **Type**: `std_msgs/msg/String`
    -   **Purpose**: Simple publisher/subscriber demonstration.

## Chapter 2: Bridging Python Agents to ROS 2

-   **Topic**: `/cmd_vel`
    -   **Type**: `geometry_msgs/msg/Twist`
    -   **Purpose**: To send velocity commands from the Python agent to the robot simulation.

-   **Service**: `/trigger_behavior`
    -   **Type**: `std_srvs/srv/Trigger`
    -   **Purpose**: To allow the Python agent to request a simple, predefined behavior from a ROS 2 node.

## Chapter 3: Understanding URDF

-   **Topic**: `/robot_description`
    -   **Type**: `std_msgs/msg/String`
    -   **Purpose**: The standard topic where the URDF model is published for visualization tools like RViz2.