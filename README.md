### ur5_real.launch.py

Launch file for connecting and controlling a physical UR5e robot.

#### Purpose

This launch file initializes all required ROS2 components for operating a real UR5e robotic arm. It starts the robot driver, establishes communication with the robot controller, loads the robot description, and enables motion planning and execution.

#### Main Functions

* Connect to the UR5e controller via Ethernet.
* Start the Universal Robots ROS2 Driver.
* Load the URDF robot model.
* Publish robot state information.
* Enable joint state monitoring.
* Initialize MoveIt2 motion planning.
* Launch supporting nodes required for robot operation.

#### Usage

```bash
ros2 launch UR5e_Control ur5_real.launch.py
```

#### Notes

* Ensure the UR5e robot is powered on.
* Verify that the robot IP address is correctly configured.
* Confirm network connectivity between the PC and the robot controller.
* The Universal Robots ROS2 Driver must be installed and configured before launching.

#### Related Components

* Universal Robots ROS2 Driver
* MoveIt2
* Robot State Publisher
* Joint State Broadcaster
* UR5e Robot Controller
