---
title: Humanoid System Representation with URDF
sidebar_label: URDF Integration
description: Understanding URDF for humanoid robots and how to integrate it with ROS 2 for humanoid control
keywords:
  - URDF
  - ROS 2
  - Humanoid Robots
  - Robot Description
  - Links
  - Joints
  - Kinematics
---

# Humanoid System Representation with URDF

## Introduction to URDF Fundamentals

Unified Robot Description Format (URDF) is an XML-based format used to describe robot models in ROS. It defines the physical and visual properties of a robot, including its links (rigid bodies), joints (connections between links), and other elements such as inertial properties, visual meshes, and collision geometries. URDF is fundamental to robotic simulation, visualization, and control, as it provides a complete description of a robot's structure that can be used by various ROS tools and algorithms.

In the context of humanoid robots, URDF becomes particularly important as these robots have complex kinematic structures with multiple degrees of freedom that must be accurately represented to enable proper simulation, motion planning, and control. A well-structured URDF file allows ROS tools to understand the robot's kinematic chain, which is essential for inverse kinematics, forward kinematics, and dynamic simulations.

URDF files are typically loaded into ROS using the robot_state_publisher node, which reads the URDF and publishes the robot's joint states and transforms to the tf (transform) system. This enables other nodes to understand the spatial relationships between different parts of the robot.

## Links and Joints for Humanoid Robots

In URDF, a robot is composed of links and joints. Links represent rigid bodies with properties such as mass, inertia, visual representation, and collision geometry. Joints define the connections between links and specify the allowable motion between them. For humanoid robots, this structure typically includes links for the torso, head, arms (shoulders, upper arms, forearms, hands), legs (hips, thighs, shins, feet), and appropriate joints to connect them.

Links in URDF can have multiple properties:
- **Visual**: Defines how the link appears in visualization tools
- **Collision**: Defines the collision geometry for physics simulation
- **Inertial**: Defines mass properties for dynamic simulation

Joints in URDF can be of several types:
- **Revolute**: Rotational joint with limited range of motion
- **Continuous**: Rotational joint without limits
- **Prismatic**: Linear sliding joint with limited range
- **Fixed**: No motion between links
- **Floating**: 6 degrees of freedom
- **Planar**: Motion constrained to a plane

For humanoid robots, revolute joints are commonly used for joints like shoulders, elbows, knees, and hips, as they provide the rotational motion needed for limb movement while allowing for realistic joint limits.

## Integration with ROS 2

URDF integrates seamlessly with ROS 2 through several key components. The robot_state_publisher package takes joint state information and the robot description (URDF) to publish the transforms between different parts of the robot to the tf2 system. This allows other ROS 2 nodes to understand the spatial relationship between different parts of the robot at any given time.

The joint_state_publisher package can be used to publish default joint states for a robot, which is useful for visualizing a robot in RViz2 without actual joint state data from hardware. For real robots, joint states typically come from the robot's hardware interface.

URDF models are also used by motion planning frameworks like MoveIt2, which uses the robot description to plan collision-free paths for robot arms and other moving parts. The accurate representation of links and joints in URDF is crucial for these planning algorithms to work correctly.

In simulation environments like Gazebo (now Ignition), URDF files can be directly used or converted to the SDF format to create physics-accurate simulations of humanoid robots. This enables testing of control algorithms and behaviors in a safe, virtual environment before deployment on real hardware.

## Best Practices for Humanoid Modeling

When creating URDF files for humanoid robots, several best practices should be followed to ensure optimal performance and compatibility with ROS 2 tools:

1. **Kinematic Chain Structure**: Ensure the URDF represents a proper kinematic tree with a single base link. While humanoid robots have multiple end effectors (hands, feet), they should all stem from a common base (typically the torso or pelvis).

2. **Joint Limits**: Properly specify joint limits based on the physical capabilities of the real robot. This is crucial for motion planning algorithms to generate feasible trajectories.

