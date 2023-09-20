# Running a ToF using ROS1 binding on i.MX8 board inside ToF

  • If ToF is connected, take ssh login to i.MX8 board from the Jetson device
    
     $ ssh [analog@10.42.0.1](mailto:analog@10.42.0.1) -XC

  • First enable internet on i.MX8 board. Refer section to enable internet. 

  • First step is to Install ROS Noetic Package on i.MX8 board by below steps. 

	$ sudo sh -c 'echo "deb http://packages.ros.org/ros/ubuntu $(lsb_release -sc) main" > /etc/apt/sources.list.d/ros-latest.list'
	$ sudo apt install curl
    $ sudo apt-get install -y gnupg2
	$ curl -s https://raw.githubusercontent.com/ros/rosdistro/master/ros.asc | sudo apt-key add – 

  • Now we finally Install ROS- Noetic package before that first check that your Debain package Index is up to date by command "sudo apt update" then 
    run below command for installation.

	$ sudo apt install ros-noetic-ros-base
	$ sudo apt install libgl1-mesa-dev libglfw3-dev
	$ sudo apt install ros-noetic-rqt-image-view

  • Now Install ROS Bindings inside i.MX8 board by following below steps:

       $ cd
       $ mkdir catkin_ws/src -p
       $ cd catkin_ws/src

  • Inside this src directory run below commands step by step:

	$ git clone https://github.com/analogdevicesinc/tof-ros
	$ cd tof-ros
	$ git checkout 1a9a98c545f6a61bcd3af974c463a21f6de3ba89

  • After cloning the repository in the catkin_ws, run the following command: 

       $ cd catkin_ws
       $ export ROS_HOME=~/.ros/
       $ source /opt/ros/noetic/setup.bash
       $ catkin_make
       $ source devel/setup.bash 

  • In the general ROS2 workspace run the following code, setting up the path towards shared library using below command:
		
	$ export LD_LIBRARY_PATH="$LD_LIBRARY_PATH;/opt/websockets/lib;/usr/local/lib"
	
  • Run this below command in /Workspace/ToF/build

	$ cmake -DUSE_DEPTH_COMPUTE_OPENSOURCE=on -DWITH_NETWORK=OFF ..
	$ sudo make install

  • Open new terminal and run below command

	$ source /opt/ros/noetic/setup.nash
	$ roscore	

  • Open new terminal, copy config files, and run below command using <path> equal to "config/config_crosby_adsd3500_new_modes.json" and <mode> equal 
    to "3"
		
     $ cd catkin_ws 
     $ cp -r src/tof-ros/config/ . 
     $ rosrun aditof_roscpp aditof_camera_node config_file=<path> mode=<mode>		

  • Take a new terminal and run below command.

	$ source /opt/ros/noetic/setup.nash
	$ rqt

  • You will see the following view on rqt

   ![image](https://github.com/ArrowElectronics/Robotics_AMR/assets/117731413/dae4ec4d-f725-4597-a27e-5103f622e901)

