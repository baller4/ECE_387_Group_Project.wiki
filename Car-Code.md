# Ultrasonic data
For the ultrasonic sensor we used a library made by Erick Simões and can be found [here](https://github.com/baller4/ECE_387_Group_Project/tree/master/Libraries/Ultrasonic) in our repository and his github can be found [here](https://github.com/ErickSimoes/Ultrasonic).

At the beginning of carCode.ino an Ultrasonic object is made with the parameters of the trig and echo pins. In our example the trig pin is connected to A4 on the Arduino and the echo pin is connected to A5 on the Arduino. While analog pin are being used in our case, the ultrasonic sensor only requires digital pins to work. 

    Ultrasonic Ultrasonic(A4, A5);

The `distanceRead()` method returns the distance in centimeters that the ultrasonic sensor is currently reading. If there is something close to the car (<= 50 centimeters) then we want to send a 1 back to the glove so that it can give haptic feedback to the user otherwise a 0 is sent.

    if(Ultrasonic.distanceRead()<50)
    {
      dataToSend[0]=1; 
    }else{
      dataToSend[0]=0;
    }

# Moving the Car

For the motorshield we modified the Seeed Motor Shield Library which can be found [here](https://github.com/baller4/ECE_387_Group_Project/tree/master/Libraries/SeeedMotorShieldV2-master) in our repository and the original can be downloaded from their website [here](http://wiki.seeed.cc/Motor_Shield_V2.0/). The library needed to be modified because the original code used seeed_pwm file to do pwm by manipulating the registers of the Atmega328p chip but only for pins 9 and 10. Pins 9 and 10 were needed for the RF transmitter so we bypassed seed_pwm by using analogWrite for pwm instead as seen below.

    analogWrite(SPEEDPIN_A,map(0-_speed,0,100,0,255));

The movement of the car is all handled in the `void move(char * data)` function. 

    switch(data[0])