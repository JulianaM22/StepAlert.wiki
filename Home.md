# Welcome to the **StepAlert** wiki!
A safety package to attach to older vehicles lacking backup sensors and similar features to improve the safety of drivers as well as pedestrians. 

**ECE 196 FA23**: Presented by Leo Naab, Theresa Pia Tovey, and Juliana Miller collectively known as W.I.P.

## Project Description
Our goal was to create something that could lower the chance of personal vehicle accidents with pedestrians. While our solution is not yet commercializable, we explored novel ways of integrating LiDAR sensors and alert systems to warn both pedestrians and the driver in the event of an imminent collision.

## [Meet our team](wiki/Meet-the-Team)

![Our team](images/TeamPhoto196.jpg)

## Project Schematics

Our system in its current form consists of two main parts. The first is stuck to the bumper of the car that has a LiDAR distance sensor, a buzzer, and an ESP32 for BLE 
communication. The second is a small buzzer board, also based on the ESP32, which sits inside the car next to the driver. 

When the LiDAR data shows that the vehicle is rapidly approaching an object, both the buzzer outside and the buzzer inside the car will chime to alert
both the pedestrian and the driver of an imminent collision. Currently, this is achieved by sending the LiDAR data over BLE to the inside buzzer
board so each board can come to their own conclusion on when to buzz. Currently, the logic is equivalent so the buzzers will always chime at the same time.

![Flowchart of operation](images/196schematic.png)

## Prototype

This is a view of the circuitry inside the LiDAR box. This is the box that would be attached to the outside of the vehicle.

<img src="images/196_outside_innards.jpg" width="400">



And here we can see the box with the enclosure:

<img src="images/196_outside_box.jpg" width="400">


Here is an example of the data we are able to get out of our LiDAR. This data is particularly clean due to a median filter on the LiDAR output.

<img src="images/196LidarData.png" width="800">

And this is our first prototype for the solar charging pcb. It was non-functional and not used in the project, but it has since been redesigned

<img src="images/solar_pcb.jpg" width="400">

## [Video Demonstration](https://drive.google.com/file/d/1hjFN32h_YUy01jUwbOk6PjRLoBPxr-s7/view?usp=sharing)


This is a video demo of our product and why we came up with it:

<a href="https://drive.google.com/file/d/1hjFN32h_YUy01jUwbOk6PjRLoBPxr-s7/view?usp=sharing">
  <img src="images/196video.png" alt="Video demo" width=600>
</a>

## Presentation Slide Deck

This is a link to our presentation. This presentation was shown to the ECE 196 team in Fall 2023.

<a href="https://www.canva.com/design/DAFxtxS48nc/q4FCk90Yv6129pW--Qa7zw/edit?utm_content=DAFxtxS48nc&utm_campaign=designshare&utm_medium=link2&utm_source=sharebutton">
  <img src="images/196presentation.png" alt="Presentation" width=600>
</a>

## Tutorial

Here we have a tutorial on how to set up some basic BLE functionality using an ESP32. It was pretty helpful for our understanding of how to use BLE in out project.
The tutorial walks the reader through reading values from a potentiometer circuit over BLE to the nrfConnect app on a smartphone.


<a href="https://drive.google.com/drive/u/1/folders/13dY4U6OZIqwvFA1B2M4hau--NfzvjRhT">
  <img src="images/196tutorial.png" alt="Presentation" width=600>
</a>

## Resources

One of the useful resources we had in this project was the Garmin LiDARLite manual. Because our project revolved around this sensor, reading through the 
requirements and setup rules were super helpful.    
https://static.garmin.com/pumac/LIDAR-Lite%20LED%20v4%20Instructions_EN-US.pdf

Another resource that was really helpful was this BLE tutorial created by one of the ECE 196 IAs, Adin Ackerman. THe tutorial walks through a BLE project
involving a lamp, but most all of the steps were convertible to our own tutorial, and it is how we learned to do BLE in the first place.    
https://github.com/AdinAck/EnVision-Tutorial-Lamp/wiki/Firmware#bluetooth

Another was the Arduino BLE webpage, which explained BLE protocol well, and allowed us to understand and explain what our bluetooth code was doing.     
https://www.arduino.cc/reference/en/libraries/arduinoble/

And even though we had significant library incompatibilities with our LiDAR Arduino library, this is the only library where we were able to get 
any functions working:      
https://github.com/sparkfun/SparkFun_LIDARLitev4_Arduino_Library/blob/main/src/LIDARLite_v4LED.cpp

For PCB design, Texas Instruments had really detailed datasheets for their parts, which took most of the unknowns out of designing an effectiv pcb. 
Here is an example:     
https://www.ti.com/lit/ds/symlink/bq29200.pdf?ts=1698688161348&ref_url=https%3A%2F%2Fwww.google.com%2F