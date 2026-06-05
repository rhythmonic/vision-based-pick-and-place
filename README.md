# Vision-Based Pick and Place

## Overview

This project implements a complete vision-guided robotic pick-and-place system using MATLAB and RoboDK.

The system detects colored objects in a camera image, estimates their position and orientation, transforms image coordinates into world coordinates using homography, and commands a robotic manipulator to pick and stack the objects automatically.

The project demonstrates a complete robotics perception-to-action pipeline combining computer vision, coordinate transformations, and robot manipulation.

---

## Features

### Image Acquisition
- Simulated camera using RoboDK
- Real image processing support
- Lighting condition testing

### Object Detection
- Color segmentation
- Blob analysis
- Object classification

### Pose Estimation
- Object center extraction
- Orientation estimation
- Grasp pose generation

### Coordinate Transformation
- Homography-based image-to-world mapping
- Camera calibration points
- Workspace localization

### Robot Manipulation
- UR5e robot simulation
- Autonomous pick-and-place execution
- Multi-object stacking sequence

---

## System Pipeline

Camera Image
↓
Color Segmentation
↓
Blob Detection
↓
Pose Estimation
↓
Homography Transformation
↓
World Coordinates
↓
Pick-and-Place Planning
↓
Robot Execution

---

## Technologies

- MATLAB
- RoboDK
- Machine Vision Toolbox
- Image Processing Toolbox
- Homography
- Computer Vision
- Robotics

---

## Results

The system successfully:

- Detects colored blocks
- Estimates object position
- Computes object orientation
- Converts image coordinates to world coordinates
- Performs autonomous pick-and-place operations
- Stacks objects in a predefined order

---

## Applications

- Industrial Automation
- Robot Vision
- Autonomous Manipulation
- Warehouse Robotics
- Flexible Manufacturing
- Vision-Guided Robotics

