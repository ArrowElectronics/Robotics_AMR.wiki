
![image](https://user-images.githubusercontent.com/117731413/229698307-a2860c56-3cd3-4617-8c9d-8d0b5906ba97.png)

# Interface connection

- Use Type-C to USB connector to connect [EVAL-ADTF3175D-NXZ](https://wiki.analog.com/resources/eval/user-guides/eval-adtf3175d-nxz#eval-adtf3175d-nxz) Time of Flight sensor with AGX Orin kit. Type-C end goes to [EVAL-ADTF3175D-NXZ](https://wiki.analog.com/resources/eval/user-guides/eval-adtf3175d-nxz#eval-adtf3175d-nxz) Time of Flight sensor, and USB goes to AGX Orin kit as shown in image.
- After connection follow the further steps given in [Steps of enable Ros2 topics of TOF](https://github.com/ArrowElectronics/Robotics_AMR/wiki/Interfacing-TOF-With-AGX-ORIN) to enable depth and IR data from Sensor. 

> Note- [Click here](https://github.com/ArrowElectronics/Robotics_AMR/wiki/How-to-setup-ToF) for Setup TOF and AGX ORIN 

# Step by Step Instructions 

1. To start running ToF, login to [EVAL-ADTF3175D-NXZ](https://wiki.analog.com/resources/eval/user-guides/eval-adtf3175d-nxz#eval-adtf3175d-nxz) Time of Flight sensor i.MX8 by running on AGX Orin terminal
```
ssh analog@10.42.0.1
password-analog
roslaunch adi_adtf31xx_sensor adi_adtf31xx_sensor.launch
```

- You will see following logs when ToF starts publishing its data on following topics. Note these topics will be in ROS1 format.

```
/cam1/camera_info
/cam1/depth_image
/cam1/ir_image
```
## Logs when ToF starts publishing data

![image](https://user-images.githubusercontent.com/117731413/229544815-97911337-6b46-46f2-aaca-57f32f064570.png)


2. To enable ToF topics in ROS2 Humble in AGX Orin, a docker container [Humble Docker](https://github.com/ArrowElectronics/Robotics_AMR/wiki/Ros2-Humble-Docker-Setup) is used. Please follow the steps given [Humble Docker](https://github.com/ArrowElectronics/Robotics_AMR/wiki/Ros2-Humble-Docker-Setup) to build a docker container.

3. To go inside docker container, run in a terminal

```
docker exec -it ros2-humble-jammy bash
```
> Note: Every time a new docker terminal is required run the above command in a separate terminal

4. Start ros1_bridge by running following command inside docker /home/analog/.
```
source ros1_utils/ros1_bridge_ws/install/setup.bash 
ros2 run ros1_bridge dynamic_bridge --bridge-all-1to2-topics
```
> Note-Ignore the warning – failed to create 2to1 bridge.
Kindly set environment Variable ROS_MASTER_URI=http://10.42.0.1/11311


- Once it is successful running, all the ToF topics will be visible in ROS2 format. 
- It can be checked outside docker by running ros2 topic list
- If you encounter (ros2: not found):
``` 
source /opt/ros/galactic/setup.bash
```
- after this command ros2 not found kindly first download galactic in the machine by following [Ros2 Galactic](https://github.com/ArrowElectronics/Robotics_AMR/wiki/Setup-of-System-Components).

## ros2 topic list of ToF camera

![image](https://user-images.githubusercontent.com/117731413/229548377-99cef486-2c1b-498f-bc6a-847df14d27fd.png)

5. The data can be visualized by running rqt in Orin terminal, 
		rqt > plugins > Visualization > Image View
  
![image](https://user-images.githubusercontent.com/117731413/229548696-c109f354-836e-4741-8fe9-eece1bb29052.png)

## Visualization of Depth and IR images in RQT

6. Here, the timestamps on ROS2 topics coming from i.MX8 board will be different from AGX Orin ROS2 timestamps. To synchronize the topics run the following script inside docker (refer [Humble Docker](https://github.com/ArrowElectronics/Robotics_AMR/wiki/Ros2-Humble-Docker-Setup) for docker info). First open a new docker terminal. 

```
docker exec -it ros2-humble-jammy bash
python3 scripts/sync_node.py

```
- After running above scripts three new topics will be visible in terminal after doing:

```
ros2 topic list
```

![image](https://user-images.githubusercontent.com/117731413/229549213-0979c223-b2ac-4e00-b18f-d15cae6aa2fe.png)

## ros2 topic list after synchronization

> Note: Data will remain the same, only timestamps will be updated. It can be checked by running:

```
ros2 topic echo <topic_name>
```
# Instructions/Challenges/Errors
- If anyone working with the ROS2 Galactic system is necessary, follow the instructions in [Galactic Docker](https://github.com/ArrowElectronics/Robotics_AMR/wiki/Ros2-Galactic-Docker-Setup) and redo all the above procedures in an equivalent way using the ROS2 Galactic Docker.
- If there is issue in data visualization, please check if the ToF node is running. 
- Sometimes ros1_bridge disconnection happens, if there is any problem, please check ros1_bridge is also running.
- If any node is not running, kindly kill it and re-run the node with the given above commands.
- Please reconnect the TOF's USB cable if you are unable to log in via SSH. 
