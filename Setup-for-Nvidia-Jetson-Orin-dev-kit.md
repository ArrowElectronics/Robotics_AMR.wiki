This section describes steps to bring up AGX Orin kit, how to install ROS2 and its dependencies. 
## Flashing of Jetpack v5.0.2

 1.  To get jetpack 5.0.2, install Nvidia SDK (Software Development Kit) manager in Ubuntu 20.04. You can’t install jetpack 5.0.2 with Ubuntu 18.04 or 
     older version. 

 2.  Download SDK Manager from this link: NVIDIA SDK Manager | NVIDIA Developer 

 3.  Connect board to the host computer (any server/PC with Nvidia SDK manager) with USB-c to USB-a cable. If possible, use the USB-c port on the other 
     side of the power socket. (Not the one above power socket. It is advisable to use that for power supply.) 

 4.  On one side of the Orin, there are three buttons, press middle button and hold it for 3 to 4 seconds then press “power on” button for 3 to 4 
     seconds and then release both. 

 5.  You will see your board on your screen as seen in the image below.  
        
![image](https://user-images.githubusercontent.com/117731413/229496286-1b376877-ce1f-40c9-b1d1-337f18ceefca.png)

 6.  Select your device and jetpack version you want to flash on your board. 

 7.  Select “Developer Tools” and “Developer Tools for Deep Learning” options.

![image](https://user-images.githubusercontent.com/117731413/229497520-ad18a1ba-9a68-449b-ae7c-4f4bcce91718.png)

 8.  For steps 4 and 5 you can also refer to this article. Install Jetson Software with SDK Manager :: NVIDIA SDK Manager Documentation
  
 9.  Once everything is downloaded, in step 3 you will see this kind of image (shown below). For 1., select “manual setup” and for 7., select “runtime” 
     instead of “Pre-Config”. Click Flash. (Do not select Preconfig.)

   
![image](https://user-images.githubusercontent.com/117731413/229497848-e3553650-4c31-49d3-8cf4-6346ef07c89d.png)

 10.  This will flash the OS on the board.  (Do not disconnect the cable from the 3rd step.)

 11.  Reboot your board and complete the OS configuration. Get the IP address. 

 12.  Then you will see the window as shown below. Select “USB” as connection. 

![image](https://user-images.githubusercontent.com/117731413/229498831-9607ea0f-38fd-4b91-b849-a12657f8957d.png)

 13.  Enter your IP address, username, and Password that you entered at the time of OS configuration.  

 14.  Click install and wait for the process to end. 

 15.  Flashing and installation is done. 

![image](https://user-images.githubusercontent.com/117731413/229500378-204fabc4-7d39-45e0-bce5-1dfcd05c83f5.png)

## ROS2 Galactic setup on AGX Orin native OS   	

For the engineers who are operating their AMR remotely takes SSH of the AMR. To visualize all the ROS2 topics, map and navigations process on RVIZ2 (a visualization tool) one need ROS2 system on the AGX Orin’s native OS. As of current date the Jetpack version provides a system with Ubuntu 20.04. For this jetpack version ROS2 galactic has the support to install from Debian. So, we recommend to use ROS2 galactic on AGX Orin only for visualization purposes. Note, that all the SLAM and Navigation algorithms works on a docker with ROS2 humble.

ROS2 galactic installation:[ ClickHere](https://docs.ros.org/en/galactic/Installation/Ubuntu-Install-Debians.html)

### Follow these steps to check ROS2 is installed or not
   Open a terminal and execute

	source /opt/ros/galactic/setup.bash
	ros2 run demo_nodes_cpp talker

   Open another terminal

        source /opt/ros/galactic/setup.bash
        ros2 run demo_nodes_py listener

If you are getting logs as per figure shown below, the installation is done properly.

![image](https://user-images.githubusercontent.com/117731413/229514063-401088dc-757e-49fb-bfc9-c9031d614b75.png)
	
## Steps to work with ROS2 Humble docker
	
There are two ways this ROS2 docker can be used: One way is to directly download pre-built docker image, load the image and start the container. Second way is to build the docker using its Dockerfile step by step. In second way, developer has more flexibility to change the ROS2 packages being build.

### Download and use pre-built image. Note that this is ready to use docker.

Download the given prebuilt docker .tar (zip) file from link: [ros2-humble-jammy-release.tar](https://arrowelectronics.sharepoint.com/:u:/r/sites/Robotics/Shared%20Documents/General/ADI_phase_I/Shared%20with%20ADI/humble/ros2-humble-jammy-release.tar?csf=1&web=1&e=xhr00J)
	 docker load --input ~/ros2-humble-jammy-release.tar
Download the docker folder [Github Link](https://github.com/ArrowElectronics/Robotics_AMR/archive/refs/heads/devel.zip): 
https://github.com/ArrowElectronics/Robotics_AMR/archive/refs/heads/devel.zip
         unzip ~/Robotics_AMR-devel.zip
         ~./Robotics_AMR-devel/docker/humble/run.sh 
(Note: last line indicates current tag) 
         docker images 
(You will be able to see the ros2-humble-jammy docker)
         docker exec -it ros2-humble-jammy bash

You will be inside docker at /home/analog/ directory (it has username: analog and password: analog). All pre-built ROS2 workspaces can be found here by running ls. There will be one folder created in local directory named “adi-dev”. Any additional ros2 package can be installed inside ~/adi-dev.

### Build the docker from Dockerfile

Download the docker folder [Github Link](https://github.com/ArrowElectronics/Robotics_AMR/archive/refs/heads/devel.zip): 
        unzip ~/Robotics_AMR-devel.zip
        cd ~/Robotics_AMR-devel/docker/humble	
        ./build.sh
        ./run.sh
	
After running above command, an image will be built named ros2-humble-jammy. It can be checked by using “docker images” commands in terminal. To start docker container and go inside docker, run

         docker exec -it ros2-humble-jammy bash

You will be inside docker at /home/analog/ directory. All ROS2 packages and workspaces that were built can be found here by running ls. There will be one folder created in local directory named “adi-dev”. Any additional ros2 package can be installed inside ~/adi-dev.

Note: We will encourage user to use pre-built docker to test their application quickly. Build from scratch may require additional steps as per the github code links.

