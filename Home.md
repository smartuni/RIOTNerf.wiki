#RIOTNerf - A distributed lasergun game for multiple players with lots of fun

## The Idea in detail

The fundamental concept is a distributed multiplayer game, consisting of two 
guns and two associated target stations, each running on an IoT.

Originally the Idea was to use actual nerfguns, currently project is running with laserguns, actually providing great 
results.

## Hardware
 The following HW is obligatory, the servo set up may be replaced with a more capable version:  
* Atmel SAM R21 Xplained Pro x4  
  [User guide](http://www.atmel.com/Images/Atmel-42243-SAMR21-Xplained-Pro_User-Guide.pdf)

* Tower PRO 9g micro servo x4  
  [User guide](http://www.micropik.com/PDF/SG90Servo.pdf) 

* ISL29125 RGB light sensor x2  
  [Datasheet](http://www.intersil.com/content/dam/Intersil/documents/isl2/isl29125.pdf)
 
* RBS10134 Laser Diode 5mW mit 650nm x2
  

## Contributors

* Andreas - Communication IoT side
* Jerom   - Server side
* Michael - Server side
* Phillip - IoT development
* Darjush - IoT development
* Martin  - IoT development, HW Setup

## Modules
* [[Home]]
  * [[Game mechanics]]
  * [[IoTs]]
  * [[Server]]