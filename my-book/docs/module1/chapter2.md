# Chapter 2: Bridging Python Agents to ROS Controllers using rclpy

## Introduction

In the previous chapter, you gained a foundational understanding of ROS 2's core communication mechanisms: Nodes, Topics, and Services. Now, we'll leverage your intermediate Python skills to bridge the gap between your Python AI agents and ROS 2 robot controllers. This chapter focuses on using `rclpy`, the Python client library for ROS 2, to enable basic bidirectional communication. You'll learn how to send commands to a robot (publishing messages), receive sensor data (subscribing to topics), and trigger specific robot behaviors (calling services) directly from your Python code.

## `rclpy` Basics
<!-- DIAGRAM: Python-ROS 2 Bridging -->

`rclpy` provides a Pythonic interface for interacting with ROS 2. It wraps the underlying C++ ROS 2 client library (rcl), allowing Python developers to write ROS 2 applications efficiently. Key functionalities of `rclpy` include:
- Initializing and shutting down the ROS 2 system.
- Creating and managing nodes.
- Creating publishers, subscribers, service clients, and service servers.
- Spinning the node to process callbacks.

### Publishers and Subscribers with `rclpy`

Building on Chapter 1's concepts, we'll implement Python publishers and subscribers that interact with the ROS 2 graph. For control, we'll use the `geometry_msgs/msg/Twist` message type, which is standard for sending velocity commands to robots.

#### Python Publisher Example (`simple_velocity_publisher.py`)

This example shows a Python node that publishes `Twist` messages to a `/cmd_vel` topic, which a robot typically subscribes to for movement commands.

```python
# ~/ros2_ws/src/chapter2_examples/chapter2_pkg/chapter2_pkg/simple_velocity_publisher.py
import rclpy
from rclpy.node import Node
from geometry_msgs.msg import Twist # Import the Twist message type

class SimpleVelocityPublisher(Node):
    def __init__(self):
        super().__init__('simple_velocity_publisher_node')
        self.publisher_ = self.create_publisher(Twist, '/cmd_vel', 10)
        timer_period = 0.5  # seconds
        self.timer = self.create_timer(timer_period, self.timer_callback)
        self.linear_speed = 0.5 # m/s
        self.angular_speed = 0.2 # rad/s
        self.get_logger().info('SimpleVelocityPublisher node has been started.')

    def timer_callback(self):
        msg = Twist()
        # Set linear velocity (move straight)
        msg.linear.x = self.linear_speed
        msg.linear.y = 0.0
        msg.linear.z = 0.0
        # Set angular velocity (turn)
        msg.angular.x = 0.0
        msg.angular.y = 0.0
        msg.angular.z = self.angular_speed

        self.publisher_.publish(msg)
        self.get_logger().info(f'Publishing Twist: linear.x={msg.linear.x}, angular.z={msg.angular.z}')

def main(args=None):
    rclpy.init(args=args)
    simple_velocity_publisher = SimpleVelocityPublisher()
    rclpy.spin(simple_velocity_publisher)
    simple_velocity_publisher.destroy_node()
    rclpy.shutdown()

if __name__ == '__main__':
    main()
```
*Code Example 2.1: A Python ROS 2 node publishing `geometry_msgs/msg/Twist` messages to control a robot's velocity.*

#### Python Subscriber Example (`simple_odom_subscriber.py`)

This example shows a Python node subscribing to an odometry topic (e.g., `/odom`) to receive robot pose and velocity information. For simplicity, we'll simulate an odometry publisher for now, or assume a robot simulation is running.

