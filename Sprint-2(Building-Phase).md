# Name of the subsystem

Sub system 2 & 3: launching and storage




# Fabrication Plan

Here a Launcher is made by using 2  toy DC motors of 1000's of rpm which is connected to a switch (key) then it is connected to 5V adapter as supply via hull connector.Both the DC motors are filed by using foam sheets(3mm) as shown.And this setup is set on an plate made up of foam of 10cm diameter, which is further connected to servo (9gm) for the rotation of the plate. And the rotation of servo is controlled by the potentiometer. All these connections are given to bread board and aurdino mega through Jummper wires.And in the base region there is a storage unit , which collects the launched balls.




# Interaction Aspect Details

-|Launching and Storage unit|-
-|-|-
Interaction|Launching Unit|Storage Unit
Data Interaction|YES|-
Material Interaction|YES|YES
Energy Interaction|YES|-
Spatial Interaction|YES|YES

# PROGRAM

``#include <Servo.h>

Servo myservo;  // create servo object to control a servo

int potpin = 0;  // analog pin used to connect the potentiometer
int val;    // variable to read the value from the analog pin

void setup() {
  myservo.attach(9);  // attaches the servo on pin 9 to the servo object
}

void loop() {
  val = analogRead(potpin);            // reads the value of the potentiometer (value between 0 and 1023)
  val = map(val, 0, 1023, 0, 180);     // scale it to use it with the servo (value between 0 and 180)
  myservo.write(val);                  // sets the servo position according to the scaled value
  delay(15);                           // waits for the servo to get there
}
``



# Built Subsystem Photo

![](https://user-images.githubusercontent.com/43471963/57362693-fa519c00-719c-11e9-88fe-a12c416014a5.jpeg)


 