# Sub system name
SUB SYSTEM 1: Display and Sensing.

# Fabrication Plan
Sr.No|Materials|Quantity
-|-|-
1|Ply wood|40*60(4mm)
2|L-Clamps|8
3|Screws and Nuts|28
4|Paper cups|3
5|Acrylic small strip|15*5(4mm)
6|male to male wires|8
7|male to female wires|8
8|female to female wires|8
9|IR sensors|3
10|LED display|4-digit

Here the body is designed in such a way that 3 sides i.e 2 sides and the back side are made up of wooden planks and the base is made up of foam sheet(5mm).These all sides are connected as shown by M4 nuts n bolts.And the L clamp stand at the base.3 baskets(paper cups) are used in such a way that 2 acts like goal and one as basket. 3 IR sensors are kept in each basket, display is fitted at the front and all these are connected using jumpper wires to bread board and arduino mega.




# Interaction aspect details
-|Display and sensing unit|-
-|-|-
Interaction|Display Unit|Sensing Unit
Data Interaction|YES|YES
Material Interaction|-|YES
Energy Interaction|-|-
Spatial Interaction|YES|YES










# Program

`// this is code for display , when a ball passes through the loop , score increases by 2
#include <Arduino.h>
#include <TM1637Display.h>

// Module connection pins (Digital Pins)
#define CLK 2
#define DIO 3

// The amount of time (in milliseconds) between tests
#define TEST_DELAY   2000


TM1637Display display(CLK, DIO);




int pirPin = 9; //digital 2
int counter = 0;
int state;
int laststate = HIGH;
int i;

void setup(){
Serial.begin(9600);
pinMode(pirPin, INPUT);
}

void loop(){
  display.setBrightness(0x0f);
    uint8_t data[] = { 0x0, 0x0, 0x0, 0x0 };

  
  

  display.setSegments(data);
    int state = digitalRead(pirPin);
       if ( state != laststate) {
                   
       //was motion detected
       counter=counter+1;
       i=counter;
    ;
       Serial.println(counter);
      }
         display.showNumberDec(i);
       
   
    
  laststate = state;
    delay(0);
  }`

  
  

  display.setSegments(data);
    int state = digitalRead(pirPin);
       if ( state != laststate) {
                   
       //was motion detected
       counter=counter+1;
       i=counter;
    ;
       Serial.println(counter);
      }
         display.showNumberDec(i);
       
   delay(99);
    
  laststate = state;
    
     val = analogRead(potpin);            // reads the value of the potentiometer (value between 0 and 1023)
  val = map(val, 0, 1023, 0, 180);     // scale it to use it with the servo (value between 0 and 180)
  myservo.write(val);                  // sets the servo position according to the scaled value
 
  }'





# Built subsystem photo



![](https://user-images.githubusercontent.com/43471963/57362692-fa519c00-719c-11e9-851b-81e895fcba6a.jpeg)










