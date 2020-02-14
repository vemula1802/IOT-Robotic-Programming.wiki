# Weather Station Monitor using Arduino and ThingSpeak

In ICP-3, we have developed a weather station monitor using Arduino and ThingSpeak.

### Components/ Hardware Required:

* Arduino UNO board
* Wi-Fi Module (ESP8266)
* Temperature Sensor (DHT22)
* Barometer Sensor
* Light Sensor
* UV Sensor
* Dust Sensor
* Buzzer
* Connecting wires
* Breadboard (for circuit connection)
* Connector (to connect from Arduino board to PC)
* PC installed with Arduino Software

### Circuit Diagram:

![](https://github.com/vemula1802/IOT-Robotic-Programming/blob/master/ICP3/Documentation/Complete%20circuit.jpeg)

A weather station is a facility, either on land or sea, with instruments and equipment for measuring atmospheric conditions to provide information for weather forecasts and to study the weather and climate. The measurements taken include temperature, atmospheric pressure, humidity, dust, light and ultraviolet rays. All the sensors are connected individually to Arduino to verify the outputs and then all are integrated.

Below are the steps involved for circuit connection:

### LCD connection:

* Connect Vcc pin of LCD to Arduino 5V pin
* Connect GND pin of LCD to Arduino GND pin
* Connect SDA pin of LCD to Arduino A4 pin
* Connect SLC pin of LCD to Arduino A5 pin.
LCD is used to display the pulse readings on the screen.

### Temperature Sensor Connection:
Temperature sensor has 4 pins but only 3 of them are used.

* Pin 1 is connected to 5V of Arduino board.
* Pin 2 (data pin) is connected to 7th pin of Arduino board.
* Pin 4 is connected to the GND pin of Arduino board.
It uses a capacitive humidity sensor and a thermistor to measure the surrounding air and spits out a digital signal on the data pin (no analog input pins needed). It displays the temperature and humidity on the LCD connected.

### Barometer Sensor Connection:

Barometer Sensor has 4 wires which are all connected to Arduino board.

* VCC of sensor is connected to Vcc to Arduino
* GND is connected to GND pin of Arduino using connecting wires.
* SDA is connected to A4 pin of Arduino board
* SCL is connected to A5 pin of Arduino board.
This sensor is cable of displaying temperature, Altitude and Air pressure on LCD.

### Light Sensor Connection:

Light sensor also has 4 pins out of which only 3 pins are used.

* VCC of sensor is connected to 3v of Arduino board.
* GND is connected to GND pin of Arduino using connecting wires
* SIG pin is connected to A0 pin of Arduino board.
Light sensor integrates a photo-resistor (light dependent resistor) to detect the intensity of light. The resistance of photo-resistor decreases when the intensity of light increases. The output signal is analog value, the brighter the light is, the larger the value. This module can be used to build a light controlled switch i.e. switch off lights during daytime and switch on lights during nighttime.

### UV Sensor Connection:



UV sensor also has 4 pins out of which only 3 pins are used.

VCC of sensor is connected to 5v of Arduino board using connecting wires from breadboard.
GND is connected to GND pin of Arduino using connecting wires
SIG pin is connected to A0 pin of Arduino board using connecting wires from breadboard.
UV Sensor is used for detecting the intensity of incident ultraviolet (UV) radiation. The module outputs electrical signal which varies with the UV intensity. High stability, Good sensitivity, Low power consumption.

### Dust Sensor:



For Dust sensor also only 3 pins are used.

* VCC of sensor is connected to 5v of Arduino board using connecting wires from breadboard.
* GND is connected to GND pin of Arduino using connecting wires
* Yellow wired pin is connected to A8 pin of Arduino board using connecting wires from breadboard.
This Dust Sensor gives a good indication of the air quality in an environment by measuring the dust concentration.

### Buzzer Connection: Buzzer is connected to any of the two pins of Arduino for detecting the extreme values of measurements.

### ESP8266_Wifi Module Connection:

* Connect the GND pin of Wi-Fi module to the circuit ground using connecting wires
* Tx pin of Wi-Fi module is connected to 9th pin of Arduino.
* EN and GPIO 3 are together connected to the 3.3 V pin of Arduino using connecting wires from breadboard.
* Rx pin is connected to 10th pin of Arduino board.
The ESP8266 module is used to provide internet connection. This module can be used to create hotspot and connect to Wi-Fi network which can easily fetch data and upload it to the ThingSpeak. It can collect data from internet connect using the IP address and API key. In this project Wi-Fi named “sarath” is used and hotspot is created.

### ThingSpeak Set up:

ThingSpeak is very useful tool for IoT based projects. By using ThingSpeak site, we can monitor our data and control our system over the Internet, using the Channels and webpages provided by ThingSpeak. ThingSpeak ‘Collects’ the data from the sensors, ‘Analyze and visualize’ the data and ‘Acts’ by triggering a reaction.

• Account created with the name Karishma • Created a Public channel in it (IP address used "184.106.153.149") • Named the fields
• The API key and use it in code is “3WCZE71UY6N949X6”

### Using Android App

The above data can also be visualised using any browser. • ThingSpeak app is downloaded from plays tore and installed in android device. • On the app, insert channel ID number and click add. You'll find the ID on your ThingSpeak channel configuration • The current values of each variable will be displayed in a graph.

### Working:

After verifying each individual module or sensor, the outputs are displayed on LCD and serial monitor. Now all the modules are integrated along with Wi-Fi module. Temperature sensor displays the temp and humidity values on the LCD. Barometer sensor displays the altitude, temp, pressure values on LCD. Light sensor displays the high values whenever the light intensity is more. If there is no light the value is shown as zero in the serial monitor. UV sensor displays the radiation intensity on the LCD display. Dust sensor displays the PM level based on the levels or by blowing through it. A Buzzer is connected along with this to indicate the extreme values of measurements with different tones. When Wi-Fi module is connected, all the displayed values are sent to ThingSpeak channel to verify the output values in terms of line graph. The same can be verified using app viewer.

![](https://github.com/vemula1802/IOT-Robotic-Programming/blob/master/ICP3/Documentation/Thingspeak%201.jpeg)

![](https://github.com/vemula1802/IOT-Robotic-Programming/blob/master/ICP3/Documentation/Thingspeak%202.jpeg)

![](https://github.com/vemula1802/IOT-Robotic-Programming/blob/master/ICP3/Documentation/Thingspeak%20App%20viewer.png)




### Team Members:

Rajashekar Reddy Vemula
Karishma Yallanki
Keesari Shravyala
Sarath Krishna
Github Links:

• Rajashekar Reddy Vemula https://github.com/vemula1802/IOT-Robotic-Programming

• Karishma Yallanki https://github.com/karishma78/Iot-robotic-programming

• Keesari Shravyala https://github.com/Shravyala/IOT-Robotic-Programming

• Sarath Krishna https://github.com/sm3mb/IOT

Video Link: https://youtu.be/OvvKLAnyaDw