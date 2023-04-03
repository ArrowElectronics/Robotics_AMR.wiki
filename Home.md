# VSLAM, Navigation and Sensor fusion using ADI ToF and IMU with Nvidia AGX Orin

![image](https://user-images.githubusercontent.com/117731413/229472154-76bd1fa2-e593-405e-86ef-31deae1db364.png)

# About

This site is meant for robotics developers, who want to perform autonomous mobile robot navigation on their ROS2 enabled robots using the ROS2 packages, [EVAL-ADTF3175D-NXZ Time of Flight sensor](https://wiki.analog.com/resources/eval/user-guides/eval-adtf3175d-nxz#eval-adtf3175d-nxz),[ADIS16470 Wide Dynamic Range, Miniature MEMs IMU] (https://www.analog.com/en/products/adis16470.html) and [NVIDIA Jetson AGX Orin Developer Kit](https://developer.nvidia.com/embedded/learn/jetson-agx-orin-devkit-user-guide/index.html). It contains information on hardware and software requirements, setup instructions for individual components, instructions for interfacing sensors with the AGX Orin kit, and tutorials on robot navigation using [RTAB-Map](http://introlab.github.io/rtabmap/) and [sensor fusion](https://en.wikipedia.org/wiki/Sensor_fusion#:~:text=Sensor%20fusion%20is%20the%20process,these%20sources%20were%20used%20individually).
 
## Introduction

Figure 1 shows a high-level system block diagram of an AMR navigation system based on ToF. The entire software stack is designed with the Robot Operating System (ROS). In our AMR, the AGX Orin kit served as the core processor, on which all the ROS2 Humble nodes through docker ran, and the AMR's motion was controlled. As external sensors, ADTF3175 and ADIS16470 were connected to AGX Orin. The ADTF3175 is equipped with an I.MX8 embedded board that includes sensor, driver and ROS node packages. It is USB-connected to the AGX Orin and publishes all topics in ROS1 format.

 

Figure 1: AMR Navigation system block diagram

Because the system was developed in ROS2, we used the ros1 bridge package inside AGX Orin to port ToF's ROS1 topics to ROS2. Other ROS2 Humble nodes that are used for navigation include the RTAB-Map node, the ROBOT LOCALIZATION node, the NAV2 node, and the IMU Driver node are running inside ROS2 humble docker container as shown in above figure 1.   

In EIC developed AMR, the lower-level motor control and wheel odometry was handled using micro-ROS agent. On Jetson AGX Orin, there was a micro-ROS agent running which communicates with a microcontroller over the serial interface. Furthermore, microcontroller sends the control signal coming from Jetson to the motor driver and gives wheel encoder feedback to Jetson. This setup is applicable to only EIC developed AMR. For any custom AMR the setup for handling lower-level motor control and wheel encoder feedback mechanism might differ. For the detail one can refer blog: https://www.einfochips.com/gtc2023/control-your-robot-using-micro-ros-and-nvidia-jetson-kit/
  
Please note that RTAB-Map takes external odometry as input to utilize its SLAM (Simultaneous Localization and Mapping) algorithm. In EIC developed AMR, we used wheel odometry as an external odometry source. We used sensor fusion to improve the odometry by combining IMU data with wheel odometry using ROBOT_LOCALIZATION (EKF) package.
## Software requirements

There are various software stacks used for the complete use cases. Here is the list of the same:
* [Jetpack v5.0.2 on AGX Orin](https://github.com/ArrowElectronics/Robotics_AMR/wiki/_new#_Setup_for_Nvidia)
* [ROS2 Galactic](https://docs.ros.org/en/galactic/index.html)
* [Nav2 Humble](https://index.ros.org/p/navigation2/#humble)
* [RTABMap Humble](https://github.com/introlab/rtabmap/tree/humble-devel)
* [RTABMap ROS Humble](https://github.com/introlab/rtabmap_ros/tree/humble-devel)
* [Robot_localization Humble](https://index.ros.org/p/robot_localization/)
* [ROS2 Humble docker](https://github.com/ArrowElectronics/Robotics_AMR/wiki/Ros2-humble-docker-setup)
* [ROS2 Galactic docker](https://github.com/ArrowElectronics/Robotics_AMR/wiki/ROS2-Galactic-docker)
* [Ros1_bridge](https://github.com/ArrowElectronics/Robotics_AMR/wiki/_new#_Resources) 

## Hardware requirements
These are the hardware specifications needed to perform AMR navigation.





![image](https://user-images.githubusercontent.com/117731413/229495297-9fa95c0e-a9aa-44a7-a111-f89c8decdbf9.png)
* ADTF3175 Time-of-Flight sensor




![image](https://user-images.githubusercontent.com/117731413/229495342-9887fd1f-8cc3-49f0-a876-9d81d5c2ac72.png)
* Nvidia Jetson AGX Orin dev kit






![image](https://user-images.githubusercontent.com/117731413/229495370-689304fe-5271-4790-b77a-69e677fceadf.png)
* ADIS16470 Inertial measurement unit





![image](https://user-images.githubusercontent.com/117731413/229495399-eea044f5-7a72-4f69-9f02-281ff3179174.png)
* USB-ISS converter for IMU






![image](https://user-images.githubusercontent.com/117731413/229495430-c7ac9ab7-3780-4233-90b4-80548b2a3a28.png)

* USB-CDC cable for IMU

## Table of Contents

[This Section]() contains brief details about the system block diagram, which shows how the various parts are interconnected.
 
One must set up prerequisites for the AGX Orin kit, ADTF3175 module, and ADIS16470 IMU before running the entire navigation pipeline. Information on ROS2 setup and necessary dependent software packages can be found in Section 3.2. To avoid any software dependency errors in the future, we advise carefully following this step. Section 3.3 provides the standard method of flashing an image for the ADTF3175. To connect the inertial measurement unit ADIS16470 via USB on AGX Orin, an additional connection is needed. In section 3.4, the specific setup instructions for ADIS16470 are provided.
 
One must be able to access IR and Depth data coming from ADTF3175 in AGX Orin to follow the instructions in section 4. To make it simple to integrate with ROS2 software stacks, this data will be presented as ROS2 topics.
 
Similarly, by following the instructions in Section 5, ADIS16470 IMU data can be accessed in ROS2 topics.
 
Creating a map of its surroundings is critical for AMR to perform autonomous navigation. In our case, we used the well-known RTAB-Map algorithm to create a map from Time-of-Flight sensor data. The RTAB-Map library is available as ROS2 packages. Follow the instructions in section 6 to determine whether RTAB-Map only works with the ADTF3175 sensor.
 
Sections 7 and 8 both provide a comprehensive tutorial on autonomous navigation performed on EIC developed AMR. This AMR is controlled by AGX Orin, and external sensors ADTF3175 and ADIS16470 were connected.
 
Customers who have their own custom AMR will find a special guide in section 9 on how to integrate their AMR with the system mentioned in this guide. This section also discusses software changes so that this system can be customized to their needs.
