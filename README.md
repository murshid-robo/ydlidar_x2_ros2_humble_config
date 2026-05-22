
# YDLidar X2 Configuration for ROS 2 Humble

A working configuration and troubleshooting guide to get the YDLidar X2 running smoothly on ROS 2 Humble without checksum errors, buffer overflows, or silent RViz failures.

## The Problem
Out of the box, running the `ydlidar_ros2_driver` with a budget X2 lidar often results in:
*   The motor failing to spin (Health code -2).
*   The terminal flooding with `[error] Checksum error` and `Real points 41 > fixed points 10`.
*   RViz2 silently failing to display the `/scan` point cloud.

These are not hardware failures. They are caused by the ROS 2 driver attempting to force dynamic, non-intensity data into a rigid memory buffer, and a QoS policy mismatch in RViz.

## The Solution
This repository contains the corrected `ydlidar.yaml` parameters that respect the physical limits of the X2 sensor.

Key parameter changes:
*   `support_motor_dtr: true` (Triggers the physical voltage to wake the motor).
*   `fixed_resolution: false` (Prevents the memory buffer from overflowing and shifting bytes).
*   `intensity: false` (The X2 does not support 16-bit intensity mapping).
*   `frequency: 10.0` (Locks the driver to the X2's natural hardware frequency).

## Usage

1. Clone the official driver into your workspace:
   ```bash
   cd ~/ros2_ws/src
   git clone [https://github.com/YDLIDAR/ydlidar_ros2_driver.git](https://github.com/YDLIDAR/ydlidar_ros2_driver.git)
Replace the default parameter file with the one in this repository:

Bash
cp ydlidar.yaml ~/ros2_ws/src/ydlidar_ros2_driver/params/ydlidar.yaml

3. Build the workspace:
   ```bash
   cd ~/ros2_ws
   colcon build --symlink-install --packages-select ydlidar_ros2_driver
   source install/setup.bash
Launch the driver:

Bash
ros2 launch ydlidar_ros2_driver ydlidar_launch.py


## RViz2 QoS Fix
If you launch RViz2 and cannot see the laser points:
1. Add the `/scan` topic via **By topic** -> **LaserScan**.
2. Expand the LaserScan dropdown and find the **QoS** settings.
3. Change **Reliability** from `Reliable` to `Best Effort`.
