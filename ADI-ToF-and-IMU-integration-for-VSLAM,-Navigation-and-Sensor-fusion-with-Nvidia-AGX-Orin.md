# INTRODUCTION

This user guide is meant for robotics developers, who want to perform autonomous mobile robot navigation on their ROS2 enabled robots using the ROS2 packages, the ADTF3175 Time of Flight sensor, the ADIS16470 inertial measurement unit, and the Nvidia Jetson AGX Orin development kit. It contains information on hardware and software requirements, setup instructions for individual components, instructions for connecting sensors to the AGX Orin kit, and two tutorials on robot navigation—one using RTAB-Map and the other utilizing sensor fusion.
 
Brief details about the system block diagram, which shows how the various parts are interconnected, are provided in Section 2.2.
 
One must set up prerequisites for the AGX Orin kit, ADTF3175 module, and ADIS16470 IMU before running the entire navigation pipeline. Information on ROS2 setup and necessary dependent software packages can be found in Section 3.2. To avoid any software dependency errors in the future, we advise carefully following this step. Section 3.3 provides the standard method of flashing an image for the ADTF3175. To connect the inertial measurement unit ADIS16470 via USB on AGX Orin, an additional connection is needed. In section 3.4, the specific setup instructions for ADIS16470 are provided.
 
One must be able to access IR and Depth data coming from ADTF3175 in AGX Orin to follow the instructions in section 4. To make it simple to integrate with ROS2 software stacks, this data will be presented as ROS2 topics.
 
Similarly, by following the instructions in Section 5, ADIS16470 IMU data can be accessed in ROS2 topics.
 
Creating a map of its surroundings is critical for AMR to perform autonomous navigation. In our case, we used the well-known RTAB-Map algorithm to create a map from Time-of-Flight sensor data. The RTAB-Map library is available as ROS2 packages. Follow the instructions in section 6 to determine whether RTAB-Map only works with the ADTF3175 sensor.
 
Sections 7 and 8 both provide a comprehensive tutorial on autonomous navigation performed on EIC developed AMR. This AMR is controlled by AGX Orin, and external sensors ADTF3175 and ADIS16470 were connected.
 
Customers who have their own custom AMR will find a special guide in section 9 on how to integrate their AMR with the system mentioned in this guide. This section also discusses software changes so that this system can be customized to their needs.