```python
# ~/ros2_ws/src/chapter2_examples/chapter2_pkg/chapter2_pkg/simple_odom_subscriber.py
import rclpy
from rclpy.node import Node
from nav_msgs.msg import Odometry # Standard message for odometry data

class SimpleOdometrySubscriber(Node):
    def __init__(self):
        super().__init__('simple_odom_subscriber_node')
        self.subscription = self.create_subscription(
            Odometry,
            '/odom',
            self.listener_callback,
            10)
        self.subscription  # prevent unused variable warning
        self.get_logger().info('SimpleOdometrySubscriber node has been started. Listening for /odom.')

    def listener_callback(self, msg):
        # Extract and print interesting parts of the odometry message
        position = msg.pose.pose.position
        orientation = msg.pose.pose.orientation
        linear_velocity = msg.twist.twist.linear
        angular_velocity = msg.twist.twist.angular

        self.get_logger().info(f'Received Odometry:')
        self.get_logger().info(f'  Position: x={position.x:.2f}, y={position.y:.2f}, z={position.z:.2f}')
        self.get_logger().info(f'  Orientation: x={orientation.x:.2f}, y={orientation.y:.2f}, z={orientation.z:.2f}, w={orientation.w:.2f}')
        self.get_logger().info(f'  Linear Velocity: x={linear_velocity.x:.2f}, y={linear_velocity.y:.2f}, z={linear_velocity.z:.2f}')
        self.get_logger().info(f'  Angular Velocity: x={angular_velocity.x:.2f}, y={angular_velocity.y:.2f}, z={angular_velocity.z:.2f}')

def main(args=None):
    rclpy.init(args=args)
    simple_odom_subscriber = SimpleOdometrySubscriber()
    rclpy.spin(simple_odom_subscriber)
    simple_odom_subscriber.destroy_node()
    rclpy.shutdown()

if __name__ == '__main__':
    main()
```
*Code Example 2.2: A Python ROS 2 node subscribing to the `/odom` topic to receive robot odometry data.*

### Services with `rclpy`

Similar to Chapter 1, `rclpy` provides straightforward ways to create service clients and servers in Python. This enables your Python AI agent to request specific actions or data from other ROS 2 components.

#### Python Service Server Example (`simple_detection_server.py`)

This server will simulate a simple object detection service, returning whether an "object" was detected.

```python
# ~/ros2_ws/src/chapter2_examples/chapter2_pkg/chapter2_pkg/simple_detection_server.py
import rclpy
from rclpy.node import Node
from example_interfaces.srv import AddTwoInts # Using a simple example service for clarity

class SimpleDetectionServer(Node):
    def __init__(self):
        super().__init__('simple_detection_server_node')
        self.srv = self.create_service(AddTwoInts, 'detect_object', self.detect_callback)
        self.get_logger().info('SimpleDetectionServer node has been started. Waiting for requests...')

    def detect_callback(self, request, response):
        # In a real scenario, this would involve image processing or sensor fusion
        # For this example, let's just "detect" if the sum is even
        object_detected = (request.a + request.b) % 2 == 0
        response.sum = request.a + request.b
        self.get_logger().info(f'Incoming request: {request.a} + {request.b}. Object detected: {object_detected}')
        return response

def main(args=None):
    rclpy.init(args=args)
    simple_detection_server = SimpleDetectionServer()
    rclpy.spin(simple_detection_server)
    simple_detection_server.destroy_node()
    rclpy.shutdown()

if __name__ == '__main__':
    main()
```
*Code Example 2.3: A Python ROS 2 service server node simulating an object detection service. It uses `AddTwoInts` service type for a simple demonstration.*

#### Python Service Client Example (`simple_detection_client.py`)

This client will request the `detect_object` service from the server.

