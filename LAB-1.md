In this lab we are going to do Weather station of Home using IOT.

INTRODUCTION:

Smart home is controlling and monitoring every thing in home automatically with IOT tools and recording Home weather conditions with it. with this IOT system,we are able to measure all the weather conditions and also this system will alarm us when there are certain fatal situations. in this lab we are going to record all the data into thingspeak and we will transfer that data into adafruit dashboard for better visualization.

COMPONENTS REQUIRED:

Bread Board
Arduino
connecting wires
LCD
Bluetooth Module
Temperature sensor
Humidity Sensor
Dust sensor
Barometer sensor
Wifi module
LEDs
Thingspeak Account
Adafruit IO account

IMPLEMENTATION:

First we have to write the sketch for every sensor operation and we should set the limits and when the results cross those limits we have given led blinking operation to notify the user.after writing this sketch, connect the sensor connections as shown in the following images and run the code.we should observe the reading from every sensor and should check if the leds are working when the sensor limits are crossed. after making sure that the values are correct,include thingspeak access in the code,to send the values to thingspeak we need wifi connection.after making sure everything is good,give the api key of thingspeak in arduino sketch,now when the sensor readings are done, the data will be uploaded to thingspeak and with the help of http call we sent the thingspeak data to adafruit.

To send thingspeak data to adafruit io you have to create a key and username in adafruit io, we have to write a python script to send the data from thingspeak to adafruit. in adafruit we have different ways of visulaizing data,you can select one and set different features and can view data. we will show all the output of visulaizing the data in the following output images. we also MIT app to design a android app and control all the sensors and also to notify user about the senosr reading in home through mobile app.

INPUT/OUTPUT IMAGES: 
      ![](https://github.com/vemula1802/IOT-Robotic-Programming/blob/master/Lab%201/documentation/circuit1.jpeg)   
      ![](https://github.com/vemula1802/IOT-Robotic-Programming/blob/master/Lab%201/documentation/circuit2.jpeg)   
      ![](https://github.com/vemula1802/IOT-Robotic-Programming/blob/master/Lab%201/documentation/circuit3.jpeg)   
      ![](https://github.com/vemula1802/IOT-Robotic-Programming/blob/master/Lab%201/documentation/circuit4.jpeg)   
      ![](https://github.com/vemula1802/IOT-Robotic-Programming/blob/master/Lab%201/documentation/circuit5.jpeg)   
      ![](https://github.com/vemula1802/IOT-Robotic-Programming/blob/master/Lab%201/documentation/circuit6.jpeg)   
      ![](https://github.com/vemula1802/IOT-Robotic-Programming/blob/master/Lab%201/documentation/circuit7.jpeg)   
      ![](https://github.com/vemula1802/IOT-Robotic-Programming/blob/master/Lab%201/documentation/circuit8.jpeg)
![](https://github.com/vemula1802/IOT-Robotic-Programming/blob/master/Lab%201/documentation/code%20upload.jpeg)
![](https://github.com/vemula1802/IOT-Robotic-Programming/blob/master/Lab%201/documentation/code.jpeg)

![](https://github.com/vemula1802/IOT-Robotic-Programming/blob/master/Lab%201/documentation/mit1.png)
![](https://github.com/vemula1802/IOT-Robotic-Programming/blob/master/Lab%201/documentation/mit2.png)
![](https://github.com/vemula1802/IOT-Robotic-Programming/blob/master/Lab%201/documentation/mit3.png)
![](https://github.com/vemula1802/IOT-Robotic-Programming/blob/master/Lab%201/documentation/mit4.png)

![](https://github.com/vemula1802/IOT-Robotic-Programming/blob/master/Lab%201/documentation/mit%20output.png)
![](https://github.com/vemula1802/IOT-Robotic-Programming/blob/master/Lab%201/documentation/thinkspeak1.jpeg)
![](https://github.com/vemula1802/IOT-Robotic-Programming/blob/master/Lab%201/documentation/thinkspeak2.jpeg)
![](https://github.com/vemula1802/IOT-Robotic-Programming/blob/master/Lab%201/documentation/thinkspeakapp.jpeg)
![](https://github.com/vemula1802/IOT-Robotic-Programming/blob/master/Lab%201/documentation/dashboard.png)     
     

LIMITATIONS:

we cannot give adafruit live data as we cannot run the python script continuously,to upload more data we should run python continuously or we should create data manually.

CONCLUSION:

With this assignment we learned how to use adafruit dashboard to visulize data and how to design and implement weather station in home using iot applications and cloud platforms and how to control this home weather station with android app.

Team members: Github Links

Rajashekar Vemula https://github.com/vemula1802/IOT-Robotic-Programming
Karishma yallanki https://github.com/karishma78/Iot-robotic-programming
Keesari Shravyala https://github.com/Shravyala/IOT-Robotic-Programming
sarath krishna https://github.com/sm3mb/IOT-ICP-1
youtube link:https://youtu.be/it354cKOT9Q