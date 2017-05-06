Isaac-

Parth- My contribution to this group project was the directional movement of the car. I utilized the MPU-9250 inertial mass unit chip, but more specifically the accelerometer. We encountered a few hurdles in properly interfacing the accelerometer data with the car using the wireless communication, however after viewing [Kris Weiner's](https://github.com/kriswiner/MPU-9250) github and the libraries that he had written, I saw that I could use the accelerometer bias register to normalize the values that we would be sending. 

Ian- I was in charge of RF Communication between the glove and car circuits. First, I learned how to use and implement the nRF2401s. Then I utilized this knowledge to insert the RF functions into our final glove and car codes, as well as troubleshooted any issues related to communication failures.

Tanner- I was in charge of the soft potentiometer and the haptic driver. I set up the code for the glove and set up the glove circuit. We ran into problems with my haptic driver crashing our system while it was in PWM mode, so I had to use the internal trigger mode to access it's preloaded waveforms. The PWM mode provides stronger haptics, but we just wanted to get the system to function correctly. There was also the issue of the vibration motor falling out of place if it was moved too around too much. I ended up just pinching it into the breadboard with cut up wire ends. 

We all contributed to debugging the system. 