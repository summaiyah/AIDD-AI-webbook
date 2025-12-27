# Data Model for ROS 2 Book Module Examples

This document describes the structure of data used in the examples for the ROS 2 book module.

## 1. ROS 2 Messages

The examples will primarily use standard, built-in ROS 2 message types to ensure reproducibility and focus on the core concepts.

### `geometry_msgs/msg/Twist`

Used for sending velocity commands to the simulated robot.

-   **Structure**:
    -   `linear`: `Vector3` (x, y, z)
    -   `angular`: `Vector3` (x, y, z)
-   **Usage**: The Python agent will publish `Twist` messages to a `/cmd_vel` topic to control the robot's movement.

### `std_msgs/msg/String`

Used for simple "hello world" style publisher/subscriber examples.

-   **Structure**:
    -   `data`: `string`
-   **Usage**: Chapter 1 will use this for a basic demonstration of topics.

## 2. URDF (Unified Robot Description Format) Schema

The URDF model will be a simplified bipedal robot. The XML structure will include the following key tags:

-   `<robot name="...">`: The root tag for the entire model.
-   `<link name="...">`: Defines a rigid part of the robot. Will include:
    -   `<visual>`: Defines the shape and appearance (e.g., `<box>`, `<cylinder>`).
    -   `<collision>`: Defines the collision geometry.
    -   `<inertial>`: Defines mass and inertia properties.
-   `<joint name="..." type="...">`: Defines the connection between two links. Will include:
    -   `<parent link="..." />`
    -   `<child link="..." />`
    -   `<origin xyz="..." rpy="..." />`: The transform from the parent to the child link.
    -   `<axis xyz="..." />`: The axis of rotation/translation for the joint.