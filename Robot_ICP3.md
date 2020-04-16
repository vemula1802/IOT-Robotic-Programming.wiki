# ASSEMBLING A ROBOT CAR AND FIRST PROGRAM

This tutorial is about Eleego car robot,which works with eleego UNO and other sensors, so during this tutorial we are going to discuss about putting in eleego robot.

**INTRODUCTION:**

The Elegoo Smart Robot Car boasts a pretty impressive set of features:

4-wheel design
IR Remote Control
Bluetooth Remote Control
Ultrasonic Collision Avoidance
Line Following
Rechargeable LiPo Batteries (a charger is included in the kit)
No soldering or special tools required
Combine that with an excellent set of instructions and some pre written Arduino code and you have a kit that is perfect for Arduino experimenters of all ages and skill levels.

##**CONTENT IN THE BOX**

The following is the first of a three-part article.

Introduction
A rite of passage for most Arduino experimenters is putting together a small robot car.  It’s a great project that will teach you a lot of useful skills while also impressing your friends.

A number of robot car bases are available for just such a project. These inexpensive bases are generally product of acrylic and are available complete with a collection of small DC motors. If you’ve been following the DroneBot Workshop website or YouTube channel then you’ve seen me use some of those before. they're a wonderful way for a seasoned experimenter to place together atiny low robot car with no need to fret about the mechanical parts.

But for a beginner a robot car can still seem to be a frightening project to undertake. While the robot base can make it a small amount simpler you continue to have to manage mounting the parts (which may involve some drilling), wiring everything up (and that would require soldering) and eventually programming your creation to try to to something amazing.


### Elegoo Arduino Smart Robot Car

There is another solution – build a kit.  This has the advantage of having all of the components in one place and, assuming the kit is of reasonable quality, being reasonably assured that your efforts will be rewarded with a working robot car.

In this article, and in the ones that follow it. I’m going to take you through the construction and programming of a high-quality robot car kit. It’s from Elegoo and it’s called the “Elegoo Smart Robot Car Version 3.0”.

Elegoo Smart Robot Car
The Elegoo Smart Robot Car boasts a pretty impressive set of features:

4-wheel design
IR Remote Control
Bluetooth Remote Control
Ultrasonic Collision Avoidance
Line Following
Rechargeable LiPo Batteries (a charger is included in the kit)
No soldering or special tools required
Combine that with an excellent set of instructions and some prewritten Arduino code and you have a kit that is perfect for Arduino experimenters of all ages and skill levels.

Elegoo Smart Robot Car Unboxing
The Elegoo Smart Robot Car kit is packaged in a sturdy reusable orange carrying case, Internally the case has two sections and several compartments used to hold the robot car components. A diagram on the inside lid of the case has an illustration of all the components included in the kit.

Elegoo Smart Robot Car Kit Parts

The contents of the kit are as follows:

Elegoo Arduino Uno R3
Top and bottom Base Plates
DC Motors (4)
Tires (4)
Custom Arduino Shield (includes IR Receiver)
L298N Motor Controller
3-element Line Sensor module
SG90 Servo Motor
HCSR04 Ultrasonic Distance Sensor
Bluetooth Module
18650 LiPo Batteries 
Battery Holder
Battery Charger
Connection Cables (4)
USB cable for Arduino
IR Remote Control
Servo & Ultrasonic Sensor mounting brackets
All hardware required for assembly
Three screwdrivers
Vinal Electrical Tape
Code and manual on CD ROM


 # **IMPLEMENTATION:**

## **Smart Robot Car Assembly**

The kit includes a couple of small Phillips screwdrivers and a 2.5 mm hex key, which are really all the tools you’ll need to build the kit. I added a couple of pairs of pliers to make things a bit easier but they are not completely necessary.

Elegoo has simplified the assembly by packaging the mounting hardware into individual plastic bags, each one labeled clearly with the section that it is intended to be used for.

## **Motor Mounts & Motors to chassis**

The first step is to install the aluminum mounting blocks onto the four DC motors. These are mounted using a couple of long screws that pass through the motors. Make sure to install the blocks on the side of the motors that the connecting cable protrudes from. The blocks themselves can be installed in either direction as the threaded mounting holes used to secure the motors to the chassis are on both sides of the blocks.

After the blocks are mounted on the motors you can attach the motors to the bottom base plate.

Before you work with the base plate you will need to peel off the protective coating from both sides. Make note of the side labeled with an “A”, this is the top side.

