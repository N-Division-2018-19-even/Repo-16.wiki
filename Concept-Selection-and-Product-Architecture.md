# Weights assigned to prioritized objectives
|Objectives|Weightage|
-|-
| Safety | 8 |
| User friendly | 6 |
| Rugged | 4 |
| Extraordinary ball projection | 5 |



# Pugh Chart
Objectives|Weightage|Design 1|Design 2| Design 3| Design 4|
-|-|-|-|-|-
Safety|8|+|-|Datum|0|
User friendly|6|++|0|Datum|+|
Rugged|4|++|0|Datum|-|
Extraordinary ball projection|5|++|+|Datum|++|
+Score||+38|+5|0|+16|
-Score||0|-8|0|-4|
**TOtal||+38|-3|0|+12|

# Justification of Pugh Chart

DESIGN IDEA NO.|OBJECTIVE|SCORE GIVEN|JUSTIFICATION
-|-|-|-
1|Safety|+8|This design has a gauge support that does not allow the ball to pop out.
1|User friendly|+12|As the launcher already has a fixed angle launching is the only input with lateral movement.
1|Rugged|+8|As this design is compressed comparitively, its more rugged.
1|Extraordinary ball projection|+10|As it works with the principle of torque its more feasible.
2|Safety|-8|It does not have a sideway support and are many chances for the ball to pop out.
2|User friendly|0|As the functions of this design is same of the datum we equalized it.
2|Rugged|0|As the datum and this design have the same conceptual look with corners, we equalized it.
2|Extraordinary ball projection|+5|As this launcher uses electrical impulses to shoot the ball its not that effective.
4|Safety|0|As this design has an inclined fall from the basket, balls if shot simultaneously chances of balls being flown out
4|User friendly|+6|Bringing up the accurate angle for the launcher to launch the ball makes it complicated.
4|Rugged|-4|As it has a sharp cornering and is too large its not that rugged.
4|Extraordinary ball projection|+10|As this launcher uses the principle of air pressure and slider, this can be more easy and feasible.


# Selected Design
With the help of PUGH chart methodisation, Design 1 has been selected scoring +38 with respect to wightages assigned to the objectives. 

![](https://user-images.githubusercontent.com/43471963/53216571-10aa8a00-367b-11e9-8464-9dd7b2a6f4d0.JPG)



# Clustering of sub functions and functions to sub system in glass box/functional tree

![glass box](https://user-images.githubusercontent.com/46952474/53087465-40e41280-352d-11e9-8581-7bb733108c7e.PNG)


# Identified list of subsystems

1.Launching Unit

2.Sensing & Analysing Unit

3.Body & Storage Unit
 

# Functional tree Vs Component hierarchy 

# Function Tree



![functional tree](https://user-images.githubusercontent.com/46952474/53081271-82ba8c00-3520-11e9-928f-1e57abdec877.PNG)

# Component hierarchy
![](https://user-images.githubusercontent.com/43471963/53083749-7f75cf00-3525-11e9-9671-f276e3734639.jpg)



# System interaction details table


**Sub System 3**

-|Sub System 1|Sub System 2|
-|-|-
Data Interaction|Yes|Yes|
Material Interaction|Yes|No|
Spacial Interaction|Yes|No|

Justification:There is interaction between subsystems 1 and 2 as the analysing and sensing unit use data to store and transfer to the launching unit.Material interactions take place between subsystems 3 and 1 as the whole outlook is materialised with the lunching unit.Spacial interaction takes place between subsystems 1 and 3 as they require the appropriate gaps and con-joints for some spares to be worked.

**Sub System 2**

-|Sub System 1|Sub System 3|
-|-|-
Data Interaction|Yes|No|
Material Interaction|Yes|Yes|
Spacial Interaction|Yes|Yes|

Justification:There is interaction between subsystems 1 and 2 as the analysing and sensing unit use data to store and transfer to the launching unit.Material interactions take place between subsystems 3 and 1 as the whole outlook is materialised with the lunching unit.Spacial interaction takes place between subsystems 1 and 3 as they require the appropriate gaps and con-joints for some spares to be worked.


**Sub System 1**

-|Sub System 2|Sub System 3|
-|-|-
Data Interaction|Yes|No|
Material Interaction|No|Yes|
Spacial Interaction|No|Yes|

Justification:There is an interaction between subsystem 1 and 2 as the analysing and sensing unit use data to store and transfer to the launching unit.Material interactions take place between subsystems 3 and 1 as the whole outlook is materialised with the lunching unit.Spacial interaction takes place between subsystems 1 and 3 as they require the appropriate gaps and con-joints for some spares to be worked.

