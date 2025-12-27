# Research for Book Module 1: ROS 2

This document outlines the key technical decisions made during the planning phase for the ROS 2 book module.

## 1. Docusaurus Structure for Technical Tutorials

-   **Decision**: Use a multi-page chapter structure with Docusaurus's docs plugin. Each of the three chapters will be a separate markdown file. The `_category_.json` file will be used to generate a sidebar for easy navigation between chapters. Admonitions (`:::note`, `:::tip`, `:::warning`) will be used to highlight key information. Code blocks will use syntax highlighting for Python and XML/URDF.
-   **Rationale**: This is the standard, most effective way to structure multi-part documentation in Docusaurus. It provides a clean, navigable user experience that is ideal for a tutorial format.
-   **Alternatives considered**: A single, long-scroll page. This was rejected as it would be overwhelming for students and harder to navigate.

## 2. ROS 2 Communication Patterns for Teaching

-   **Decision**: For introductory examples, the module will use ROS 2 Topics for continuous data streams (e.g., publishing robot joint states) and ROS 2 Services for request/response interactions (e.g., triggering a specific robot behavior).
-   **Rationale**: This clearly delineates the two primary communication patterns in ROS 2. It's a fundamental concept and maps directly to real-world use cases, providing a solid mental model for students. ROS 2 Actions will be noted as a more advanced pattern for long-running tasks but will not be implemented to keep the scope focused.
-   **Alternatives considered**: Using only topics. This was rejected as it fails to teach the important request/response paradigm, which is crucial for building more complex robot behaviors.

## 3. `rclpy` Implementation Patterns

-   **Decision**: Examples will primarily use a class-based structure for creating ROS 2 nodes in Python. Each node will be a Python class inheriting from `rclpy.node.Node`.
-   **Rationale**: This is the standard and most scalable approach in the official ROS 2 documentation and community. It promotes good object-oriented design, makes code more organized and reusable, and is what students will encounter in most real-world ROS 2 packages.
-   **Alternatives considered**: Using simple, function-based nodes. This was rejected because while it might seem simpler initially, it is less scalable and does not teach the standard ROS 2 programming model, which would be a disservice to the student.