The glove consists of a gyro, a soft pot, a haptic driver, transceiver, and an lra motor. The glove is used to control the RC car with simple and easy motions. If the car happens to get too close to an object, then the glove will start vibrating to let the user know that it is about o hit something. We will now break down the individual components of the glove.

**Gyro:**
For this project we utilized the Inertial Mass Unit (IMU) from sparkfun, [SparkFun IMU Breakout - MPU-9250](https://www.sparkfun.com/products/13762). 
Initially when using the IMU we were utilizing the raw data values that were generated which had varying values from -20000 to 20000. This was very hard to control, although it allowed us to define a better scale for the thresholds of the turning data that were to be sent to the car. After looking at the library and the documentation provided by the gentlemen that wrote the library for all MPU-9250 9DoF devices, [Kris Weiner](https://github.com/kriswiner/MPU-9250), I found out that I was able to utilize the bias registers to normalize the values to a more stable form. The values ranged from -1 to 1.

The accelerometer was used in order to control the direction movement of the vehicle. The arduino takes in the analog data from the IMU and processes the values in a range from -1 to 1. The directional representation being MAXIMUM LEFT = -1, NO MOVEMENT = 0, MAXIMUM RIGHT = 1. 

The below is just the initialization of the libraries that the IMU utilizes.

```#include <MPU9250.h>
#include <quaternionFilters.h>
#include <Wire.h>
#include <SPI.h>
````
This is a setting up an object for the IMU. 
`MPU9250 myIMU;`

This is the function that I had to find in Kris Weiner's github to calibrate the accelerometer and gyroscope bias registers. the call for this is '.aRes'.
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

**DRV2605L Haptic Driver:**

This driver is great because it has around 100 pre-loaded waveforms, which allows you to drive certain vibration patterns. If you are having problems downloading the libraries, or anything haptics related for that matter, then please check out: https://github.com/tanman8888/Haptic-Feedback-for-Distance-Recognition-ECE-387-Midterm/wiki/SparkFun-Haptic-Motor-Driver---DRV2605L

Below is how you include the haptic driver library:

```#include <Sparkfun_DRV2605L.h>
#include <Wire.h>
#include <Ultrasonic.h>
SFE_HMD_DRV2605L HMD;     //Is needed for the haptic driver's library
````

Below is the code that needs to be in the setup loop:

```  HMD.Mode(0x00); //get out of standby and use internal trigger (using GO command)
  HMD.MotorSelect(0x0A); //This selects the type of motor that you are using. specific to the type of ERM that I used
  HMD.Library(6); //This selects the library that is used for the motor that your using. change to 7 for ERM motors 
  HMD.begin(); // Initiates the chip
````
Below is the code that drives a clicking waveform with an intensity of 100. We didn't want the haptics to mess with the gyro data, therefore we didn't drive it at it's full potential.

```  HMD.Waveform(40,100);
  HMD.go();
````

Below is the code that stops the waveform:

```
HMD.stop();
````
So if there is a signal from the RC car, then the motor will drive with a clicking pattern that is close to a heartbeat. We were unable to use the PWM mode, so we had to use the internal trigger mode. For some reason, when it was in PWM mode, if it was ever triggered, then the system would freeze. There is only one signal that is being transmitted from the car to the glove. The code below illustrates the haptics method that we used to drive the haptics:

```
void haptics(char input) {
boolean haptic = false;
Serial.print("Input: ");
Serial.println(input, DEC);
if(input == 1) {
  haptic = true;
}
else {
  haptic = false;
}

 if(haptic){
  HMD.Waveform(40,100);
  HMD.go();
 }
 else{
  HMD.stop();
 }
 Serial.println(".");
}
````

I've included a link below to illustrate that we were able to get the haptics working correctly on the car, since it is hard to see it working in our video demonstrations:

https://www.youtube.com/watch?v=J5-z-PsiaA4

