1.	Enable Wi-Fi inside i.MX8 board and connect it with local router.

      •	We can generate Wifi Connection by two methods but first make these common changes mentioned below:

        $ cd Workspace/Tools/
        $ vi adi-enable-wifi.sh 

      •	Open adi-enable-wifi.sh file inside it make following changes: 

      1) comment "sudo reboot" 
      2) above "sudo reboot" line add “sudo systemctl restart wpa_supplicant@wlan0”.

      •	After changes it will look like below:

     ![image](https://github.com/ArrowElectronics/Robotics_AMR/assets/117731413/49000de5-5108-4f67-b87e-75f9105a96eb)

     •	To Apply these changes permanently, make the changes in extlinux.conf.  Write "rw" instead of "ro = init/...." in whole file where you see "ro 
        =init/..." as seen in below image.

      ![image](https://github.com/ArrowElectronics/Robotics_AMR/assets/117731413/5be382cc-100e-4c16-9636-d1095464fbe2)

     • Execute following command:

        $ ./adi-enable-wifi.sh <SSID> <password> 

      For example, ( i.e. ./adi-enable-wifi.sh TP-Link abcd#*999)

     • Your connection breaks after running the above command so reconnect ToF camera.

     ![image](https://github.com/ArrowElectronics/Robotics_AMR/assets/117731413/d0ac9aad-e9d2-4f35-8e2f-73fdb6f65d2f)

     • Run "ip addr" command after connecting and see in wlan0 connection established.
     
     ![image](https://github.com/ArrowElectronics/Robotics_AMR/assets/117731413/72f34cf4-784f-4299-900b-3315f142f621)

     Note: In case of troubleshooting, try “sh adi-enable-wifi.sh <SSID> <password>

   2. If there is not Wi-FI available that one can enable network over ethernet. Connect host machine with ethernet cable and your i.MX8 board will 
      access network from host device.
