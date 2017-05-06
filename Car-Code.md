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
The movement of the car is all handled in the `void move(char * data)` function where data[0] should indicate the speed and data[1] should indicate the direction. This data array comes from the `readData()` function because the movement information is transmitted by the glove controller. In the first switch statement the speed is set to forward (100), backwards (-100), or stoped (0) based off of data[0] as seen below. 

    switch(data[0]){
      case 0:
      speed0=0;
      speed1=0;
      break;        
      case 1:
      speed0=100;
      speed1=100;
      break;
      case -1:
      speed0=-100;
      speed1=-100;
      break;
      default:
      Serial.println("error");
      speed0=0;
      speed1=0;
    }

In the second switch statement the speeds of the motors are adjusted to cause one motor to move slower so that the car turns. A negative number indicates a left turn and therefore a lower speed on the left motor and vice versa for a positive number. A 0 indicates no turn and therefore no change in speed. When a change in speed occurs the farther the number is from 0 the larger the difference in motor speeds and the greater the turn.All of this is determine by data[0] which can be seen below;

    switch(data[1]){
      case -3:
      if(speed1>0){
        speed1-=45;
      }else if(speed1<0){
        speed1+=45;
      }
      break;
      case -2:
      if(speed1>0){
        speed1-=30;
      }else if(speed1<0){
        speed1+=30;
      }
      break;
      case -1:
      if(speed1>0){
        speed1-=15;
      }else if(speed1<0){
        speed1+=15;
      }
      break;
      case 0:
      speed0 = speed0;
      speed1 = speed1;
      break;      
      case 1:
      if(speed0>0){
        speed0-=15;
      }else if(speed0<0){
        speed0+=15;
      }
      break;
      case 2:
      if(speed0>0){
        speed0-=30;
      }else if(speed0<0){
        speed0+=30;
      }
      break;
      case 3:
      if(speed0>0){
        speed0-=45;
      }else if(speed0<0){
        speed0+=45;
      }
      break;
      default:
      Serial.println("error");
      speed0=0;
      speed1=0;
    }

# Modifying the Seeed Motor Shield Library
For the motorshield we modified the Seeed Motor Shield Library which can be found [here](https://github.com/baller4/ECE_387_Group_Project/tree/master/Libraries/SeeedMotorShieldV2-master) in our repository and the original can be downloaded from their website [here](http://wiki.seeed.cc/Motor_Shield_V2.0/). The library needed to be modified because the original code used seeed_pwm file to do pwm by manipulating the registers of the Atmega328p chip but only for pins 9 and 10. Pins 13-9 were needed for the RF transmitter so we bypassed `PWM.setPwm()` in the `speed()` function by using `analogWrite()` for pwm on pins 9 and 10 instead as seen below. The `map()` function is used to scale the the incoming speed from 0-100 to the min and max pwm values 0-255. 

    analogWrite(SPEEDPIN_A,map(_speed,0,100,0,255));

Pins 13, 12, 11 and 8 also needed to be changed because they were also used by the library but they could all be changed without issue through the h file as seen below because they are only used as digital output pins. The commented numbers are what the constants were originally supposed to be set to and represent where the wires need to be connected to on the shield.

    #define MOTORSHIELD_IN1	2 //8
    #define MOTORSHIELD_IN2	3 //11
    #define MOTORSHIELD_IN3	4 //12
    #define MOTORSHIELD_IN4	7 //13
    #define SPEEDPIN_A		5 //9
    #define SPEEDPIN_B		6 //10
