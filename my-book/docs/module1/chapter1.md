# Chapter 1: Introduction to ROS 2: Nodes, Topics, and Services

## Introduction

Welcome to the exciting world of the Robot Operating System 2 (ROS 2)! This chapter will provide you with a foundational understanding of ROS 2, the powerful middleware that enables robots to perform complex tasks. As an intermediate Python developer new to robotics, you'll find ROS 2's Python client library (`rclpy`) intuitive, allowing you to bridge your existing programming skills into robot control and perception. By the end of this chapter, you'll be able to create, build, and run basic ROS 2 applications.

## What is ROS 2?

ROS 2 is an open-source framework for robot development. It provides services typical of an operating system, including hardware abstraction, device drivers, libraries, visualizers, message-passing, and package management. While not a real-time operating system itself, ROS 2 is designed to be compatible with real-time systems, making it suitable for a wide range of robotics applications. Its distributed nature allows different components of a robot system to run on various machines and communicate seamlessly.

## Key ROS 2 Concepts
<!-- DIAGRAM: ROS 2 Nodes, Topics, Services -->

At the heart of ROS 2 are several fundamental concepts that facilitate communication and modularity in a robot system. We will focus on Nodes, Topics, and Services.

### Nodes

A **Node** is an executable process in a ROS 2 system that performs computation. Think of a node as a single, focused program or module. For example, one node might control the robot's motors, another might process camera data, and yet another might plan the robot's path. ROS 2 applications are typically built as a collection of many small, purpose-specific nodes working together.

Nodes are independent and communicate with each other using the ROS 2 communication mechanisms. This modularity allows for easier development, testing, and debugging of individual robot functionalities. Each node should ideally be responsible for a single module purpose (e.g., controlling a single sensor, actuator, or implementing an algorithm).

```python
# ~/ros2_ws/src/chapter1_examples/chapter1_pkg/chapter1_pkg/simple_publisher.py
import rclpy
from rclpy.node import Node
from std_msgs.msg import String

class SimplePublisher(Node):
    def __init__(self):
        super().__init__('simple_publisher_node')
        self.publisher_ = self.create_publisher(String, 'chatter', 10)
        timer_period = 0.5  # seconds
        self.timer = self.create_timer(timer_period, self.timer_callback)
        self.i = 0
        self.get_logger().info('SimplePublisher node has been started.')

    def timer_callback(self):
        msg = String()
        msg.data = 'Hello ROS 2! %d' % self.i
        self.publisher_.publish(msg)
        self.get_logger().info('Publishing: "%s"' % msg.data)
        self.i += 1

def main(args=None):
    rclpy.init(args=args)
    simple_publisher = SimplePublisher()
    rclpy.spin(simple_publisher)
    simple_publisher.destroy_node()
    rclpy.shutdown()

if __name__ == '__main__':
    main()
```
*Code Example 1.1: A simple ROS 2 publisher node written in Python (`simple_publisher.py`). This node publishes a "Hello ROS 2!" message to a topic named 'chatter' every 0.5 seconds.*

### Topics

**Topics** are the most common way for nodes to asynchronously exchange messages in a ROS 2 system. It's a publish-subscribe model: a node publishes messages to a topic, and any node subscribed to that topic will receive those messages. Messages are data structures (like classes in Python) that can contain primitive types, arrays, or even nested message types.

Topics provide a many-to-many, anonymous communication mechanism. Publishers don't know who their subscribers are, and subscribers don't know who their publishers are. They only agree on the topic name and the message type. This decoupling allows for highly modular and flexible robot architectures.

```python
# ~/ros2_ws/src/chapter1_examples/chapter1_pkg/chapter1_pkg/simple_subscriber.py
import rclpy
from rclpy.node import Node
from std_msgs.msg import String

class SimpleSubscriber(Node):
    def __init__(self):
        super().__init__('simple_subscriber_node')
        self.subscription = self.create_subscription(
            String,
            'chatter',
            self.listener_callback,
            10)
        self.subscription  # prevent unused variable warning
        self.get_logger().info('SimpleSubscriber node has been started.')

    def listener_callback(self, msg):
        self.get_logger().info('I heard: "%s"' % msg.data)

def main(args=None):
    rclpy.init(args=args)
    simple_subscriber = SimpleSubscriber()
    rclpy.spin(simple_subscriber)
    simple_subscriber.destroy_node()
    rclpy.shutdown()

if __name__ == '__main__':
    main()
```
*Code Example 1.2: A simple ROS 2 subscriber node written in Python (`simple_subscriber.py`). This node listens for messages on the 'chatter' topic and prints what it receives.*

### Services

**Services** are a request/reply communication mechanism in ROS 2, designed for synchronous interactions. When a client node needs a specific piece of information or wants a particular action performed by a server node, it sends a request. The server node processes the request and sends back a response.

Unlike topics, which are asynchronous and unidirectional (publisher to many subscribers), services are synchronous and bidirectional (client sends request, server sends response to that specific client). Services are suitable for operations that have a clear start and end, like "get current robot status" or "trigger emergency stop".

