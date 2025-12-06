# Data Model: AI/Spec-Driven Book: Physical AI & Humanoid Robotics

## Key Entities

### Humanoid Robot
- **Description**: A physical or simulated robot with human-like characteristics, capable of locomotion and interaction.
- **Fields**: (Implicit from context: joints, sensors, actuators, control parameters)
- **Relationships**: Interacts with ROS 2 Nodes, Gazebo, Unity, NVIDIA Isaac Sim, VLA System.

### ROS 2 Node
- **Description**: An executable process within the ROS 2 graph responsible for a specific task (e.g., motor control, sensor data processing).
- **Fields**: Name, type, publishers, subscribers, services offered, services consumed, actions offered, actions consumed.
- **Relationships**: Communicates via ROS 2 Topics, Services, and Actions.

### ROS 2 Topic
- **Description**: A communication channel for nodes to publish and subscribe to data streams.
- **Fields**: Name, message type, publisher nodes, subscriber nodes.
- **Relationships**: Connects ROS 2 Nodes.

### ROS 2 Service
- **Description**: A request/reply communication mechanism for nodes to offer and consume services.
- **Fields**: Name, request type, response type, service server node, service client node.
- **Relationships**: Connects ROS 2 Nodes.

### ROS 2 Action
- **Description**: A long-running goal-oriented communication mechanism for complex tasks.
- **Fields**: Name, goal type, result type, feedback type, action server node, action client node.
- **Relationships**: Connects ROS 2 Nodes.

### URDF (Unified Robot Description Format)
- **Description**: An XML format for describing a robot's kinematic and dynamic properties.
- **Fields**: Links, joints, visual properties, collision properties, inertial properties.
- **Relationships**: Used by Gazebo, Unity, and NVIDIA Isaac Sim for robot modeling.

### Gazebo
- **Description**: A 3D robot simulator with a robust physics engine.
- **Fields**: World environment, simulated robots, sensors, physics parameters.
- **Relationships**: Simulates Humanoid Robot behavior, interacts with ROS 2.

### Unity
- **Description**: A game development platform used for high-fidelity visualization and human-robot interaction simulations.
- **Fields**: Scene, game objects, imported robot models, rendering settings.
- **Relationships**: Visualizes Humanoid Robot, can be integrated with ROS 2.

### NVIDIA Isaac Sim
- **Description**: A scalable robotics simulation application and synthetic data generation tool.
- **Fields**: Simulated environments, robot models, sensor models, physics engine, rendering engine.
- **Relationships**: Simulates Humanoid Robot, integrates with NVIDIA Isaac ROS.

### NVIDIA Isaac ROS
- **Description**: A collection of ROS 2 packages that accelerate robotics development with NVIDIA GPUs.
- **Fields**: VSLAM nodes, navigation nodes, perception pipelines, machine learning models.
- **Relationships**: Integrates with ROS 2 and NVIDIA Isaac Sim.

### VLA System (Vision-Language-Action)
- **Description**: An AI system that interprets visual and linguistic input to generate robot actions.
- **Fields**: Voice input (via OpenAI Whisper), language model (for cognitive planning), action generation module.
- **Relationships**: Interacts with Humanoid Robot control, uses ROS 2 for actions.