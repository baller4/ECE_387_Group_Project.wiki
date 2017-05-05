# Glove and Car Communication

![](https://s-media-cache-ak0.pinimg.com/originals/8a/bc/5f/8abc5f1968d524cca97b788716bf516a.jpg)

Two RF transceivers (one shown above) were used to get the glove and the car to communicate. For this project we used two nRF24LO1 Using seven male to female wires it is not difficult to connect one of these transceivers up to an Arduino Uno.

![](https://github.com/baller4/ECE_387_Group_Project/blob/master/Media/Connections.png?raw=true)

Pins 13, 12, and 11 are used for the Serial Peripheral Interface (SPI) library. Pin 13 is SPI clock (SCK), pin 12 is SPI data out (SDO), and pin 11 is SPI data in (SDI). Pins 10 and 9 are used for chip select in (CSN) and chip enable (CE) respectively. The following code shows how to set up the nRF2401.

`#include <SPI.h>`

`#include <RF24.h> //library used for nRF2401`

`#define CE_PIN  9`

`#define CSN_PIN 10`

`const byte slaveAddress[5] = {'R','x','A','A','A'};`

`const byte masterAddress[5] = {'T','X','a','a','a'};`

`RF24 radio(CE_PIN, CSN_PIN); // Create a Radio`