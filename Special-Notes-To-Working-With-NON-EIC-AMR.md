# High level changes required to work with Custom AMR

- These suggestions are applicable to ROS2 Humble enabled Custom AMR.
- Tuning the Nav2 stack for an Autonomous Mobile Robot (AMR) requires careful consideration of global planner, local planner and costmap parameters. 
  -  Global planner parameters: The global planner is responsible for planning the AMR’s path from the start position to the goal position.
  - Local planner parameters: The local planner is responsible for navigating the AMR along the planned path while avoiding obstacles in real-time.
  - Costmap parameters: The costmap is a representation of the AMR's environment that is used by the planners to navigate.  
-  Make sure URDF (Unified Robotics Description Format) is updated to include all sensor transforms . To make sure, check all the TF links are visible. 
   in RVIZ2 by running 
    ```
    ros2 run rviz2 rviz2
    ```
- AMR should provide an odometry source. The odometry source can be a wheel odometry, lidar based odometry or visual odometry etc.
- Fix the position of ToF on AMR  
  - Mount the ToF sensor on the front side of the AMR: This will provide a clear and unobstructed view of the environment ahead of the AMR, which is 
   especially important for obstacle detection and avoidance.
  - Position the ToF sensor parallel to the ground surface: The ToF sensor should be mounted in such a way that its roll, pitch, and yaw angles are all 
   zero with respect to the base link. 
  - Maximize the field of view: The ToF sensor should be positioned in a way that maximizes its field of view. This can be achieved by adjusting the 
   mounting angle and height of the sensor.
- Fix the position of IMU
  - Mount the IMU parallel to the ground surface: This means that the IMU should be mounted in such a way that the roll, pitch, and yaw angles are all 
   zero with respect to the base link. This will ensure that the IMU is measuring the correct orientation and motion.
  - Check the linear acceleration in the Z direction: The linear acceleration in the Z direction should be around 9.81m/s2, which is the acceleration due 
   to gravity. If the acceleration is significantly different from this value, it may indicate a problem with the IMU or its mounting.

# How to integrate the system with Custom AMR?

- Inside the docker you can see the following folder structure. All the ros2 packages are distributed in separate workspaces. Source their setup.bash individually while working with specific ros2 package. Note that /adi-dev/ directory will be empty and locally mounted. You can add any extra packages inside ~/adi-dev/ directory.

***

- Folder structure inside docker

![image](https://user-images.githubusercontent.com/117731413/229748145-06d12364-91f5-465d-b19c-255c5a2039d4.png)

***

- List of software/file changes:

  - Tunning of Navigation guide (custom AMR)
   Customer may have different AMR with different size and specifications. We encourage to check the following file and respective parameters for better 
   tuning.

  - A navigation tuning file is placed at:
    > /home/analog/ros2_ws/src/eic_bringup_utils/config/nav2_params_RPP.yaml
 
- Check the following parameters in .yaml file and replaced their value according to custom AMR  

``` 
bt_navigator:
  ros__parameters:
    robot_base_frame: base_footprint
 
local_costmap:
  local_costmap:
    ros__parameters:
      robot_base_frame: base_footprint
      robot_radius: 0.22 
      or
      footprint: "[[0.48, 0.34], [0.48, -0.34], [-0.29, -0.34], [-0.29, 0.34]]"  
 
global_costmap:
  global_costmap:
    ros__parameters:
      robot_base_frame: base_footprint
      use_sim_time: False
      robot_radius: 0.22
      or
      footprint: "[[0.48, 0.34], [0.48, -0.34], [-0.29, -0.34], [-0.29, 0.34]]"
```
> Note: circular robots use “robot_radius” and for rectangular robots use “footprint” in terms of length and width as a tuning parameter.
 
- Odometry source
   - We used /odom topic for wheel odometry and /odometry/filtered for sensor fused odometry.
 
- If any custom AMR has different topics providing odometry change the remapping in the following files:
   - For wheel odometry change in the file /home/analog/ros2_ws/src/eic_bringup_utils/launch/rtabmap_wheelodom_nav2.launch.py
```
            remappings=
            [
                ('scan_cloud', '/cloud'),
            	('odom', '/Custom_odom_topic_name),
            ],
```
- Similar change in the file
    > /home/analog/ros2_ws/src/eic_bringup_utils/launch/rtabmap_sensorfusion_odom.launch.py
 ```
       remappings=
            [
            ('scan_cloud', '/cloud'),
            ('odom', '/custom_fused_odometry_topic),   
            ],
  ```
- For IMU check device name it is attached
   - Check ls /dev/tty. Default USB port set for imu is /dev/ttyACM0. If IMU is attached to ACM1 or any USBX port change in the following file:
 
     > /home/analog/ros2_ws/src/imu_driver/src/adis16470_node_ros2.cpp
    
     ```
     std::string device_ {std::string("/dev/ttyACM0")}; 
     ```
- Change /dev/ttyACM0 to appropriate port id.
