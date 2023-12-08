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

## Video Demonstration

<iframe src="https://drive.google.com/file/d/1hjFN32h_YUy01jUwbOk6PjRLoBPxr-s7/preview" width="640" height="480" allow="autoplay"></iframe>


Placeholder

## Presentation Slide Deck
Placeholder

## Workshop
placeholder

## Resources
Placeholder
