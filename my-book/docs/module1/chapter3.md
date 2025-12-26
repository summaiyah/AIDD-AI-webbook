# Chapter 3: Understanding URDF for Humanoids

## Introduction

In the previous chapters, you've established a strong foundation in ROS 2 communication and learned how to bridge your Python code with robot controllers using `rclpy`. Now, we'll delve into how robots are physically described within the ROS ecosystem: through the Unified Robot Description Format, or URDF. This chapter will introduce you to the basics of URDF, focusing on creating a simplified bipedal humanoid model. Understanding URDF is crucial for visualizing robots in simulators like RViz2, enabling you to bring your theoretical robot designs to life in a virtual environment.

## What is URDF?

URDF is an XML format used in ROS to describe all elements of a robot model. It specifies the robot's kinematic and dynamic properties, visual appearance, and collision properties. A URDF file is essentially a blueprint that tells ROS-enabled software how your robot is structured.

The two most fundamental elements in a URDF file are:
-   **Links**: Represent the rigid bodies of the robot (e.g., a limb, a torso, a wheel).
-   **Joints**: Represent the connections between links, defining their relative motion (e.g., a revolute joint for rotation, a prismatic joint for sliding).

### Links and Joints
<!-- DIAGRAM: URDF Structure and Robot Model -->

Every robot is composed of one or more links connected by joints. The structure is hierarchical, forming a kinematic chain or tree.

#### Defining a Link

A link is defined using the `<link>` tag. It can contain `<visual>`, `<collision>`, and `<inertial>` elements.

-   **`<visual>`**: Describes how the link looks. This is used by visualization tools like RViz2.
    -   `<geometry>`: Defines the shape (e.g., `<box>`, `<cylinder>`, `<sphere>`).
    -   `<material>`: Defines the color and texture.
-   **`<collision>`**: Describes the link's physical properties for collision detection. Often simpler than the visual geometry.
-   **`<inertial>`**: Defines the mass, center of mass, and inertia tensor. Important for physics simulations.

#### Defining a Joint

A joint is defined using the `<joint>` tag. Key attributes include `name` and `type` (e.g., `revolute`, `prismatic`, `fixed`).

-   **`<parent link="...">`**: Specifies the name of the parent link.
-   **`<child link="...">`**: Specifies the name of the child link.
-   **`<origin xyz="..." rpy="..." />`**: Defines the transformation from the parent link's frame to the child link's frame. `xyz` is translation, `rpy` (roll, pitch, yaw) is rotation.
-   **`<axis xyz="...">`**: For revolute and prismatic joints, specifies the axis of rotation or translation.

### Simplified Bipedal Humanoid Model: URDF Example

Let's construct a simple URDF for a bipedal humanoid. To keep it focused on core URDF concepts, we'll simplify its structure, omitting complex sensors or detailed meshes. Our robot will consist of a torso, a head, and two basic legs.

```xml
<?xml version="1.0"?>
<robot name="simplified_humanoid">

  <!-- Base Link (Torso) -->
  <link name="torso_link">
    <visual>
      <geometry>
        <box size="0.2 0.1 0.4"/>
      </geometry>
      <material name="blue">
        <color rgba="0 0 0.8 1"/>
      </material>
    </visual>
    <collision>
      <geometry>
        <box size="0.2 0.1 0.4"/>
      </geometry>
    </collision>
    <inertial>
      <mass value="10.0"/>
      <inertia ixx="1.0" ixy="0.0" ixz="0.0" iyy="1.0" iyz="0.0" izz="1.0"/>
    </inertial>
  </link>

  <!-- Head Link -->
  <link name="head_link">
    <visual>
      <geometry>
        <sphere radius="0.1"/>
      </geometry>
      <material name="red">
        <color rgba="0.8 0 0 1"/>
      </material>
    </visual>
    <collision>
      <geometry>
        <sphere radius="0.1"/>
      </geometry>
    </collision>
    <inertial>
      <mass value="1.0"/>
      <inertia ixx="0.1" ixy="0.0" ixz="0.0" iyy="0.1" iyz="0.0" izz="0.1"/>
    </inertial>
  </link>

  <!-- Head Joint -->
  <joint name="head_joint" type="fixed">
    <parent link="torso_link"/>
    <child link="head_link"/>
    <origin xyz="0 0 0.25" rpy="0 0 0"/> <!-- Position head above torso -->
  </joint>

  <!-- Right Leg Link -->
  <link name="right_leg_link">
    <visual>
      <geometry>
        <cylinder length="0.3" radius="0.03"/>
      </geometry>
      <material name="green">
        <color rgba="0 0.8 0 1"/>
      </material>
    </visual>
    <collision>
      <geometry>
        <cylinder length="0.3" radius="0.03"/>
      </geometry>
    </collision>
    <inertial>
      <mass value="3.0"/>
      <inertia ixx="0.1" ixy="0.0" ixz="0.0" iyy="0.1" iyz="0.0" izz="0.1"/>
    </inertial>
  </link>

  <!-- Right Leg Joint (Revolute) -->
  <joint name="right_hip_joint" type="revolute">
    <parent link="torso_link"/>
    <child link="right_leg_link"/>
    <origin xyz="0 -0.05 -0.2" rpy="0 0 0"/> <!-- Offset from torso bottom-right -->
    <axis xyz="1 0 0"/> <!-- Rotate around X-axis -->
    <limit lower="-1.57" upper="1.57" effort="100" velocity="10"/>
  </joint>

  <!-- Left Leg Link -->
  <link name="left_leg_link">
    <visual>
      <geometry>
        <cylinder length="0.3" radius="0.03"/>
      </geometry>
      <material name="green"/>
    </visual>
    <collision>
      <geometry>
        <cylinder length="0.3" radius="0.03"/>
      </geometry>
    </collision>
    <inertial>
      <mass value="3.0"/>
      <inertia ixx="0.1" ixy="0.0" ixz="0.0" iyy="0.1" iyz="0.0" izz="0.1"/>
    </inertial>
  </link>

  <!-- Left Leg Joint (Revolute) -->
  <joint name="left_hip_joint" type="revolute">
    <parent link="torso_link"/>
    <child link="left_leg_link"/>
    <origin xyz="0 0.05 -0.2" rpy="0 0 0"/> <!-- Offset from torso bottom-left -->
    <axis xyz="1 0 0"/> <!-- Rotate around X-axis -->
    <limit lower="-1.57" upper="1.57" effort="100" velocity="10"/>
  </joint>

</robot>
```
*Code Example 3.1: Simplified URDF for a bipedal humanoid robot (`simplified_humanoid.urdf`).*

