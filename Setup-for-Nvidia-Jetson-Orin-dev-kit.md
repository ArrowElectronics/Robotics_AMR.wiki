# Setup for Nvidia Jetson Orin dev kit 
This section describes steps to bring up AGX Orin kit, how to install ROS2 and its dependencies. 
## Flashing of Jetpack v5.0.2
 1.To get jetpack 5.0.2, install Nvidia SDK (Software Development Kit) manager in Ubuntu 20.04. You can’t install jetpack 5.0.2 with Ubuntu 18.04 or 
    older version. 

 2.Download SDK Manager from this link: NVIDIA SDK Manager | NVIDIA Developer 

 3.Connect board to the host computer (any server/PC with Nvidia SDK manager) with USB-c to USB-a cable. If possible, use the USB-c port on the other 
    side of the power socket. (Not the one above power socket. It is advisable to use that for power supply.) 

 4.On one side of the Orin, there are three buttons, press middle button and hold it for 3 to 4 seconds then press “power on” button for 3 to 4 seconds 
    and then release both. 

 5.You will see your board on your screen as seen in the image below.  
        
![image](https://user-images.githubusercontent.com/117731413/229496286-1b376877-ce1f-40c9-b1d1-337f18ceefca.png)