```python
# ~/ros2_ws/src/chapter2_examples/chapter2_pkg/chapter2_pkg/simple_detection_client.py
import rclpy
from rclpy.node import Node
from example_interfaces.srv import AddTwoInts # Same service type as server
import sys

class SimpleDetectionClient(Node):
    def __init__(self):
        super().__init__('simple_detection_client_node')
        self.cli = self.create_client(AddTwoInts, 'detect_object')
        while not self.cli.wait_for_service(timeout_sec=1.0):
            self.get_logger().info('service not available, waiting again...')
        self.req = AddTwoInts.Request()
        self.get_logger().info('SimpleDetectionClient node has been started.')

    def send_request(self, a, b):
        self.req.a = a
        self.req.b = b
        self.get_logger().info(f'Sending request: {self.req.a} + {self.req.b} to detect_object service...')
        self.future = self.cli.call_async(self.req)
        rclpy.spin_until_future_complete(self, self.future)
        return self.future.result()

def main(args=None):
    rclpy.init(args=args)
    simple_detection_client = SimpleDetectionClient()
    
    if len(sys.argv) != 3:
        simple_detection_client.get_logger().info('Usage: ros2 run chapter2_pkg simple_detection_client A B')
        simple_detection_client.destroy_node()
        rclpy.shutdown()
        sys.exit(1)

    response = simple_detection_client.send_request(int(sys.argv[1]), int(sys.argv[2]))
    simple_detection_client.get_logger().info(
        f'Result of detect_object: sum={response.sum}. Object detected (even sum): {(response.sum % 2 == 0)}')
    simple_detection_client.destroy_node()
    rclpy.shutdown()

if __name__ == '__main__':
    main()
```
*Code Example 2.4: A Python ROS 2 service client node requesting the `detect_object` service.*

## Building and Running the Examples

To run these examples, you first need to create a ROS 2 package.

### Create the Package

Assuming you are in your `~/ros2_ws/src` directory:

```bash
ros2 pkg create --build-type ament_python chapter2_pkg
```

### Add the Python Nodes

Place the `simple_velocity_publisher.py`, `simple_odom_subscriber.py`, `simple_detection_server.py`, and `simple_detection_client.py` files into the `~/ros2_ws/src/chapter2_examples/chapter2_pkg/` directory.

### Update `setup.py`

Edit `~/ros2_ws/src/chapter2_examples/setup.py` to add entry points for your nodes:

```python
from setuptools import find_packages, setup

package_name = 'chapter2_pkg'

setup(
    name=package_name,
    version='0.0.0',
    packages=find_packages(exclude=['test']),
    data_files=[
        ('share/' + package_name, ['package.xml']),
    ],
    install_requires=['setuptools'],
    zip_safe=True,
    maintainer='Your Name',
    maintainer_email='you@example.com',
    description='ROS 2 examples for Chapter 2: Bridging Python to ROS 2',
    license='Apache-2.0',
    tests_require=['pytest'],
    entry_points={
        'console_scripts': [
            'velocity_publisher = chapter2_pkg.simple_velocity_publisher:main',
            'odom_subscriber = chapter2_pkg.simple_odom_subscriber:main',
            'detection_server = chapter2_pkg.simple_detection_server:main',
            'detection_client = chapter2_pkg.simple_detection_client:main',
        ],
    },
)
```

### Build the Package

Navigate to your workspace root (`~/ros2_ws/`) and build:

```bash
colcon build --packages-select chapter2_pkg
```

### Run the Examples

First, source your workspace to make the new executables available:

```bash
source install/setup.bash
```

Then, open separate terminals for each node as needed.

**Run the Service Server:**
```bash
ros2 run chapter2_pkg detection_server
```

**Run the Velocity Publisher (and potentially a robot simulation subscribing to /cmd_vel):**
```bash
ros2 run chapter2_pkg velocity_publisher
```

**Run the Odometry Subscriber (assuming an /odom publisher is active, e.g., from a simulation):**
```bash
ros2 run chapter2_pkg odom_subscriber
```

**Run the Service Client (from a new terminal, with arguments):**
```bash
ros2 run chapter2_pkg detection_client 5 3
```
You should see the client sending a request and the server responding.

## Conclusion

This chapter has equipped you with the ability to create sophisticated Python-based ROS 2 applications. You've mastered how to use `rclpy` to publish commands, subscribe to sensor data, and interact with ROS 2 services, forming the backbone for any intelligent robot agent. In the next chapter, we will shift our focus to understanding how robots are physically described, using the Unified Robot Description Format (URDF).
