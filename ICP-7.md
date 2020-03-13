## INTRODUCTION:

In this assignment we are going to do the basic experiments like controlling led and controlling temperature and humidity sensor with node red using raspberry pi nodes.

## COMPONENTS NEEDED:

Raspberry pi
Sd card with minimum storage of 8GB
Bread board
Connecting wires
Leds
Temperature and humidity sensors
Pc

## IMPLEMENTATION:

First we need a raspberry pi and its software NOOBS,We know that raspberry pi is a mini cpu and it needs a os to run it, raspbian is the os that runs raspberry pi and we should install raspbian into raspberry pi using a monitor and we can connect it a pc after installing the software into it, now with vnc server we can connect a pc and raspberry pi.the one thing that we should Always remember is we have to format the sd card before using it, after setting up raspberry pi, go to programming in menu and run node red, if node red is not installed into your system, we have to download it and now open the node red in it.

Go to palette in node red and install gpio pins into it,now for led controlling raspberry pi,we have to connect the hardware settings on the bread board and raspberry pi and we should give the same pin configurations to the gpio nodes in node red too.

Now, draw the flow to control it and deploy it,now you can see how this flow works.

Same as connect the temperature sensor and humidity sensor to the raspberry pi and give those pin configurations to the nodes in node red.now draw the flow as shown in the following image and deploy it, you can see the temperature and humidity output graph in node res dashboard.

## OUTPUT AND INPUT IMAGES:
### Led Blink
![Led Blink](https://github.com/vemula1802/IOT-Robotic-Programming/blob/master/ICP%207/Documentation/Screenshots/led_blink.PNG)

### Traffic Signal 
![Traffic Signal](https://github.com/vemula1802/IOT-Robotic-Programming/blob/master/ICP%207/Documentation/Screenshots/traffic_signal.PNG)

### Tweet 
![tweet](https://github.com/vemula1802/IOT-Robotic-Programming/blob/master/ICP%207/Documentation/Screenshots/tweet.PNG)

## LIMITATIONS:

Installing raspbian into raspberry pi is a bit hard because we have to turn on the energy giving pc continuously, if the pc monitor is off then we will be out of connection and raspberry pi stops working,this results in starting the installation from scratch, so we should mind that.

## CONCLUSION:

In this module we learned how to connect node red with raspberry oi and how to do different projects using node red on raspberry pi.

### Team members: Github Links

* Rajashekar Vemula https://github.com/vemula1802/IOT-Robotic-Programming
* Karishma yallanki https://github.com/karishma78/Iot-robotic-programming
* Keesari Shravyala https://github.com/Shravyala/IOT-Robotic-Programming
* sarath krishna https://github.com/sm3mb/IOT-ICP-1