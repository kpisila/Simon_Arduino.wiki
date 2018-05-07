
# The piezo buzzer

### This is the basic circuit layout for the piezo buzzer circuit. 
![](https://user-images.githubusercontent.com/37945271/39669388-5d51234a-50b8-11e8-8505-bc99c17de7dd.png)
![](https://user-images.githubusercontent.com/37945271/39669545-c8601138-50bc-11e8-8503-3d4ca67036f3.PNG)

The circuit just connects a PWM digital pin on the Arduino to the positive side of the speaker, and the negative side of the speaker is connected to ground through a 100 Ohm resistor.

### This is some test code that can be used to verify the circuit. It should make a long tone that slowly increases in pitch when the Arduino is powered up.

    void start(){
        for(int i = 0; i <= 523; i++){ //start with 0 Hz increase by 1s 
            tone(3, i);                //send command to speaker to make sound
            if(i == 523){ 
                delay(500);            //hold the final note for .5 s
            }else{
                delay(5);              //increase frequency every .005 s
            }
        }
        noTone(spkr);                  //silence the speaker
    }

    void setup(){   
        pinMode(3, OUTPUT); //used to send a frequency to the buzzer  
        start();            //run a test sound designed to denote startup
    }
    
    void loop(){
    }