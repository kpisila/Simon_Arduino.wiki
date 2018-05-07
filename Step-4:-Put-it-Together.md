# The Final Design
## This design uses 11 LED circuits, 4 button circuits and one speaker circuit

![](https://user-images.githubusercontent.com/37945271/39681065-41d035e4-5175-11e8-8d6e-e504f66dd497.PNG)
![](https://user-images.githubusercontent.com/37945271/39681054-30f6f564-5175-11e8-84ff-63dbabaaefa4.PNG)

The code for this final design can be found in the code tab of this repository. The circuits must be connected to the correct pins on the arduino in order for the code to work. At several points, a loop is used to activate each pin in sequence. The connections must be as shown above and as follows:

Pin 3: Speaker

Pin 4: Blue Button

Pin 5: Green Button

Pin 6: Yellow Button

Pin 7: Red Button

Pin 8: Blue LED

Pin 9: Green LED

Pin 10: Yellow LED

Pin 11: Red LED

Pin 12: 1st White LED

Pin 13: 2nd White LED

Pin A0: 3rd White LED

Pin A1: 4th White LED

Pin A2: 5th White LED

Pin A3: 6th White LED

Pin A4: 7th White LED

As the button components are all the same, it is important to place each button near the correspondingly colored LED.

(_**NOTE** the analog pins are used as digital pins called as pins 14-18 in the code_)