The four motors are fastened to the base plate using the blocks you just installed. Pass some screws through the base plate into the threaded holes in the aluminum blocks and tighten them. You’ll want to make sure that the motors are aligned flush with the edge of the base plate before you fasten them permanently.

Keep the base plate handy as it’s used in the next step.

![](https://i2.wp.com/dronebotworkshop.com/wp-content/uploads/2018/11/01-install_motors.jpg?w=768&ssl=1)

## **L298N MOUNT**

The board used in this kit has been modified to have two connectors for each motor output as the motors on each side of the robot car are wired in parallel. The board also has connectors on it for the data and power cables it will need to function.

The board is oriented with the heatsink facing the back of the chassis.

The board mounts onto the bottom base plate using four M3x14 screws and four small spacers. Pass the screws through the mounting holes on the L298N first, followed by the spacers and then pass these through the holes in the base plate.  Finally, use four M3 nuts to secure the screws.

![](https://i1.wp.com/dronebotworkshop.com/wp-content/uploads/2018/11/02-L298N.jpg?w=768&ssl=1)

After you have mounted the L298N you can connect the four motors to their respective connectors. The connectors are keyed so they can’t be installed backwards.

The next component to install on the bottom base plate is the line follow sensor array.  This mounts underneath the chassis using four threaded spacers, four M3x7 screws and four M3 nuts.

## **Installing Line Follow Sensor**

When mounting the line follow sensor array make sure to orient it so that the sensitivity trimpot is facing the front of the robot car.  This will position the connector on the sensor array near the large hole in the chassis which is used to pass a cable through.

![](https://i1.wp.com/dronebotworkshop.com/wp-content/uploads/2018/11/03-line_follow.jpg?w=768&ssl=1)

## **Arduino to top chassis & shield**

It is now time to move on to the top chassis plate. As with the bottom plate it is supplied with a protective covering which must be removed.

Make note of the label on the covering first, it indicates the side that is facing up.  Unlike the bottom plate it is imperative that you get this right or you’ll need to unmount the components and start again, which I’m sure is not what you want to do!

![](https://i0.wp.com/dronebotworkshop.com/wp-content/uploads/2018/11/06-arduino_uno.jpg?w=768&ssl=1)

The first component that we will mount on the top chassis plate is the Arduino Uno. You will use three M3x14 screws and three spacers to mount the Arduino as one of the mounting holes on the Uno is not used. The screws are held in place with three M3 nuts.

![](https://i0.wp.com/dronebotworkshop.com/wp-content/uploads/2018/11/07-arduino_shield.jpg?w=768&ssl=1)

After mounting the Arduino Uno board you will install the custom interface shield onto it. As with any Arduino shield you need to be careful to line up the connection pins.

![](https://i2.wp.com/dronebotworkshop.com/wp-content/uploads/2018/11/08-arduino_shield2.jpg?w=768&ssl=1)

## **Battery compartment**
The battery compartment is the next component to add to our Smart Robot Car. You’ll be using four M3x10 screws to mount the holder. Note that these screws have a Phillips head so you’ll need to use an appropriate screwdriver on them, a couple of small Phillips screwdrivers are included in the kit.

You’ll need to take the top off of the battery compartment to get access to the holes for the screws. And of course it needs to be off so that you can install the batteries!

![](https://i0.wp.com/dronebotworkshop.com/wp-content/uploads/2018/11/09-battery.jpg?w=768&ssl=1)

Align the holder so that it is flush with the edges of the top plate and then insert the screws. These are held in place with four M3 nuts.

After you get the holder mounted and secured install the two 18650 LiPo batteries (these come from the factory already charged, although you may want to top them up with the supplied battery charger). Make sure that you orient the batteries correctly, the battery compartment has an illustration inside it showing the correct direction to install the batteries.

Once you get the batteries into the holder you can close the cover.

The final step with the battery holder is to connect it to the power connection on the shield. Before you do this make certain that the power switch is in the “off” position, as we don’t want to apply power to the shield and Arduino right now.

## **Servo Motor**
The Servo Motor is mounted next. This motor will hold the Ultrasonic sensor assembly.

The servo is mounted onto a separate base plate that you will find in the same package as the holder for the Ultrasonic sensor.  Attach the servo motor to the plate using two small M2x10 screws and secure it with two M2 nuts. Note that the screws are passed from the bottom of the plate.  See the manual for the correct orientation of the motor.

Once the motor is installed on the plate you can mount it to the top chassis plate using three M3x10 screws and M3 nuts.

![](https://i1.wp.com/dronebotworkshop.com/wp-content/uploads/2018/11/10_servo_motor.jpg?w=768&ssl=1)

When you have the servo in place you can pass the servo cable through the hole in the top plate and attach it to the connector on the shield. Make sure you connect it in the right direction, the shield is labeled with the Ground connection which is the brown wire on the SG90 servo.

## **Ultrasonic Sensor**
The next step is to install the Ultrasonic sensor onto its mounting bracket. This is accomplished using four very tiny M1.6×8 screws, note that these screws are Phillips head and require the very tiny screwdriver supplied with the kit.

Once the Ultrasonic sensor is secured to its mounting plate you can place the assembly onto the shaft of the servo motor. You will want to align the assembly so that the sensor is facing forward, it might not be exactly flush with the front of the car as it needs to mesh with the gear on the shaft.

![](https://i0.wp.com/dronebotworkshop.com/wp-content/uploads/2018/11/11-ultrasonic_sensor.jpg?w=768&ssl=1)

After you have the sensor mounted you can use the cable provided to connect it to the shield.  It’s the only 4-conductor cable in the kit so it’s pretty easy to distinguish it, and as with all of the cables it is keyed so that it will only fit one way.

The small screw to hold the bracket to the motor shaft is packaged with the SG90 servo. The package also includes a number of screws and arms that are not used in this kit, keep them for future projects.

## **Cable & wiring**
Our robot care is beginning to take shape!  Now it’s time to wire it up.

Before you start connecting everything up you will want to install the six copper spacers that hold the bottom plate to the top plate. I mounted them onto the bottom plate using six M3x10 screws, six more screws will be used to mount the top plate later.

The cables that come with the kit are all unique so you shouldn’t have any problem figuring out which one is which, but if you do just take a look at the illustrations in the manual for guidance.

Begin with the Line Follower sensor. Connect one end of its interface cable to the sensor board and then pass it through the hole in the base plate. Don’t connect the other end just yet.

Now move on to the L298N motor driver. It requires two cables, a power cable and an interface cable. Again these are unique cables so you’ll be able to determine which ones to use pretty easily.  Once again you’ll leave the other ends unconnected for now.

![](https://i1.wp.com/dronebotworkshop.com/wp-content/uploads/2018/11/12-top_and_bottom.jpg?w=768&ssl=1)

Now take all of the cables you’ve just connected to the base plate components and pass them up through the hole on the top base.

You may now use the six M3x10 screws to fasten the top plate to the six copper spacers.

Finally, hook the cables to their respective connectors on the shield.

## **Bluetooth module**
The installation of the Bluetooth module is very simple. The module has a connector that plugs into a mating socket on the shield. Simply snap it onto this connector and you’re done!

One thing to note is that when it comes time to program the Arduino board you’ll need to remove the Bluetooth module as it shares the same serial data line as the Arduino USB connector.

## **Tires**
The final step in assembling the Elegoo Smart Robot Car is to install the four tires onto the motor shafts. The shafts are keyed to mate with the mounting holes in the tires.

Press the tires onto the motor shafts and then secure them with the long M2x25 screws. These are Phillips screws so you’ll need to use the correct screwdriver.

![](https://i1.wp.com/dronebotworkshop.com/wp-content/uploads/2018/11/13-elegoo_smart_robot_car.jpg?w=768&ssl=1)

The robot car is now assembled!

**DUMPING BASIC CODESZ TO TEST ROBOT:**

after dumping the arduino code into the robot we can see it moving depending on the code,you can see how the robot works for the code we dumped in the video that attached below.

**CONCLUSION:**

The Elegoo Smart Robot Car is a well designed and high-quality kit. The parts all fit together perfectly and the instruction manuals are excellent. I think anyone would find this very easy to assemble.

##OUTPUT
![IMAGE](https://github.com/vemula1802/IOT-Robotic-Programming/blob/master/Robot_ICP3/Screenshots/unnamed.jpg)


![IMAGE 2](https://github.com/vemula1802/IOT-Robotic-Programming/blob/master/Robot_ICP3/Screenshots/image.jpeg)

Team members: Github Links

* Karishma yallanki https://github.com/karishma78/Iot-robotic-programming

* Rajashekar Vemula https://github.com/vemula1802/IOT-Robotic-Programming

* Keesari Shravyala https://github.com/Shravyala/IOT-Robotic-Programming

* sarath krishna https://github.com/sm3mb/IOT


[video link](https://www.youtube.com/watch?v=54xDG7WOPrc)
