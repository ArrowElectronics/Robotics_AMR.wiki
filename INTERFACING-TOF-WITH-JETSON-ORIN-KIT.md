## Interface connection


* Use Type-C to USB connector to connect ADTF3175 with AGX Orin kit. Type-C end goes to ADTF3175, and USB goes to AGX Orin kit as shown in image.
After connection follow the further steps given in section 4.2 to enable depth and IR data from Sensor. 

## Step by Step Instructions 

1. To start running ToF, login to ADTF3175 i.MX8 by running on AGX Orin terminal
```
ssh analog@10.42.0.1
password-analog
roslaunch adi_adtf31xx_sensor adi_adtf31xx_sensor.launch
```

You will see following logs when ToF starts publishing its data on following topics. Note these topics will be in ROS1 format.

```
/cam1/camera_info
/cam1/depth_image
/cam1/ir_image
```
