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

The movement of the car is all handled in the `void move(char * data)` function. 

    switch(data[0])