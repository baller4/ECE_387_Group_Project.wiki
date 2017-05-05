The glove consists of a gyro, a soft pot, a haptic driver, transceiver, and an lra motor. The glove is used to control the RC car with simple and easy motions. If the car happens to get too close to an object, then the glove will start vibrating to let the user know that it is about o hit something. We will now break down the individual components of the glove.

**Gyro:**
For this project we utilized the Inertial Mass Unit (IMU) from sparkfun, [SparkFun IMU Breakout - MPU-9250](https://www.sparkfun.com/products/13762). 
The accelerometer was used in order to control the direction movement of the vehicle. The arduino takes in the analog data from the IMU and processes the values in a range from -1 to 1. The directional representation being MAXIMUM LEFT = -1, NO MOVEMENT = 0, MAXIMUM RIGHT = 1. 

The below is just the initialization of the libraries that the IMU utilizes.

```#include <MPU9250.h>
#include <quaternionFilters.h>
#include <Wire.h>
#include <SPI.h>
````
This is a setting up an object for the IMU. 
`MPU9250 myIMU;`

This is to calibrate the accelerometer and gyroscope bias registers.
` myIMU.calibrateMPU9250(myIMU.gyroBias, myIMU.accelBias);`

The below is reading and processing the movement from the IMU and sending it to the arduino for processing.
```myIMU.readAccelData(myIMU.accelCount);  // Read the x/y/z adc values
   myIMU.getAres();
   myIMU.ay = (float)myIMU.accelCount[1] * myIMU.aRes - myIMU.accelBias[1];
````

The below is the directional movement logic that sets the intensity of movement by registering the tilt angle.
```if(myIMU.ay>-0.200&&myIMU.ay<0.200){
      carDirac=0;
    }
     if(myIMU.ay>=0.200&&myIMU.ay<0.350){
    carDirac=-1;
  }
  else if (myIMU.ay>=0.350&&myIMU.ay<0.550){
    carDirac=-2;
  }
  else if(myIMU.ay>=0.550&&myIMU.ay<0.800){
    carDirac=-3;
  }
  else if(myIMU.ay<=-0.200&&myIMU.ay>-0.350){
     carDirac=1;
  }
  else if(myIMU.ay<=-0.350&&myIMU.ay>-0.550){
     carDirac=2;
  }
  else if (myIMU.ay<=-0.550&&myIMU.ay>=-0.800){
      carDirac=3;
  }
````

**Soft potentiometer:**

The softpot was used to control the speed of the car. The resistance of the softpot linearly changes from 100 Ohms to 10,000 Ohms. We were able to read this changing resistance by creating a simple voltage divider. As the resistance changes, we are able to read the changing voltage. We read this voltage with a simple analog read call:

 ` sensorValue = analogRead(SENSOR_PIN);`

This gives us values between 0 and 1016, which allowed us to have three different thresholds as shown below:

```int sensorValue;
  sensorValue = analogRead(SENSOR_PIN);
  if (sensorValue<=100&&sensorValue>=0){
    carSpeed=0;
  }
  else if(sensorValue>100&&sensorValue<=400){
    carSpeed=-1;
  }
  else {
    carSpeed=1;
  }
````

These three thresholds which determined whether the car should go forwards, backwards, or stand still.

**Haptic Driver:**

