# Interface connection

- This section provides complete tutorial guide for performing navigation using ToF and sensor fusion on AMR. Here, the examples and test cases are given with respect to EIC developed AMR.

***

![image](https://user-images.githubusercontent.com/117731413/229743990-77ea18a0-f158-46c6-a718-c881c3b9caac.png)

- **Pipeline to create map and estimate odometry using ToF, RTAB-Map and sensor fusion odometry**

***

# Step by Step Instructions 

- To enable sensor fusion:
  - Enable IMU by following steps given in [IMU Interfacing with AGX ORIN](https://github.com/ArrowElectronics/Robotics_AMR/wiki/Interfacing-IMU-With-AGX-ORIN)
  - Make sure wheel odometry data is coming from AMR as a topic /odom   by using command
```
   ros2 topic echo /odom
```
- Start a ROS2 humble docker container 
```
        docker exec -it ros2-humble-jammy bash
        cd ~/ros2_ws
        colcon build  //(Optional if not done)
        source install/setup.bash
```

# Test cases and examples

- To run sensor fusion:
```
        cd ~/ros2_ws
        source install/setup.bash
        ros2 launch eic_adi_sensor_fusion sensor_fusion.launch.py
```

- After running above command, a ros2 topic named ‘_/odometry/filtered_’ will appear by doing
```
        ros2 topic list
```
***

- **ros2 topic list after running sensor fusion node**

![image](https://user-images.githubusercontent.com/117731413/229745176-d1f23738-2d9f-48b1-a6c8-dbfb50fb9f5a.png)

***
- **Content of “/odometry/filtered” topic**

![image](https://user-images.githubusercontent.com/117731413/229745281-d1a1dde1-557b-49da-b659-1d6d1efc31be.png)

***
- Once the sensor fusion is working, start RTAB-Map launch file inside the ROS2 humble docker container.
```
         docker exec -it ros2-humble-jammy bash
         cd ~/ros2_ws/
         colcon build 
         (Optional if not done before)
         source install/setup.bash
         source ~/rtabmap_ws/install/setup.bash
         ros2 launch eic_bringup_utils rtabmap_sensorfusion_odom.launch.py
```
- After running above commands open rviz2 in a separate terminal outside docker to visualize the topics.
```
         ros2 run rviz2 rviz2 -d ~/Robotics_AMR-devel/eic_bringup_utils/rviz/rtabmap.rviz
```
***
- **Map created using Sensor fusion and RTABMAP Humble**

![image](https://user-images.githubusercontent.com/117731413/229745891-246c94b5-4ae3-417c-9027-b95405ab1382.png)


***

- **Map created using Sensor fusion and RTABMAP Galactic**

![image](https://user-images.githubusercontent.com/117731413/229746061-68c64bac-2547-4da1-8a55-595551dd4c0c.png)

***

- **Navigation using sensor fusion and RTABMAP Galactic**

![image](https://user-images.githubusercontent.com/117731413/229746158-7a6f9cd3-f3c3-4fc8-a833-b8b12668e3de.png)

***

> Note: During this experiment, we found that RTABMAP was running more stable on galactic release compared to its humble release for both RTABMAP and RTABMAP_ROS. There were some issues regarding the loop closure from RTABMAP core library. 

* Refer this [video](https://eic-adi.s3.us-east-2.amazonaws.com/EIC-ADI/Demo+videos/rtab_tof_galactic_ekf_odom.mp4) that shows sensor fusion usecase running in Galactic.

* Refer this [video](https://eic-adi.s3.us-east-2.amazonaws.com/EIC-ADI/Demo+videos/rtab_tof_humble_ekf_odom.mp4) that shows sensor fusion usecase running in Humble.

# Instructions/Conventions/Errors

- If anyone working with the ROS2 Galactic system is necessary, follow the instructions in [Galactic Docker](https://github.com/ArrowElectronics/Robotics_AMR/wiki/Ros2-Galactic-Docker-Setup) and redo all the above procedures in an equivalent way using the ROS2 Galactic Docker.
- In our experiment it was found that RTAB-Map performance was varied in Humble and Galactic. Kindly contact us for more information.


