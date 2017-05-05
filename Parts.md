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

**LRA Motor**

![](https://github.com/tanman8888/Haptic-Feedback-for-Distance-Recognition-ECE-387-Midterm/blob/master/Media/VibrationMotor.jpg)

This small motor was great for our project, because it provided phone like vibrations while not getting in the way of the more useful components. You do need to be careful with the wires, because they do break off very easily.


