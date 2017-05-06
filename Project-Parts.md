## Car

The car chassis that we used was the [Sparkfun Magician Chassis](https://www.sparkfun.com/products/retired/12866) which can be seen below.

![Magician Chassis](https://cdn.sparkfun.com//assets/parts/9/7/3/8/12866-01.jpg)

Sadly this product is no longer made, and has been replace by the [Shadow Chassis](https://www.sparkfun.com/products/13301)
which does not come with any motors unlike the Magician Chassis.


## Motor control

In order to control the motors  we used the [Seeed Motor Shield V2.0](http://wiki.seeed.cc/Motor_Shield_V2.0/) which is basically just a dual h-bridge based off of the common L298 chip. For our implementation of the motor shield it could easily be replaced by any dual h-bridge.

![SeeedMotorShield](https://raw.githubusercontent.com/SeeedDocument/Motor_Shield_V2.0/master/image/500px-Motorshield_01.jpg)


## Power

For power on the car we originally used a 4 AA batery pack that comes with the car chassis, which can be found above, and a 3 AAA battery pack that we found in series to supply roughly 9 volts for the Vin pin of the Arduino and motors on the car but this was messy and the batteries drained quickly. We found that a better source of power was a 9 volt battery, but any 9 volt portable power supply will work.


## RF Communication

For communication we used two nRF2401+ 2.4GHz Wireless RF transceivers. A 10 pack can be bought on amazon for $12 [here.](https://www.amazon.com/Arduino-NRF24L01-2-4GHz-Wireless-Transceiver/dp/B00O9O868G)

![](http://d26lpennugtm8s.cloudfront.net/stores/361/642/products/nrf24l01-nrf24l01-wireless-module-2-4g-wireless-communication-module-upgrade-module2-32738f46958e71ec4814792458299450-480-0.jpg)


## Haptic Driver

![](https://github.com/baller4/ECE_387_Group_Project/blob/master/Media/haptic%20driver.PNG)

This driver can be bought at: 

https://www.sparkfun.com/products/14031?_ga=2.194916260.808284238.1493944850-1109133566.1486931036

This chip is used to drive an LRA or ERM motor, in order to add simple haptics to a project. This driver in particular, was very nice to work with because it has tons of pre-loaded waveforms. If you would like more information on this driver, then please check out this other repository:

https://github.com/tanman8888/Haptic-Feedback-for-Distance-Recognition-ECE-387-Midterm/wiki/SparkFun-Haptic-Motor-Driver---DRV2605L

The data sheet can be found at: https://github.com/tanman8888/Haptic-Feedback-for-Distance-Recognition-ECE-387-Midterm/blob/master/Documentation/drv2605l.pdf


## LRA Motor

![](https://github.com/tanman8888/Haptic-Feedback-for-Distance-Recognition-ECE-387-Midterm/blob/master/Media/VibrationMotor.jpg)

This small motor was great for our project, because it provided phone like vibrations while not getting in the way of the more useful components. You do need to be careful with the wires, because they do break off very easily.


## Ultrasonic Sensor

![](https://github.com/tanman8888/Haptic-Feedback-for-Distance-Recognition-ECE-387-Midterm/blob/master/Media/HC-SR04.jpg)

The HC-SR04 ultrasonic sensor is a very simple module that allows the user to detect the distance in front of the sensor. It works very simply by sending out a high frequency signal and if that signal hits an object, then it will bounce back and be read by the sensor. The time it takes for the signal to return is then used to calculate the distance.I chose to use the HC-SR04 because of how easy the libraries are to use. It's very straight forward to use and adds an element of environmental awareness to a project. It runs on 5 V and only requires two input pins on the Arduino. The distance can then be calculate with the formula:

`Distance=(time*speed of light)/2`


This formula provides the distance in centimeters. The function Ultrasonic.distanceRead() will actually perform this calculation. I have provided a link below for the data sheet, if you are more interested in how it works.

Link: https://github.com/tanman8888/Haptic-Feedback-for-Distance-Recognition-ECE-387-Midterm/blob/master/Documentation/HCSR04%20ultrasonic%20sensor.pdf


## Softpot Membrane Potentiometer - 50MM

![](https://github.com/baller4/ECE_387_Group_Project/blob/master/Media/softpotpic.PNG)

The softpot was used to control the speed of the car. The resistance of the softpot linearly changes from 100 Ohms to 10,000 Ohms. We were able to read this changing resistance by creating a simple voltage divider. This gives us values between 0 and 1016, which allowed us to have different thresholds


## SparkFun IMU Breakout - MPU-9250

![](https://cdn.sparkfun.com//assets/parts/1/1/3/0/6/13762-00a.jpg)

The MPU-9250 is a versatile 9 DoF chip. This chip contains a 3-axis accelerometer, 3-axis gyroscope, and a 3-axis magnetometer. 
[SparkFun IMU Breakout IMU - MPU-9250 Data Sheet](https://cdn.sparkfun.com/assets/learn_tutorials/5/5/0/MPU9250REV1.0.pdf)