```python
# ~/ros2_ws/src/chapter1_examples/chapter1_pkg/chapter1_pkg/simple_service_server.py
import rclpy
from rclpy.node import Node
from std_srvs.srv import Trigger # Using a standard service type

class SimpleServiceServer(Node):
    def __init__(self):
        super().__init__('simple_service_server_node')
        self.srv = self.create_service(Trigger, 'trigger_action', self.trigger_callback)
        self.get_logger().info('SimpleServiceServer node has been started. Waiting for requests...')

    def trigger_callback(self, request, response):
        self.get_logger().info('Incoming request: Triggering action...')
        # Perform some action here
        response.success = True
        response.message = "Action triggered successfully!"
        self.get_logger().info('Sending response: "%s"' % response.message)
        return response

def main(args=None):
    rclpy.init(args=args)
    simple_service_server = SimpleServiceServer()
    rclpy.spin(simple_service_server)
    simple_service_server.destroy_node()
    rclpy.shutdown()

if __name__ == '__main__':
    main()
```
*Code Example 1.3: A simple ROS 2 service server node written in Python (`simple_service_server.py`). This node provides a service named 'trigger_action' that responds to trigger requests.*

```python
# ~/ros2_ws/src/chapter1_examples/chapter1_pkg/chapter1_pkg/simple_service_client.py
import rclpy
from rclpy.node import Node
from std_srvs.srv import Trigger # Using a standard service type
import sys

class SimpleServiceClient(Node):
    def __init__(self):
        super().__init__('simple_service_client_node')
        self.cli = self.create_client(Trigger, 'trigger_action')
        while not self.cli.wait_for_service(timeout_sec=1.0):
            self.get_logger().info('service not available, waiting again...')
        self.req = Trigger.Request()
        self.get_logger().info('SimpleServiceClient node has been started.')

    def send_request(self):
        self.get_logger().info('Sending request to trigger_action service...')
        self.future = self.cli.call_async(self.req)
        rclpy.spin_until_future_complete(self, self.future)
        return self.future.result()

def main(args=None):
    rclpy.init(args=args)
    simple_service_client = SimpleServiceClient()
    response = simple_service_client.send_request()
    simple_service_client.get_logger().info(
        'Result of trigger_action: success=%s, message="%s"' % (response.success, response.message))
    simple_service_client.destroy_node()
    rclpy.shutdown()

if __name__ == '__main__':
    main()
```
*Code Example 1.4: A simple ROS 2 service client node written in Python (`simple_service_client.py`). This node sends a request to the 'trigger_action' service and prints the response.*

## Building and Running the Examples

To run these examples, you first need to create a ROS 2 package.

### Create the Package

Assuming you are in your `~/ros2_ws/src` directory:

```bash
ros2 pkg create --build-type ament_python chapter1_pkg
```

This creates a directory structure for your new package.

### Add the Python Nodes

Place the `simple_publisher.py`, `simple_subscriber.py`, `simple_service_server.py`, and `simple_service_client.py` files into the `~/ros2_ws/src/chapter1_pkg/chapter1_pkg/` directory.

### Update `setup.py`

Edit `~/ros2_ws/src/chapter1_pkg/setup.py` to add entry points for your nodes:

```python
from setuptools import find_packages, setup

package_name = 'chapter1_pkg'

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
    description='ROS 2 examples for Chapter 1: Nodes, Topics, Services',
    license='Apache-2.0',
    tests_require=['pytest'],
    entry_points={
        'console_scripts': [
            'publisher_node = chapter1_pkg.simple_publisher:main',
            'subscriber_node = chapter1_pkg.simple_subscriber:main',
            'service_server_node = chapter1_pkg.simple_service_server:main',
            'service_client_node = chapter1_pkg.simple_service_client:main',
        ],
    },
)
```

### Build the Package

Navigate to your workspace root (`~/ros2_ws/`) and build:

```bash
colcon build --packages-select chapter1_pkg
```

### Run the Examples

First, source your workspace to make the new executables available:

```bash
source install/setup.bash
```

Then, open three separate terminals. In each, source the workspace.

**Terminal 1 (Service Server):**
```bash
ros2 run chapter1_pkg service_server_node
```

**Terminal 2 (Publisher & Subscriber):**
```bash
ros2 run chapter1_pkg publisher_node
ros2 run chapter1_pkg subscriber_node
```
You should see messages being published and received.

**Terminal 3 (Service Client):**
```bash
ros2 run chapter1_pkg service_client_node
```
You should see the client sending a request and the server responding.

## Conclusion

In this chapter, you've learned the fundamental communication mechanisms of ROS 2: Nodes, Topics, and Services. You've implemented simple Python examples using `rclpy` to demonstrate these concepts, laying a crucial groundwork for building more complex robot behaviors. In the next chapter, we'll dive deeper into bridging Python AI agents with ROS 2 controllers.
