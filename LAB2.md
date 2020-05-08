### INTRODUCTION:
In this lab we are going to create a project in which we are going to send a sensor data to MIT app inventor and visualize it and also we are going to connect this system to eleego robot.

### COMPONENTS NEEDED:
* Eleego robot
* Arduino Uno
* any sensor
* MIT app inventor
* LEDs
* Buzzer

### IMPLEMENTATION:
* First thing we have to do is writing a arduino code which will have the sensor connections and robot control and alert system,we have used ultrasonic sensor for this.
* we have connected ultrasonic sensor with the arduino and when we run the code the serial monitor will display the data of the ultrasonic sensor and we are writing this data to ultrasonic sensor using serialWrite syntax of arduino into mit app inventor.
* we have created blocks in the MIT app inventor which will allow the user to select a bluetooth device and connect to it and when the bluetooth is connected we will get a notification that the data transmission has started and when the data transmission is on going, the app will plot a graph of the values that are displaying in the app,this is how we done the visualization of the sensor data.
* later,when the off button is pressed, the data transimission and bluetooth connection will be turned off.
we have also connected this system to eleego robot,when the distance measured is above 300 the robot moves forward and when the distance measured is below 50 the alert system goes off and the robot moves backward,so that the collision can be avoided.
* so,that is how we implemented this system.


You can find the images related to implementation and results can be seen at below URL.

[Images](https://github.com/vemula1802/IOT-Robotic-Programming/tree/master/LAB2/documentation) 

     

### LIMITATIONS:
the limitation that we have faced while doing this,we were planned to connect the arduino to MIT app with the help of wifi module.but we could not do it until the last moment so we carried our project with the help of bluetooth module.

### CONCLUSION:
this lab is so helpful to learn various things in IOT field we are able to learn how to design MIT app to visualize the sensor data and we are able to control the eleego robot car using that data too. Even though we have faced some problems,we were able complete the lab,The main thing is we learned how to visualize it depending on the dynamic data,overall the lab is very helpful

Team members: Github Links

Karishma yallanki https://github.com/karishma78/Iot-robotic-programming

Rajashekar Vemula https://github.com/vemula1802/IOT-Robotic-Programming

Keesari Shravyala https://github.com/Shravyala/IOT-Robotic-Programming

sarath krishna https://github.com/sm3mb/IOT

youtube Link:https://youtu.be/1WZHSHVwZyQ