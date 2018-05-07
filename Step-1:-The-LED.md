# The Arduino Controlled LED

## This circuit is repeated 11 times in the final design so it is important to make sure it is wired correctly.
### This is the layout of a single LED circuit:
![](https://user-images.githubusercontent.com/37945271/39669353-7aa68d32-50b7-11e8-8e01-38f199335d14.PNG)
![](https://user-images.githubusercontent.com/37945271/39669560-2d536e78-50bd-11e8-935f-f94b5987d639.PNG)

This circuit is powered by the digital output pin on the Arduino and simply consists of an LED, and a resistor to limit the current in the circuit. The digitalWrite() function is used to turn the LED on or off as desired.

### This is a test code that can be used to make sure the circuit is wired correctly. 
It can be used in the final design by simply changing the pin number passed to the blink function to test each of the LED circuits.

    void blink(int a){
        digitalWrite(a, HIGH);  //turn the LED on	
  	    delay(1000);  	//Wait for 1 second
        digitalWrite(a, LOW);   //turn the LED off
    }

    void setup(){
        pinMode(8, OUTPUT);//Used to blink the LED
    }

    void loop(){ 
        blink(8);   //Turn the LED on for 1 second
        delay(1000);//Wait for 1 second
    }