## Visualizing the URDF Model in RViz2

To see your URDF model, you'll need to use RViz2, the ROS 2 visualization tool. This requires a `robot_state_publisher` node to read the URDF and publish the robot's state.

First, create a `launch` directory in your package (`~/ros2_ws/src/chapter3_examples/launch/`).

Then, create a Python launch file (e.g., `display_humanoid.launch.py`):

```python
# ~/ros2_ws/src/chapter3_examples/launch/display_humanoid.launch.py
import os
from ament_index_python.packages import get_package_share_directory
from launch import LaunchDescription
from launch_ros.actions import Node
from launch.actions import DeclareLaunchArgument
from launch.substitutions import LaunchConfiguration, Command

def generate_launch_description():
    # Declare the package name
    pkg_name = 'chapter3_examples'
    pkg_share_dir = get_package_share_directory(pkg_name)
    
    # Path to your URDF file
    urdf_file_path = os.path.join(pkg_share_dir, 'urdf', 'simplified_humanoid.urdf')

    # Read the URDF file
    robot_description_content = Command(['xacro ', urdf_file_path])
    
    # Robot State Publisher Node
    robot_state_publisher_node = Node(
        package='robot_state_publisher',
        executable='robot_state_publisher',
        name='robot_state_publisher',
        output='screen',
        parameters=[{'robot_description': robot_description_content}]
    )

    # RViz2 Node
    rviz_config_path = os.path.join(pkg_share_dir, 'rviz', 'view_urdf.rviz') # Assuming a default rviz config
    rviz_node = Node(
        package='rviz2',
        executable='rviz2',
        name='rviz2',
        output='screen',
        arguments=['-d', rviz_config_path]
    )

    return LaunchDescription([
        robot_state_publisher_node,
        rviz_node
    ])
```
*Code Example 3.2: A Python launch file to display the `simplified_humanoid.urdf` in RViz2.*

You would also need a basic RViz configuration file `view_urdf.rviz` (which can be created by saving the default RViz configuration after adding a `RobotModel` display and pointing it to the `robot_description` topic).

## Building and Running the Examples

### Create the Package

Assuming you are in your `~/ros2_ws/src` directory:

```bash
ros2 pkg create --build-type ament_python chapter3_examples --dependencies rviz2 robot_state_publisher
```

### Add Files

- Place `simplified_humanoid.urdf` in `~/ros2_ws/src/chapter3_examples/urdf/`. You might need to create the `urdf` directory.
- Place `display_humanoid.launch.py` in `~/ros2_ws/src/chapter3_examples/launch/`. You might need to create the `launch` directory.
- Create an empty `~/ros2_ws/src/chapter3_examples/rviz/` directory for the rviz config if needed, or point to a system default.

### Update `setup.py`

Edit `~/ros2_ws/src/chapter3_examples/setup.py` to include the URDF and launch files:

```python
from setuptools import find_packages, setup
import os
from glob import glob

package_name = 'chapter3_examples'

setup(
    name=package_name,
    version='0.0.0',
    packages=find_packages(exclude=['test']),
    data_files=[
        ('share/' + package_name, ['package.xml']),
        (os.path.join('share', package_name, 'launch'), glob(os.path.join('launch', '*launch.[pxy][y|m]'))),
        (os.path.join('share', package_name, 'urdf'), glob(os.path.join('urdf', '*.urdf'))),
        # If you have an rviz config file
        # (os.path.join('share', package_name, 'rviz'), glob(os.path.join('rviz', '*.rviz'))),
    ],
    install_requires=['setuptools'],
    zip_safe=True,
    maintainer='Your Name',
    maintainer_email='you@example.com',
    description='ROS 2 examples for Chapter 3: URDF for Humanoids',
    license='Apache-2.0',
    tests_require=['pytest'],
    entry_points={
        'console_scripts': [
        ],
    },
)
```

### Build the Package

Navigate to your workspace root (`~/ros2_ws/`) and build:

```bash
colcon build --packages-select chapter3_examples
```

### Run the Example

First, source your workspace:

```bash
source install/setup.bash
```

Then, launch the display:

```bash
ros2 launch chapter3_examples display_humanoid.launch.py
```

RViz2 should launch, displaying your simplified humanoid robot.

## Conclusion

This chapter introduced you to URDF, the essential XML format for describing robot models in ROS 2. You learned about links and joints, and how to construct a simplified bipedal humanoid model. Furthermore, you gained practical experience visualizing this model using RViz2. With this knowledge, you can now define the physical structure of robots, a crucial step for simulation and real-world robot development.
