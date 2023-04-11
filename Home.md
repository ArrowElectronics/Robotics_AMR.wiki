# VSLAM, Navigation and Sensor fusion using ADI ToF and IMU with Nvidia AGX Orin

![image](https://user-images.githubusercontent.com/117731413/229472154-76bd1fa2-e593-405e-86ef-31deae1db364.png)

# About

- This site is meant for robotics developers, who want to perform autonomous mobile robot navigation on their ROS2 enabled robots using the ROS2 packages, [EVAL-ADTF3175D-NXZ Time of Flight sensor](https://wiki.analog.com/resources/eval/user-guides/eval-adtf3175d-nxz#eval-adtf3175d-nxz), [ADIS16470 Inertial Measurement Unit](https://www.analog.com/en/products/adis16470.html) and [NVIDIA Jetson AGX Orin Developer Kit](https://developer.nvidia.com/embedded/learn/jetson-agx-orin-devkit-user-guide/index.html).
- It contains information on hardware and software requirements, setup instructions for individual components, instructions for interfacing sensors with the AGX Orin kit, and tutorials on robot navigation using [RTAB-Map](http://introlab.github.io/rtabmap/) and [sensor fusion](https://en.wikipedia.org/wiki/Sensor_fusion#:~:text=Sensor%20fusion%20is%20the%20process,these%20sources%20were%20used%20individually).
 

# Table of Contents

- AMR [Overview system](https://github.com/ArrowElectronics/Robotics_AMR/wiki#overview-system) contains brief details about the system block diagram, which shows how the various parts are interconnected.
 
- One must set up prerequisites for the AGX Orin kit, [EVAL-ADTF3175D-NXZ](https://wiki.analog.com/resources/eval/user-guides/eval-adtf3175d-nxz#eval-adtf3175d-nxz) module, and ADIS16470 IMU before running the entire navigation pipeline. Information on ROS2 setup and necessary dependent software packages can be found in [Software requirements](https://github.com/ArrowElectronics/Robotics_AMR/wiki/Software-and-Hardware-Requirements). 
- To avoid any software dependency errors in the future, we advise carefully following this step. [Setup for ToF](https://github.com/ArrowElectronics/Robotics_AMR/wiki/How-to-Setup-ToF) provides the standard method of flashing an image for the [EVAL-ADTF3175D-NXZ](https://wiki.analog.com/resources/eval/user-guides/eval-adtf3175d-nxz#eval-adtf3175d-nxz). 
- To connect the inertial measurement unit [ADIS16470](https://www.analog.com/en/products/adis16470.html)via USB on AGX Orin, an additional connection is needed. In [Setup for IMU](https://github.com/ArrowElectronics/Robotics_AMR/wiki/How-to-Setup-IMU), the specific setup instructions for ADIS16470 are provided.
 
- One must be able to access IR and Depth data coming from EVAL-ADTF3175D-NXZ in AGX Orin to follow the instructions in [Interfacing Tof With AGX Orin](https://github.com/ArrowElectronics/Robotics_AMR/wiki/Interfacing-TOF-With-AGX-ORIN). To make it simple to integrate with ROS2 software stacks, this data will be presented as ROS2 topics.
 
- Similarly, by following the instructions in [Interfacing Imu with AGX Orin](https://github.com/ArrowElectronics/Robotics_AMR/wiki/Interfacing-IMU-With-AGX-ORIN), ADIS16470 IMU data can be accessed in ROS2 topics.
 
- Creating a map of its surroundings is critical for AMR to perform autonomous navigation. In our case, we used the well-known RTAB-Map algorithm to create a map from Time-of-Flight sensor data. The RTAB-Map library is available as ROS2 packages. Follow the instructions in [Interfacing TOF With RTABMAP](https://github.com/ArrowElectronics/Robotics_AMR/wiki/Interfacing-TOF-With-RTABMAP) to determine whether RTAB-Map only works with the EVAL-ADTF3175D-NXZ sensor.
 
- [Navigation with TOF Tutorial on AMR](https://github.com/ArrowElectronics/Robotics_AMR/wiki/Navigation-With-TOF-Tutorial-On-AMR) and [Sensor Fusion and Navigation with TOF Tutorial on AMR](https://github.com/ArrowElectronics/Robotics_AMR/wiki/Sensor-Fusion-and-Navigation-With-TOF-Tutorial-On-AMR) both provide a comprehensive tutorial on autonomous navigation performed on EIC developed AMR. This AMR is controlled by AGX Orin, and external sensors [EVAL-ADTF3175D-NXZ](https://wiki.analog.com/resources/eval/user-guides/eval-adtf3175d-nxz#eval-adtf3175d-nxz) and [ADIS16470](https://www.analog.com/en/products/adis16470.html) were connected.
 
- Customers who have their own custom AMR will find a special guide in [Working with NON-EIC AMR](https://github.com/ArrowElectronics/Robotics_AMR/wiki/Special-Notes-To-Working-With-NON-EIC-AMR) on how to integrate their AMR with the system mentioned in this guide. This section also discusses software changes so that this system can be customized to their needs.

# Overview System
- [Figure](https://user-images.githubusercontent.com/117731413/230108386-86992628-b12c-486c-9a3b-4ebcebd348f3.png) shows a high-level system block diagram of an AMR navigation system based on ToF. The entire software stack is designed with the Robot Operating System (ROS). In our AMR, the AGX Orin kit served as the core processor, on which all the ROS2 Humble nodes through docker ran, and the AMR's motion was controlled. As external sensors, EVAL-ADTF3175D-NXZ and [ADIS16470](https://www.analog.com/en/products/adis16470.html) were connected to AGX Orin. The [EVAL-ADTF3175D-NXZ](https://wiki.analog.com/resources/eval/user-guides/eval-adtf3175d-nxz#eval-adtf3175d-nxz) is equipped with an I.MX8 embedded board that includes sensor driver and ROS node packages. It is USB-connected to the AGX Orin and publishes all topics in ROS1 format.

![image](https://user-images.githubusercontent.com/117731413/230108386-86992628-b12c-486c-9a3b-4ebcebd348f3.png)
 
[AMR Navigation system block diagram](https://user-images.githubusercontent.com/117731413/230108386-86992628-b12c-486c-9a3b-4ebcebd348f3.png)

- Because the system was developed in ROS2, we used the ros1 bridge package inside AGX Orin to port ToF's ROS1 topics to ROS2. Other ROS2 Humble nodes that are used for navigation include the RTAB-Map node, the ROBOT LOCALIZATION node, the NAV2 node, and the IMU Driver node are running inside ROS2 humble docker container as shown in above [Figure](https://user-images.githubusercontent.com/117731413/230108386-86992628-b12c-486c-9a3b-4ebcebd348f3.png).   

- In EIC developed AMR, the lower-level motor control and wheel odometry was handled using micro-ROS agent. On Jetson AGX Orin, there was a micro-ROS agent running which communicates with a microcontroller over the serial interface. Furthermore, microcontroller sends the control signal coming from Jetson to the motor driver and gives wheel encoder feedback to Jetson. This setup is applicable to only EIC developed AMR. For any custom AMR the setup for handling lower-level motor control and wheel encoder feedback mechanism might differ. For the detail one can refer blog: [click here](https://www.einfochips.com/gtc2023/control-your-robot-using-micro-ros-and-nvidia-jetson-kit/)
  
> Note : RTAB-Map takes external odometry as input to utilize its SLAM (Simultaneous Localization and Mapping) algorithm. In EIC developed AMR, we used wheel odometry as an external odometry source. We used sensor fusion to improve the odometry by combining IMU data with wheel odometry using ROBOT_LOCALIZATION (EKF) package.

# Terms of Use

YOU TAKE ALL SUCH PRODUCTS AND SERVICES “AS-IS” WITHOUT ANY WARRANTY. THERE ARE NO REPRESENTATIONS OR WARRANTIES OF ANY KIND BY SELLER, EXPRESS OR IMPLIED, AS TO THE CONDITION OR PERFORMANCE OF ANY PRODUCTS OR SERVICES, THEIR MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE OR USE, NON-INFRINGEMENT, OR OTHERWISE. SELLER ASSUMES NO RESPONSIBILITY OR LIABILITY FOR SUPPLIERS’ PRODUCT OR SERVICE SPECIFICATIONS OR THE PERFORMANCE OR ADEQUACY OF ANY DESIGN OR SPECIFICATION PROVIDED TO SELLER.

All rights in intellectual property owned or licensed by Seller or Supplier are hereby reserved and deemed restricted or limited. Seller makes no representation or warranty with respect to such rights and will have no liability in connection with them. You agree to comply with all requirements with regard to any intellectual property (including any requirement to enter into a separate license agreement and prohibitions against duplicating, reverse engineering, or disclosing the same). You shall indemnify Seller against and defend and hold it harmless from all liability, cost, or expense arising out of or relating to any (a) breach or alleged breach of these terms and conditions, (b) allegation or claim, including infringement claims, that arise from Your use of Products or services in combination with other products or services, or (c) alleged or actual infringement of any intellectual property rights provided by You to Seller.