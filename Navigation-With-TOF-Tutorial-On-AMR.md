# Interface connection
- This section provides a complete tutorial guide for performing navigation using ToF on AMR. Here, the examples and test cases are given with respect to EIC developed AMR.

![image](https://user-images.githubusercontent.com/117731413/229708364-c3d9e159-32fe-46ff-b385-92459dc38c11.png)

[**Pipeline to create map and estimate odometry using ToF, RTAB-Map and wheel odometry**](https://user-images.githubusercontent.com/117731413/229708364-c3d9e159-32fe-46ff-b385-92459dc38c11.png)


# Step by Step Instructions

-  Prerequisites:
   - AMR is running with wheel odometry (_/odom_ topic should be present)
   - ToF is running [(**Refer section**)](https://github.com/ArrowElectronics/Robotics_AMR/wiki/Interfacing-TOF-With-RTABMAP)
   - Ros1_bridge is running inside docker
 
-  Start a new ROS2 humble docker container terminal.
```       
         docker exec -it ros2-humble-jammy bash
         cd ~/ros2_ws
         colcon build 
        (Optional if not done)
         source /install/setup.bash
         source ~/rtabmap_ws/install/setup.bash
```

# Test cases and examples

- Start RTAB-Map launch code
```
         ros2 launch eic_bringup_utils rtabmap_wheelodom_nav2.launch.py
```
- After running above commands open rviz2 in a separate terminal outside docker to visualize the topics
```
         source /opt/ros/galactic/bash
         ros2 run rviz2 rviz2 -d ~/Robotics_AMR-devel/eic_bringup_utils/rviz/rtabmap.rviz
```
***

[**Created Map using RTAB-Map and wheel odometry in humble**](https://user-images.githubusercontent.com/117731413/229713259-6828ab87-6fb6-46af-9d48-89e253c5c7f3.png)


![image](https://user-images.githubusercontent.com/117731413/229713259-6828ab87-6fb6-46af-9d48-89e253c5c7f3.png)


***

[**Created Map using RTAB-Map and wheel odometry in galactic**](https://user-images.githubusercontent.com/117731413/229713387-adb24bd4-77c5-41eb-8ed4-48e7d7cdd6ea.png)


![image](https://user-images.githubusercontent.com/117731413/229713387-adb24bd4-77c5-41eb-8ed4-48e7d7cdd6ea.png)

***


[**Given goal with Planned path using RTAB-Map and wheel odometry in humble**](https://user-images.githubusercontent.com/117731413/229713519-5dcabe66-9f74-481b-8092-27b0383d8d22.png)

![image](https://user-images.githubusercontent.com/117731413/229713519-5dcabe66-9f74-481b-8092-27b0383d8d22.png)


***

[**Given goal with Planned path using RTAB-Map and wheel odometry in galactic**](https://user-images.githubusercontent.com/117731413/229713519-5dcabe66-9f74-481b-8092-27b0383d8d22.png)

![image](https://user-images.githubusercontent.com/117731413/229713638-d200f17a-97f9-4d55-a63c-1c16ae0eb38a.png)


> Note: During this experiment, we found that RTABMAP was running more stable on galactic release compared to its humble release for both RTABMAP and 
      RTABMAP_ROS. 

* Refer this [video](https://eic-adi.s3.us-east-2.amazonaws.com/EIC-ADI/Demo+videos/rtab_tof_galactic_wheel_odom.mp4) that shows usecase running in Galactic.

* Refer this [video](https://eic-adi.s3.us-east-2.amazonaws.com/EIC-ADI/Demo+videos/rtab_tof_humble_wheel_odom.mp4) that shows usecase running in Humble.

# Instructions/Conventions/Errors

- If anyone working with the ROS2 Galactic system is necessary, follow the instructions in [Galactic Docker](https://github.com/ArrowElectronics/Robotics_AMR/wiki/Ros2-Galactic-Docker-Setup) and redo all the above procedures in an 
  equivalent way using the ROS2 Galactic Docker.
- In our experiment it was found that RTAB-Map performance was varied in Humble and Galactic. Kindly contact us for more information.

