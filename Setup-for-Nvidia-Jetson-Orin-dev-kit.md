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
