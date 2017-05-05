**Car:**
The car chassis that we used was the [Sparkfun Magician Chassis](https://www.sparkfun.com/products/retired/12866) which can be seen below.
![Magician Chassis](https://cdn.sparkfun.com//assets/parts/9/7/3/8/12866-01.jpg)

Sadly this product is no longer made an has been replace by the [Shadow Chassis](https://www.sparkfun.com/products/13301)
which does not come with any motors light the Magician Chassis.

**Motor control:**
In order to control the motors  we used the [Seeed Motor Shield V2.0](http://wiki.seeed.cc/Motor_Shield_V2.0/) which is basically just a dual h-bridge based off of the common L298 chip. For our implementation of the motor shield it could easily be replaced by any dual h-bridge. 
![SeeedMotorShield](https://raw.githubusercontent.com/SeeedDocument/Motor_Shield_V2.0/master/image/500px-Motorshield_01.jpg)

**Power:**
For power on the car we are using the 4 AA batery pack that comes with the car chassis, which can be found above, and a 3 AAA battery pack that we found in series to supply enough voltage for the Vin pin of the Arduino and motors.

**Haptic Driver:**

![](https://github.com/baller4/ECE_387_Group_Project/blob/master/Media/haptic%20driver.PNG)

This chip is used to drive an LRA or ERM motor, in order to add simple haptics to a project. This driver in particular, was very nice to work with because it has tons of pre-loaded waveforms. If you would like more information on this driver, then please check out this other repository:

 https://github.com/tanman8888/Haptic-Feedback-for-Distance-Recognition-ECE-387-Midterm/wiki

**LRA Motor:**

![](https://github.com/tanman8888/Haptic-Feedback-for-Distance-Recognition-ECE-387-Midterm/blob/master/Media/VibrationMotor.jpg)

This small motor was great for our project, because it provided phone like vibrations while not getting in the way of the more useful components. You do need to be careful with the wires, because they do break off very easily.

**Ultrasonic Sensor:**

![](https://github.com/tanman8888/Haptic-Feedback-for-Distance-Recognition-ECE-387-Midterm/blob/master/Media/HC-SR04.jpg)

The HC-SR04 ultrasonic sensor is a very simple module that allows the user to detect the distance in front of the sensor. It works very simply by sending out a high frequency signal and if that signal hits an object, then it will bounce back and be read by the sensor. The time it takes for the signal to return is then used to calculate the distance.I chose to use the HC-SR04 because of how easy the libraries are to use. It's very straight forward to use and adds an element of environmental awareness to a project. It runs on 5 V and only requires two input pins on the Arduino. This sensor simply puts out an utrasonic frequency at rapid intervals and if the signal hits an object, then it will bounce back and the time will be recorded. The distance can then be calculate with the formula:

```                                  Distance=(time*speed of light)/2
````
This formula provides the distance in centimeters. The function Ultrasonic.distanceRead() will actually perform this calculation. I have provided a link below for the data sheet, if you are more interested in how it works.

Link: https://github.com/tanman8888/Haptic-Feedback-for-Distance-Recognition-ECE-387-Midterm/blob/master/Documentation/HCSR04%20ultrasonic%20sensor.pdf

The sensor's ranging distance is 2cm-4m. It seems to break down if there is an object very close to the sensor and give either negative values or random values entirely. i tinkered around with methods to try to avoid situations like this, but didn't seem to find anything that would be useful to my specific problem. I first created an algorithm to calculate the average distances over a short period of time, while throwing out negative values because distance shouldn't be negative for this situation. Second, I tried to set the bod rate low enough in hopes that if there were any negative values, that it would simply skip over them. This was the wrong approach entirely. My final solution was to set my bod rate high enough so that there wouldn't be a noticeable vibration output. This worked quite well to cover up the flaws in the ultrasonic sensor's design.

Below is a link to the example code that is provided through the Arduino library.

Link: https://github.com/tanman8888/Haptic-Feedback-for-Distance-Recognition-ECE-387-Midterm/blob/master/Code-Base/HC-SR04-Ultrasonic-Sensor-Example
