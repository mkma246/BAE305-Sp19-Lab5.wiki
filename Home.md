## Lab 5 - The Brain (Microcontrollers)
***
### By Julia Parker, Mollye Malone & Nicholas Henry
### February 14, 2019
***
## Summary
In the following lab, the basics of navigating and using an Arduino microcontroller were explored. This involved designing a circuit that outputs a voltage proportional in value to the light intensity released from an LED, reading the given output with an Arduino, and detecting different light intensities with an Arduino. To successfully do all of these tasks, several variations of circuit design were implemented to run with different Arduino codes for each respective design. 

## Materials
- Arduino
- Laptop
- Breadboard
- USB to MicroUSB cable
- Multiple Units of Wire
- 220Ohm resistor
- 10kOhm resistor
- LED light
- 1kOhm potentiometer
- Circuit button

## Assembly Procedures
### Part 1 (Blink Program)
To begin the lab, one of the simplest Arduino functions was completed, which was to turn on an LED light. To do this, the following circuit was designed:

![](https://github.com/mkma246/BAE305-Sp19-Lab5/blob/master/Screen%20Shot%202019-02-21%20at%2011.03.40%20AM.png?raw=true)
![image](https://user-images.githubusercontent.com/47017360/52814006-11cf2c00-3069-11e9-91bd-ae54e28cfa67.png)

Upon the design of the circuit, the Arduino was attached to a computer, and the code "Blink" was uploaded and run.


### Part 2 (Analog Read)
Using the program "AnalogReadSerial" and our Arduino, the following circuit was constructed and run (Step 3 on lab manual.)

![](https://github.com/mkma246/BAE305-Sp19-Lab5/blob/master/Screen%20Shot%202019-02-21%20at%2011.04.16%20AM.png?raw=true)
![](https://github.com/mkma246/BAE305-Sp19-Lab5/blob/master/IMG_0568.JPG)

*Voltage input into pin A0

After function was established, we made changed to the code to instead display the voltage output (Step 4 of lab manual).

Next, we changed the program to read A1 instead of A0, which required us to make a few changed to the circuit setup.
![](https://github.com/mkma246/BAE305-Sp19-Lab5/blob/master/IMG_0570.JPG)

Finally, changing the circuit again, we changed the program to read the voltage of A1 and A0 simultaneously. 
![](https://github.com/mkma246/BAE305-Sp19-Lab5/blob/master/IMG_0572.JPG)


### Part 3 (DigitalReadSerial)
After downloading and uploading the Arduino program "DigitalReadSerial" we constructed a circuit to match the program specifications. The following picture depicts the first iteration of our DigitalReadSerial circuit design:

![](https://github.com/mkma246/BAE305-Sp19-Lab5/blob/master/Screen%20Shot%202019-02-21%20at%2011.04.25%20AM.png?raw=true)
![](https://github.com/mkma246/BAE305-Sp19-Lab5/blob/master/IMG_0574.JPG)

After function of the circuit was established, we made changed to the code in order to control an LED with the button. The following picture depicts the switch circuit the includes the LED control:
![](https://github.com/mkma246/BAE305-Sp19-Lab5/blob/master/IMG_0575.JPG)

The next picture is the same circuit as the one pictured above, except the button is set to be closed. This is shown by the blue light that is emitting light on the Arduino. 

![](https://github.com/mkma246/BAE305-Sp19-Lab5/blob/master/IMG_0576.JPG)

### Part 4 (AnalogInOutSerial)
The last program we ran was called "AnalogInOutSerial". The following circuit was constructed:

![](https://github.com/mkma246/BAE305-Sp19-Lab5/blob/master/Screen%20Shot%202019-02-21%20at%2011.04.34%20AM.png?raw=true)
![](https://github.com/mkma246/BAE305-Sp19-Lab5/blob/master/IMG_2728.JPG?raw=true)

## Test Equipment
-Arduino Program

## Test Procedures

### For Parts 1-3:
* Establish function of the original circuit
* Make changes to the circuit build and the code to the specifications given
* Establish function of the new circuit and obtained desired results

### Part 4
* Establish function of the circuit

## Test Results
### Part 1
![](https://github.com/mkma246/BAE305-Sp19-Lab5/blob/master/Part%201.png?raw=true)

The circuit constructed for the Blink part of the lab turned on the LED light whenever the program was run through the Arduino. This was the expected results for this part of the lab. 

### Part 2
Changing the code to generate the voltage output instead, our code resembled the image below and produced the output voltage as expected.
![](https://github.com/mkma246/BAE305-Sp19-Lab5/blob/master/Part%202%20-%20First%20Edit.png?raw=true)

After changing the code again to read both A1 and A0, our code resembled the image below. The voltage outputs generated were as expected. 
![](https://github.com/mkma246/BAE305-Sp19-Lab5/blob/master/Part%202%20-%20Second%20Edit.png?raw=true)

### Part 3
For the DigitalReadSerial circuit not including the LED light, the results were as follows. Whenever the button created a closed switch position, the Arduino produced 1s as the output showing that the circuit was complete. Whenever the button was changed to the open location, the Arduino output 0s showing that the circuit was no longer complete. Below is an example of the code used.
![](https://github.com/mkma246/BAE305-Sp19-Lab5/blob/master/Part%203%20-%20No%20Edits.png?raw=true)

In order to incorporate an LED in the circuit, the following code was used to obtain expected results -- whenever the button was pressed down, the LED would turn on.
![](https://github.com/mkma246/BAE305-Sp19-Lab5/blob/master/Part%203%20-%20Edits.png?raw=true)

### Part 4
The following code and outputs were obtained after building the circuit and running the AnalogInOutSerial code provided by Arduino

![](https://github.com/mkma246/BAE305-Sp19-Lab5/blob/master/Part%204.png?raw=true)


## Discussion Questions
**1. Describe the main sections (declarations, setup, & loop) of an Arduino program and what each section does.**

1. The Arduino program begins with introductory comments that explain what the program is doing. These comments come before variable declarations to ensure the user knows the purpose of their program. Variables are usually declared at the very beginning following the introductory comments. All variables used within the code should be listed here. The setup section, which runs once when the program begins, comes after the variable declaration section. Statements that lay the foundation for actions that occur later in the program are put into the setup section. This section is all enclosed within {curly brackets} to indicate where the setup section begins and ends. 
e.g. void set up() {
}
The loop section runs in a continuous loop until turned off or reprogrammed. The statements that carry out the main actions of the program are compiled in this section. As with the set up section, the loop section is also enclosed in curly brackets.


**2. Provide a short description of each example program’s operation. Include a schematic for any circuits built for the example programs. (Hint: The Arduino documentation is licensed under Creative Commons Attribution ShareAlike 3.0. With proper citations, you can include the images from the website.)**

2. The schematics of the circuits are included in the lab report above. The following descriptions explore the operations of each example program. 

Part 1) Blink: This program was run in order to simply turn an LED on and off with a one second delay between each change. 

Part 2) Analog Read Serial: This program is used to output a given voltage as it passed through the potentiometer. This is done by reading analog inputs from the potentiometer. This was further modified during the lab to read both the A0 and A1 pins. 

Part 3) Digital Read Serial: The purpose of this program is to evaluate the state of a switch in a circuit. This is completed by monitoring a push button. The output value produced in the arduino function describes the state of the switch. When a 0 is read, the circuit is left open, and when the value is 1, the circuit is closed and complete. 

Part 4) Analog In Out Serial: This program reads the analog input pin and maps the given results within a specific range from 0 to 255. These results are then used in correlation with pulse width modulation of an output pin to brighten or dim the LED light in the circuit. Lastly, the output values are displayed from the Arduino.

**3. Provide code snippets showing the program modifications you performed. Describe how these modifications worked. If the modifications changed the circuits, include updated schematics.**

3. Using the screenshots throughout the test results, each modification within the code may be seen. Each modification made was for the purpose of creating the different outcomes as they were listed in part 2 of the discussion. 

Part 1 to Part 2: The modifications made for the change from part 1 to part 2 include a different use of syntax functions. The "pinMode" function was used in part 1 of the lab, whereas the "Serial.begin" function was used to initiate part 2 of the lab. Furthermore, part 2 of the lab used the "float," "analogRead," and "SerialprintIn" functions during the loop. These modifications allowed for the second part to read the voltage values. Lastly, the modifications made during part 2 of the lab included specifying the values for two sensors instead of one. 

Part 2 to Part 3: Unlink in Part 2 of the lab, Part 3 uses the "pinMode" function in the initialization of the code to make the pushbutton's pin an input and int pushbutton was set to be 2. Furthermore, Part 3 uses "int buttonstate" to read the input pin, but like Part 2, it used the "SerialprintIn" function to print out the state of the switch. 

Incorporating the LED into Part 3: The modifications for this part included naming three initial variables instead of 1, and incorporating the LED into the setup and loop within the code. This was done by using the "pinMode" function a second time in the setup code to make the LED an output, and by incorporating the "digitalWrite" function into the loop.

Part 3 to Part 4: The modifications made to transition from part 3 to part 4 included having different preset constants, only using the "Serialbegin" function in the setup, using the "analogRead" function instead of the "digitalRead" function, and using the "map" and "Serialprint" functions in the final loop. The analog read function read the analog inputs, and the serial print function printed out the results to the serial monitor. 


**4. Make sure to include a description of the logic you used to control the LED with a button press.**

4. The logic used to control the LED with the button press is quite simple. The idea was to use the button as a switch to open or close the circuit. When the circuit was open, the LED was not being provided the current to light it up. However, whenever the circuit closed, the LED had current pass through it, lighting the bulb.




PROBLEMS:
set pinmode to OUTPUT in arduino. Inputs and outputs have to me explicitly stated to ensure LED has enough current to turn on