# VSLAM, Navigation and Sensor fusion using ADI ToF and IMU with Nvidia AGX Orin

![image](https://user-images.githubusercontent.com/117731413/229472154-76bd1fa2-e593-405e-86ef-31deae1db364.png)

# About

This site is meant for robotics developers, who want to perform autonomous mobile robot navigation on their ROS2 enabled robots using the ROS2 packages, [EVAL-ADTF3175D-NXZ Time of Flight sensor](https://wiki.analog.com/resources/eval/user-guides/eval-adtf3175d-nxz#eval-adtf3175d-nxz), [ADIS16470 Inertial Measurement Unit](https://www.analog.com/en/products/adis16470.html) and [NVIDIA Jetson AGX Orin Developer Kit](https://developer.nvidia.com/embedded/learn/jetson-agx-orin-devkit-user-guide/index.html). It contains information on hardware and software requirements, setup instructions for individual components, instructions for interfacing sensors with the AGX Orin kit, and tutorials on robot navigation using [RTAB-Map](http://introlab.github.io/rtabmap/) and [sensor fusion](https://en.wikipedia.org/wiki/Sensor_fusion#:~:text=Sensor%20fusion%20is%20the%20process,these%20sources%20were%20used%20individually).
 

# Table of Contents

[This Section]() contains brief details about the system block diagram, which shows how the various parts are interconnected.
 
One must set up prerequisites for the AGX Orin kit, ADTF3175 module, and ADIS16470 IMU before running the entire navigation pipeline. Information on ROS2 setup and necessary dependent software packages can be found in [Software requirements](https://github.com/ArrowElectronics/Robotics_AMR/wiki/). To avoid any software dependency errors in the future, we advise carefully following this step. [Setup for ToF](https://github.com/ArrowElectronics/Robotics_AMR/wiki/) provides the standard method of flashing an image for the ADTF3175. To connect the inertial measurement unit ADIS16470 via USB on AGX Orin, an additional connection is needed. In [Setup for IMU](https://github.com/ArrowElectronics/Robotics_AMR/wiki/), the specific setup instructions for ADIS16470 are provided.
 
One must be able to access IR and Depth data coming from ADTF3175 in AGX Orin to follow the instructions in [Interfacing Tof With Jetson Orin Kit](https://github.com/ArrowElectronics/Robotics_AMR/wiki/INTERFACING-IMU-WITH-JETSON-ORIN-KIT). To make it simple to integrate with ROS2 software stacks, this data will be presented as ROS2 topics.
 
Similarly, by following the instructions in [INTERFACING IMU WITH JETSON ORIN KIT](https://github.com/ArrowElectronics/Robotics_AMR/wiki/), ADIS16470 IMU data can be accessed in ROS2 topics.
 
Creating a map of its surroundings is critical for AMR to perform autonomous navigation. In our case, we used the well-known RTAB-Map algorithm to create a map from Time-of-Flight sensor data. The RTAB-Map library is available as ROS2 packages. Follow the instructions in section 6 to determine whether RTAB-Map only works with the ADTF3175 sensor.
 
 [NAVIGATION WITH TOF TUTORIAL ON AMR](https://github.com/ArrowElectronics/Robotics_AMR/wiki/) and [SENSOR FUSION AND NAVIGATION WITH TOF TUTORIAL ON AMR](https://github.com/ArrowElectronics/Robotics_AMR/wiki/) both provide a comprehensive tutorial on autonomous navigation performed on EIC developed AMR. This AMR is controlled by AGX Orin, and external sensors ADTF3175 and ADIS16470 were connected.
 
Customers who have their own custom AMR will find a special guide in [WORKING WITH NON-EIC AMR](https://github.com/ArrowElectronics/Robotics_AMR/wiki/) on how to integrate their AMR with the system mentioned in this guide. This section also discusses software changes so that this system can be customized to their needs.
