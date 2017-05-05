# Glove and Car Communication

![](https://s-media-cache-ak0.pinimg.com/originals/8a/bc/5f/8abc5f1968d524cca97b788716bf516a.jpg)

Two RF transceivers (one shown above) were used to get the glove and the car to communicate. For this project we used two nRF24LO1 Using seven male to female wires it is not difficult to connect one of these transceivers up to an Arduino Uno. NOTE: It is important that the nRF2401 uses 3.3V and not 5V.

![](https://github.com/baller4/ECE_387_Group_Project/blob/master/Media/Connections.png?raw=true)

Pins 13, 12, and 11 are used for the Serial Peripheral Interface (SPI) library. Pin 13 is SPI clock (SCK), pin 12 is SPI data out (SDO), and pin 11 is SPI data in (SDI). Pins 10 and 9 are used for chip select in (CSN) and chip enable (CE) respectively. The following code shows how to set up the nRF2401.

`#include <SPI.h>`

`#include <RF24.h> //library used for nRF2401`

`#define CE_PIN  9`

`#define CSN_PIN 10`

`const byte slaveAddress[5] = {'R','x','A','A','A'};`

`const byte masterAddress[5] = {'T','X','a','a','a'};`

`RF24 radio(CE_PIN, CSN_PIN); // Create a Radio`

Then in the void setup(), the following code was used for communication.

`void setup() {`
    
  `radio.begin();`

  `radio.setDataRate(RF24_250KBPS);`

  `radio.setChannel(108);`

  `radio.setPALevel(RF24_PA_MIN); //optional, but suggested to avoid potential issues`
  
  `radio.openWritingPipe(slaveAddress); //write to the slave address`

  `radio.openReadingPipe(1, masterAddress); //read from the master address`

`}`

A sample loop that sends data then reads from the other transceiver can be seen below, it follows a similar pattern used on the glove code. The code on the other transceiver's arduino would be the same expect send() and readData() would be flipped.

`void loop() {`

  `send(carData[0], carData[1]); //carData is an character array of length 2`

  `delay(200); //delays between should be greater than 50 milliseconds`

  `readData();`

  `delay(200);`

`}`

The send(char a, char b) method above is the same that was used by the glove. The glove sent the desired car speed and car direction to the car's transceiver using this method. The key components of this function's code are defined below.

`void send(char out1, char out2) {`

  `char dataSent[] = {out1, out2};`

  `radio.stopListening();`

  `bool rslt;`

  `rslt = radio.write(&dataSent, sizeof(dataSent));`

  `radio.startListening();`

`}`

The car's send method was only slightly different with the form send(void) it would send a 0 or 1 for Ultrasonic data. The readData() method was used to receive this 0 or 1 from the car signaling if it was close to an object (1) or not (0).

`void readData() {`

  `if (radio.available()) {`

  `radio.read(&dataReceived, sizeof(dataReceived)); //dataReceived's size must match the size of dataSent from the other transceiver`

  `}`

`}`