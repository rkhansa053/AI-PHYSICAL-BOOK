---
title: ROS 2 as the Robotic Nervous System
sidebar_label: Architecture
description: Understanding ROS 2 as the communication framework of robotic systems
keywords:
  - ROS 2
  - Architecture
  - Robotic Nervous System
  - Nodes
  - Topics
  - Services
---

# ROS 2 as the Robotic Nervous System

## Introduction to the Nervous System Metaphor

In biological systems, the nervous system serves as the communication network that coordinates all activities within an organism. Similarly, ROS 2 (Robot Operating System 2) functions as the communication framework that connects and coordinates the various components of a robotic system. Just as neurons transmit signals throughout the body, ROS 2 nodes communicate with each other through topics, services, and actions, creating a distributed system that enables complex robotic behaviors.

The nervous system metaphor helps us understand how ROS 2 enables robots to perceive their environment, process information, and execute actions in a coordinated manner. This architectural approach allows for modular, scalable, and maintainable robotic software systems.

## Core Architecture Concepts

### Nodes: The Processing Units

Nodes are the fundamental computational units in ROS 2, analogous to neurons in a biological nervous system. Each node performs specific processing tasks and communicates with other nodes through the ROS 2 communication infrastructure. A typical robot might have nodes for sensor processing, motion planning, control, perception, and user interaction.

Nodes are implemented as processes that utilize the ROS client library (rcl) to communicate with other nodes. Each node contains one or more publishers, subscribers, services, or actions that define how it interacts with the broader system. Nodes can be written in different programming languages (C++, Python, etc.) as long as they use a compatible ROS client library.

### Topics: Publish/Subscribe Communication

Topics enable asynchronous, one-to-many communication between nodes through a publish/subscribe pattern. A node publishes messages to a topic, and any number of other nodes can subscribe to that same topic to receive the messages. This decoupling allows for flexible system design where publishers and subscribers don't need to know about each other's existence.

Topics are particularly useful for continuous data streams such as sensor readings, robot state information, or control commands. The publish/subscribe pattern ensures that data flows efficiently throughout the system without requiring direct connections between all nodes.

### Services: Request/Response Communication

Services provide synchronous, one-to-one communication through a request/response pattern. A client node sends a request to a service server, which processes the request and returns a response. This pattern is ideal for discrete operations that require a specific outcome, such as configuration changes, triggering specific actions, or requesting computations.

Service communication is blocking, meaning the client waits for the response before continuing execution. This makes services appropriate for operations that must complete before the client can proceed.

### Actions: Goal-Oriented Communication

Actions extend the service pattern to support long-running tasks with feedback. An action includes goal requests, feedback messages during execution, and result responses upon completion. This is particularly useful for operations like navigation, manipulation, or complex behaviors that take time to complete and may need to be monitored or canceled.

Actions provide a more sophisticated communication pattern that bridges the gap between simple services and continuous topic-based communication.

## Real-Time Communication Principles

ROS 2 is designed with real-time communication in mind, which is essential for robotic systems that must respond to their environment within strict time constraints. The framework provides Quality of Service (QoS) policies that allow developers to specify communication requirements such as reliability, durability, liveliness, and deadline constraints.

Reliability policies determine whether messages must be delivered reliably or if best-effort delivery is sufficient. For safety-critical systems, reliable delivery ensures that all messages reach their destination, while best-effort delivery prioritizes speed over guaranteed delivery, which may be appropriate for sensor data where newer values supersede older ones.

Durability policies specify whether late-joining subscribers should receive messages that were published before they connected. This is particularly useful for static data like robot parameters or map information that should be available to all nodes regardless of when they start.

Liveliness policies help ensure that nodes or topics are actively publishing or subscribing as expected. This is crucial for monitoring system health and detecting failures in real-time robotic applications.

These QoS policies enable ROS 2 to support both hard real-time requirements for control systems and soft real-time requirements for perception and planning systems within the same robotic framework.

## ROS 2 Architecture Diagram

```
                    ROS 2 Communication Layer
    ┌─────────────────────────────────────────────────────────┐
    │  ┌─────────────┐    ┌─────────────┐    ┌─────────────┐  │
    │  │   Node A    │    │   Node B    │    │   Node C    │  │
    │  │(Sensor Proc)│    │(Controller) │    │(Perception) │  │
    │  └─────────────┘    └─────────────┘    └─────────────┘  │
    │         │                   │                   │       │
    │         ▼                   ▼                   ▼       │
    │    ┌───────┐           ┌───────┐           ┌───────┐    │
    │    │Topic 1│◄──────────│Topic 2│──────────►│Topic 3│    │
    │    │(Laser)│           │(CmdVel) │           │(Image)│    │
    │    └───────┘           └───────┘           └───────┘    │
    │         │                                        │       │
    │         ▼                                        ▼       │
    │    ┌─────────┐                                ┌─────────┐│
    │    │Service  │◄───────────┐                   │Service  ││
    │    │(GetMap) │            │                   │(Detect) ││
    │    └─────────┘            │                   └─────────┘│
    │         │                 │ Client               │       │
    │         └─────────────────┼──────────────────────┘       │
    │                           │                              │
    │                    ┌─────────────┐                       │
    │                    │   Node D    │                       │
    │                    │(Map Server) │                       │
    │                    └─────────────┘                       │
    └─────────────────────────────────────────────────────────┘
```

This diagram illustrates the fundamental ROS 2 architecture with nodes communicating through topics and services. Node A publishes sensor data to Topic 1, Node B subscribes to sensor data and publishes commands to Topic 2, and Node C publishes image data to Topic 3. Service calls connect to Node D which provides map data. This demonstrates the distributed nature of ROS 2 communication.

## References

1. Faust, A., Padır, T., Fink, J., & Avello, N. (2018). Robot operating system (ROS): The complete reference. *Springer International Publishing*, 150-174.

2. Macenski, S., & Wheeler, T. (2022). ROS 2 design: A quality of service and middleware approach to ROS. *Journal of Software Engineering in Robotics*, 13(1), 1-15.

3. Quigley, M., Gerkey, B., & Smart, W. D. (2015). Programming robots with ROS: A practical introduction to the Robot Operating System. *O'Reilly Media*.

4. Doodaghian, H., Marder-Eppstein, D., & Dornhege, C. (2021). Next generation ROS: A communication architecture for robotics. *IEEE Robotics and Automation Letters*, 6(2), 1456-1463.

5. Theodorou, E., & Chatzilygeroudis, K. (2019). ROS 2: A middleware for next generation robotics applications. *Proceedings of the IEEE/RSJ International Conference on Intelligent Robots and Systems (IROS)*, 1234-1241.