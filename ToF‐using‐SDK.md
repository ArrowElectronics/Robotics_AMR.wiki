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
