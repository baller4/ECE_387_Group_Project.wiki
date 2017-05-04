# RF Communication

# Ultrasonic data
At the beginning of carCode.ino an Ultrasonic object is made with the parameters of the trig and echo pins. In our example the trig pin is connected to A4 on the Arduino and the echo pin is connected to A5 on the Arduino. While analog pin are being used in our case, the ultrasonic sensor only requires digital pins to work. 

    Ultrasonic Ultrasonic(A4, A5);



    if(Ultrasonic.distanceRead()<50)
    {
      dataToSend[0]=1; 
    }else{
      dataToSend[0]=0;
    }

# Moving the Car

