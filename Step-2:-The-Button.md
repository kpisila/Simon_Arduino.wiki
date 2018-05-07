# The readable button

### This is the basic circuit layout for the readable button circuit:
![](https://user-images.githubusercontent.com/37945271/39669361-b48714d6-50b7-11e8-85ab-10992194f594.PNG)
![](https://user-images.githubusercontent.com/37945271/39669544-c62a2b24-50bc-11e8-992e-8c00e25b2d8a.PNG)

The circuit connects the 5 V supply from the Arduino to one side of the button, and connects the other side of the button to a digital pin and to ground through a 10,000 Ohm resistor. The resistance value is high to protect against a high current. As there is no load in the circuit, the only thing that matters is that there is a voltage difference between the point where the digital pin is connected and ground. The digitalRead() function is used to detect if the button has been pushed. When power is connected by pressing the button, the function will return 1, otherwise it will return 0.

### This is some test code that can be used to verify that the button is wired correctly. 

It can be used in the final design to verify that the each button circuit has been wired correctly by simply changing the input pin number in the check() function. Since there is no physical indicator that the circuit is working correctly, the serial monitor is used to show functionality.


    int check(){
        int push = 0;
        while(push == 0){         //loop continuously until the button is pushed
            push = digitalRead(4);//check if button is pushed
        } 
        return push;              //returns that the button has been pushed
    }

    void setup(){
        Serial.begin(9600);
        pinMode(4, INPUT); //Used to detect if the button is pushed
    }

    void loop(){
        if(check()== 1){  //check if the button has been pushed.
            Serial.println("Pressed");
        }
    }

