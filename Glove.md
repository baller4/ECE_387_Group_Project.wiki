The glove consists of a gyro, a soft pot, a haptic driver, transceiver, and an lra motor. The glove is used to control the RC car with simple and easy motions. If the car happens to get too close to an object, then the glove will start vibrating to let the user know that it is about o hit something. We will now break down the individual components of the glove.

**Gyro:**

The gyro was used in order to control the direction of the car

**Soft potentiometer:**

The softpot was used to control the speed of the car. The resistance of the softpot linearly changes from 100 Ohms to 10,000 Ohms. We were able to read this changing resistance by creating a simple voltage divider. As the resistance changes, we are able to read the changing voltage. We read this voltage with a simple analog read call:

  sensorValue = analogRead(SENSOR_PIN);

This gives us values between 0 and 1016, which allowed us to have three different speed thresholds.
