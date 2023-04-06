ADIS16470 is a complete inertial system that includes a tri axis gyroscope and a tri axis accelerometer.

![image](https://user-images.githubusercontent.com/117731413/229527708-1476f0ff-2c92-41b0-98cc-40abd12d3786.png)

## ADIS16470 IMU

The output interface supported by ADIS16470 is SPI (Serial Peripheral Interface). To connect ADIS16470 to Orin AGX we must convert SPI to USB. For that we have used a SPI to USB converter: USB-IIS.
USB-IIS is a USB to Serial/I2C/SPI converter, simple, small, and easy to use. You do not need any extra library like libusb or libftdi.
Need to remove Power Link (indicated by red arrow in below image)

![image](https://user-images.githubusercontent.com/117731413/229529339-7d337b50-0d4d-4d25-b27e-a00436c8c533.png)

## Schematic diagram
Very simple schematic is here.J1 is the USB-ISS pin and J3 is the 2mm pin headers on the ADIS16470 breakout board.

![image](https://user-images.githubusercontent.com/117731413/229529483-be3d4f96-4877-431b-bd9b-0eaa549629ad.png)

## Pinout Diagram of USB-IIS and ADIS16470 IMU

J1 Connector of USB-IIS | J3 Connector of ADIS16470
-- | --
Pin Name of J1 | Pin Number of J1 | Pin Number of J3 | Pin Name of J3
GND  | 1 | 9  | GND
CS   | 2 | 3  | CS
MOSI | 3 | 6  | MOSI
SCLK | 4 | 2  | SCLK
MISO | 5 | 4  | MISO
3.3V | 6 | 11 | 3.3V

**Connect both the modules as mentioned in above table.**

![image](https://user-images.githubusercontent.com/117731413/229531405-3c58494c-a9da-4ae2-bc6f-c837efffc65c.png)

**Interfacing between USB-IIS converter and ADIS16470 IMU**

For more information, please follow the link [Adi driver](https://github.com/tork-a/adi_driver)