3. **Inertial Properties**: Accurately specify mass and inertia properties for each link. This is important for dynamic simulation and control algorithms that consider robot dynamics.

4. **Consistent Naming**: Use consistent and descriptive names for links and joints. This makes it easier to work with the robot in ROS 2 nodes and helps avoid confusion.

5. **Collision vs Visual**: Use simpler geometries for collision models compared to visual models to improve simulation performance while maintaining visual fidelity.

6. **Xacro for Complex Models**: For complex humanoid robots, use Xacro (XML Macros) to simplify the URDF definition and enable parameterization of robot models.

These best practices ensure that humanoid robot models work effectively with ROS 2 tools for simulation, visualization, control, and motion planning.

## URDF Architecture for Humanoid Robots Diagram

```
                    Humanoid Robot URDF Structure
    ┌─────────────────────────────────────────────────────────┐
    │                    ┌─────────────┐                      │
    │                    │   HEAD      │                      │
    │                    │   (Link)    │                      │
    │                    └──────┬──────┘                      │
    │                           │                             │
    │                    ┌──────▼──────┐                      │
    │                    │  NECK Joint │                      │
    │                    └──────┬──────┘                      │
    │                           │                             │
    │                    ┌──────▼──────┐                      │
    │                    │   TORSO     │                      │
    │                    │   (Link)    │                      │
    │                    └─────────────┘                      │
    │              │                        │                 │
    │      ┌───────▼────────┐    ┌──────────▼────────┐       │
    │      │  SHOULDER JOINT │    │  HIP JOINT        │       │
    │      └───────┬────────┘    └─────────┬─────────┘       │
    │              │                       │                 │
    │    ┌─────────▼────────┐    ┌─────────▼────────┐        │
    │    │  UPPER ARM LINK  │    │  THIGH LINK      │        │
    │    └─────────┬────────┘    └─────────┬────────┘        │
    │              │                       │                 │
    │    ┌─────────▼────────┐    ┌─────────▼────────┐        │
    │    │ ELBOW JOINT      │    │  KNEE JOINT      │        │
    │    └─────────┬────────┘    └─────────┬────────┘        │
    │              │                       │                 │
    │    ┌─────────▼────────┐    ┌─────────▼────────┐        │
    │    │ FOREARM LINK     │    │ SHIN LINK        │        │
    │    └─────────┬────────┘    └─────────┬────────┘        │
    │              │                       │                 │
    │    ┌─────────▼────────┐    ┌─────────▼────────┐        │
    │    │ WRIST JOINT      │    │  ANKLE JOINT     │        │
    │    └─────────┬────────┘    └─────────┬────────┘        │
    │              │                       │                 │
    │    ┌─────────▼────────┐    ┌─────────▼────────┐        │
    │    │ HAND LINK        │    │ FOOT LINK        │        │
    │    └──────────────────┘    └──────────────────┘        │
    └─────────────────────────────────────────────────────────┘

This diagram illustrates the hierarchical structure of a humanoid robot URDF model, showing the tree-like kinematic chain from head to torso, with arms and legs branching off with appropriate joints connecting the links.
```

## References

1. Chitta, S., Sucan, I., & Cousins, S. (2012). MoveIt! *IEEE Robotics & Automation Magazine*, 19(1), 16-17.

2. Bohren, J., & Cousins, S. (2010). urdfdom: A unified robot description format interface. *Robot Operating System*, 137-154.

3. Dornhege, C., Akin, H. L., & Aycard, O. (2013). A generic XML-based framework for multi-robot scenarios. *Robotics and Autonomous Systems*, 61(8), 839-849.

4. Siciliano, B., & Khatib, O. (2016). Springer handbook of robotics. *Springer Publishing Company*, 135-160.

5. Featherstone, R. (2008). Rigid body dynamics algorithms. *Springer Science & Business Media*, 45-78.