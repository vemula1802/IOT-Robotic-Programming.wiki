# Android App Development using MIT App Inventor
In ICP-4, we have developed an android app using MIT App Inventor.
## Components/ Hardware Required:
1.	Arduino UNO board
2.	Bluetooth Module (DSD Tech HC-06)
3.	LED
4.	1K ohm Resistor
5.	Light Sensor 
6.	Connecting wires
7.	Breadboard (for circuit connection)
8.	Connector (to connect from Arduino board to PC)
9.	PC installed with Arduino Software
10.	MIT App Inventor (online) for developing app interface
11.	MIT App Inventor installed in Android Mobile

## Circuit Diagram:


In this part of IOT, we are developing an app interface using the MIT App Inventor software and connecting the Android Mobile and Arduino using the Bluetooth module to control the things. Additionally, a sensor is also connected to push notifications to Android mobile.
Below are the steps involved for circuit connection:
### Bluetooth Module Connection with Arduino:
 
1.	Connect Vcc pin of Bluetooth module to Arduino 5V pin
2.	Connect GND pin of Bluetooth module to Arduino GND pin
3.	Connect TXD pin of Bluetooth module to Arduino Rx pin
4.	Connect RXD pin of Bluetooth module to Arduino Tx pin

Also connect one end of LED to 1K ohm resistor and other end to 5V power supply using connecting wires on bread board. The other end of resistor is connected to GND using connecting wires.
### Light Sensor:

 
Light sensor also has 4 pins out of which only 3 pins are used.
1.	VCC of sensor is connected to 3v of Arduino board.
2.	GND is connected to GND pin of Arduino using connecting wires
3.	SIG pin is connected to A0 pin of Arduino board.

Light sensor integrates a photo-resistor (light dependent resistor) to detect the intensity of light. The resistance of photo-resistor decreases when the intensity of light increases. The output signal is analog value, the brighter the light is, the larger the value. This module can be used to build a light controlled switch i.e. switch off lights during daytime and switch on lights during nighttime.

### MIT App Inventor Setup:
Android application interference is created using MIT App Inventor which is a online tool. It provides the necessary modules to create the buttons, labels, text boxes, alignments etc. Using all the features a interface is created showing the Bluetooth, ON and OFF buttons as shown below. MIT app is also installed in android phone.

## Working:
Once the code is dumped into Arduino board, switch on the bluetooth module in android phone and connect to the Arduino Bluetooth DSD Tech HC-06. Once the pairing is done, scan the QR code from the mobile device with the MIT App Inventor (online), It indicates that bluetooth is connected. When pressing the ON button in the mobile, LED turns ON. When pressing the OFF button, LED turns OFF.

## Team Members:
1.	Rajashekar Reddy Vemula
2.	Karishma Yallanki
3.	Keesari Shravyala
4.	Sarath Krishna

## Github Links:
•	Rajashekar Reddy Vemula https://github.com/vemula1802/IOT-Robotic-Programming

•	Karishma Yallanki https://github.com/karishma78/Iot-robotic-programming

•	Keesari Shravyala https://github.com/Shravyala/IOT-Robotic-Programming

•	Sarath Krishna https://github.com/sm3mb/IOT

### Video Link: https://www.youtube.com/watch?v=N4DcMEHOqAU&feature=youtu.be

