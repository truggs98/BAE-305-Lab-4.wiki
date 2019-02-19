#  Bae 305 - Lab 4 - Op Amps

# By: Thomas Ruggles, Spencer Givan, Ashley Bergman 
# Summary
The purpose of Lab #4 is to experiment with different levels of voltage gain (unity, moderate, high) using a DIP op amp. Depending on which type of gain is being analyzed, performance of the op amp will change. By increasing the value of the resistors connected to the amplifier, these different gains can be achieved and analyzed. Because the different gains are dependent on which resistors are used, the op amp will have different limits based on what resistors are connected. These limits are helpful when designing microelectronics that have to function within a specific range/value of amplification. The lab also calls for the construction of a voltage follower, along with an integrating and differentiating op amp. These steps were cut from the lab so they were not analyzed. 
 
# Materials
* 8 Pin DIP Op Amp
* Wires
* Resistors (1.5M, 270k, 330k, 150k, 8.2k, 68k (x2), 10k, 1k (x2)) 
* Potentiometers (x2) 
* Voltage divider 
* 0.1 μF Capacitor
* Breadboard 


# Assembly Procedures
1. Construct the unity gain inverting op amp circuit shown in the lab manual. 
2. Construct the moderate gain inverting op amp circuit shown in the lab manual.
3. Construct the high gain inverting op amp circuit shown in the lab manual.
4. Construct a voltage follower.
5. Construct an integrating op amp using a 0.1 μF capacitor and a 4.7k resistor. 


# Test Equipment
* Function Generator
* Oscilloscope
* DMM Multimeter
* DC Power Supply

# Test Procedures
1. Adjust the potentiometer to effect the input voltage and collect Vo vs. Vi data for various points as the output is adjusted from 0V through the saturation point.
2. Switch the supply on the potentiometer to the negative voltage supply and perform the same test. Get 8 points on each side. (Do steps 1 and 2 for each circuit built). 
3. After constructing the voltage follower, check to see that the input and output voltage is the same. Try it at several DC inputs. Connect the function generator to the input and find out what the frequency limit is for the 741 op amp. 
4. After constructing an integrating op amp, observe and sketch the input and output waveforms for 100 Hz sine, square, and triangle waves.  
5. Perform similar tests as in step 5 on a differentiating op amp configuration.


# Test Results
Circuit 1:

![1](https://user-images.githubusercontent.com/46691767/52984152-40783a00-33bc-11e9-807f-ba3373bca31a.jpg)

Our results were supposed to be the exact numbers but negative. 

Circuit 2: 

![2](https://user-images.githubusercontent.com/46691767/52984166-4c63fc00-33bc-11e9-9e66-c796f8d1f294.jpg)

This is an inverting gain amp. Obviously, our results did not show this.

Circuit 3:

![3](https://user-images.githubusercontent.com/46691767/52984175-5423a080-33bc-11e9-9b23-7909d61af25d.jpg)

This gain is supposed to be as high as 30-40x higher from measurement 1 to 2. Again, our results did not show this.

For steps 3-5, our TA Robbie showed us the results. For step 3, we increase the frequency to - 2000 Hz where the output of final Voltage can't keep up the pace, so it decreases instead. For step 4, we can input a sin wave, and will spit out a cos wave. The opposite output for this means we would take the derivative of these two answer. Finally, for step 5 you get a square wave in and a sawtooth wave out, and for the other sawtooth in and sin wave out.

# Discussion

1.  Compare the performance of each amplifier circuit to its expected theoretical performance with regard to gain.

The first circuit preformed as expected. The second and third did not at in any sort of normal fashion. Our TA, Robbie, said to include that even he did not know why it wasn't working properly. So, we must expected that our DMM wasn't working properly. 

2.  Comment on the limits of op amp circuits with respect to maximum constructable closed loop gain.

We observed that the maximum gain had a limit of sorts as we changed from unity gain to moderate gain to high gain (circuits 1 to 3).

3.  Are the LM741 op amps symmetric i.e. does the positive voltage performance equal the negative voltage performance?

Yes, we experienced the decreasing Vout as the frequency increased towards 20,000 Hz.

4.  Did the integrating and differentiating circuits perform the mathematical operations expected?  Explain.

There was so much trouble calculating values, Robbie our TA, said that for the most part our lab we completed the tasks properly.
