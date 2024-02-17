# Lab 4 – Go Big: Operational Amplifiers

# By: Lily Schlaug
# Summary 
The purpose of this lab is to learn how to use Op Amps in circuits. Once this is achieved, there are a variety of applications where Op Amps can be used. Op Amps are commonly used to amplify signals in circuits to create performance indicators on devices. 

# Materials
1 x Bread Board   
Resistors: 1 kΩ, 4.7 kΩ, 8.2 kΩ, two 68 kΩ, 150 kΩ, 270 kΩ, 330 kΩ, 1.5 MΩ   
Capacitors: 1nF and 100 nF   
1 x LM741 Op Amp   
1 x 1 kΩ trimmer potentiometer   

# Assembly Procedures
**Note**    
For assembly of circuits below, the following diagram shows the corresponding function of the Op Amp pins.    
![image](https://github.com/lilyschlaug/BAE305-SP24-Lab4/assets/156371115/087eb071-ba72-47da-8c85-737270f6a5c3)   

The following lab requires using two power supplies. This is because op amps require positive and negative power to operate correctly. 

**Part 1 - Limits of Op Amps**   
Utility Gain Op-Amp -       
Step 1: connect non-inverting output to ground, pin 4 to -15 V, and pin 7 to +15 V. 
Step 2: connect inverting output to two 68k resistors. One connecting to pin 6 of Op Amp. The other to a potentiometer that connects to +15 V and -15 V.  
![IMG_8651](https://github.com/lilyschlaug/BAE305-SP24-Lab4/assets/156371115/9bc7d027-7265-4940-9585-d083e0f495c3)

Moderate Gain Op Amp -     
Step 1: connect non inverting output to ground, pin 4 to -15 V and pin 7 to +15 V.    
Step 2: from inverting output, place 330 kOhm resistor to pin 6. From inverting output, place 8.2kOhm resistor to Vin.     
![IMG_8654](https://github.com/lilyschlaug/BAE305-SP24-Lab4/assets/156371115/e6f93214-9765-4a0c-8fa1-d95890611829)

High Gain Inverting Op Amp    
Step 1: previous circuit stays the same except for changing resistor values
Step 2: Rt is 1.5 MOhms and R1 is 1kOhm. 
![IMG_8659](https://github.com/lilyschlaug/BAE305-SP24-Lab4/assets/156371115/1d665b49-fc2d-4969-a31a-8cdbc9a2d02b)


**Part 2 - Op Amps and frequency response**
Voltage Follower -    
Step 1: connect inverting output to Vout   
Step 2: connect non-inverting output to 68kOhm resistor & then Vin    
![IMG_8664](https://github.com/lilyschlaug/BAE305-SP24-Lab4/assets/156371115/cbfec10e-c7b1-468f-881c-2f2cb268a221)

Integrating Op Amp -    
Step 1: connect capacitor and 220kOhm resistor in parallel with inverting output and Vout.   
Step 2: connect vin and 22kOhm resistor in series with inverting output.    
Step 3: connect non-inverting output to ground.    

Differentiating Op Amp -     
Step 1: connect 4.7kOhm resistor in parallel with inverting output and Vout.   
Step 2: connect 100nF in series with Vin and inverting output.    


# Test Equipment
2 x Global Specialties 1403 DC Power Supply   
1 x Fluke 87 Digital Multi-meter   
1 x Tektronix TDS 2012 Oscilloscope 
1 x Global Specialties 2001A Function Generator   

# Test Procedures
**Part 1 - Limits of Op Amps**   
Utility Gain Op-Amp -      
Step 1: place Vout in pin 6 of Op Amp and Vin before the potentiometer.   
Step 2: adjust the potentiometer to change the input voltage. Record for at least 9 Vi values as you swing the output from negative to positive saturation points.     

Moderate Gain Op Amp -    
Step 1: connect function generator to Vin     
Step 2: use oscilloscope to plot Vin in channel 1 and Vout in channel 2.   

High Gain Inverting Op Amp -    
Step 1: connect function generator to Vin     
Step 2: use oscilloscope to plot Vin in channel 1 and Vout in channel 2 (same steps as previous op amp).    

**Part 2 - Op Amps and frequency response**
Voltage Follower -    
Step 1: Collect Vout vs. Vin data by connecting the function generator to Vin and the oscilloscope to Vin and Vout.   
Step 2: Estimate the gain for this circuit. Increase the frequency to find out and record what the frequency limit is for the 741 op amp. 

Integrating Op Amp -    
Step 1: Connect the function generator to observe and sketch the input and output waveforms for 10 kHz, 2Vp-p, sine, square and triangle waves.   
Step 2: Change the voltage and frequency and note any differences.    

Differentiating Op Amp -    
Step 1: Connect the function generator to observe and sketch the input and output waveforms for 10 kHz, 2Vp-p, sine, square and triangle waves.   
Step 2: Change the voltage and frequency and note any differences.

# Test Results
**Part 1 - Limits of Op Amps**   
Utility Gain Op-Amp -      
Measured Values :     
Resistors : 67.4 kOhm   
Potentiometer : 9.92 kOhm   
Figure 1: Vo vs Vin data, adjusting potentiometer   
![image](https://github.com/lilyschlaug/BAE305-SP24-Lab4/assets/156371115/7342349e-17ce-4468-b55a-6c6be3679094)

Moderate Gain Op Amp -    
Theoretical gain -Rt/Ri = -40.    
Channel 1 : 106mV, pk-pk 100mV    
Channel 2 : gain = Vinput/voltageoutput, 4V pk-pk    
Gain of the circuit = -40 because of inverted sin waves on oscilloscope (Image 1). Changing frequency reduces gain & amplitude of output (channel 2).    
Image 1: measured gain on oscilloscope   
![IMG_8656](https://github.com/lilyschlaug/BAE305-SP24-Lab4/assets/156371115/e2f55f82-1e2e-455e-887f-059503440610)

High Gain Inverting Op Amp -    
Theoretical gain = 150   
Measured resistors = 1.484MOhms & 0.986 kOhms    
Channel 1 = 17.8 mV    
Channel 2 = 23 V    
Actual Gain = 23/17.8=1352 gain    
Amplitude of signal is comparable to noise, at least 5mV.    
![IMG_8661](https://github.com/lilyschlaug/BAE305-SP24-Lab4/assets/156371115/ad8e8002-149f-43c5-89d0-797fb7124347)

**Part 2 - Op Amps and frequency response**
Voltage Follower -     
Measured Resistor = 63.1kohms    
Image 2 - input and output voltage are the same   
![IMG_8665](https://github.com/lilyschlaug/BAE305-SP24-Lab4/assets/156371115/3ac0cddf-cbfa-4ab5-b062-a8334769e103)
Estimated gain = 1   
Frequency Limit = 80.9kHz, circuit will not be  able to match.      

Integrating Op Amp -       
Measured Values: 21.5 kohms, 218.5kohms, 1.36nF.    
As the frequency changes the amplitude changes & the circuit’s ability to integrate the signal properly changes.    

10 kHz:    
![IMG_8666](https://github.com/lilyschlaug/BAE305-SP24-Lab4/assets/156371115/a6a46c6e-de2a-444c-a3d5-2edbf16e2a28)

2V peak to peak:    
![IMG_8668](https://github.com/lilyschlaug/BAE305-SP24-Lab4/assets/156371115/8292a218-fd26-431f-ada6-0adb6ef3ebf9)

sine: 
![IMG_8672](https://github.com/lilyschlaug/BAE305-SP24-Lab4/assets/156371115/1ec55f7e-b670-4d0d-9da1-b726df8463b7)

square and triangle waves: 
![IMG_8669](https://github.com/lilyschlaug/BAE305-SP24-Lab4/assets/156371115/02eb267c-d2d8-49ce-95ed-0c8bbb98a8a5)

# Discussion
**Part 1-Limits of Op Amps**   
f. Compare the performance of each amplifier circuit to its expected theoretical performance with regard to gain.    
- The utility gain op amp had the most similar performance compared to the theoretical calculations. As the graph created shows, points are very close to the expected range of values. The moderate gain was not as close to its theoretical performance, and the high gain was the farthest away from the expected gain values.    

g. Comment on the limits of op amp circuits with respect to maximum output voltage.       
- At around 14.6 V & -12.6V, the circuits are no longer symmetrical. This means that maximum output voltage is going to reach a limit for which it is functioning as we would theoretically expect.    

h. Are the LM741 op amps symmetric i.e. does the positive voltage performance equal the negative voltage performance?     
- This is not always true. At the endpoints of the data, the positive and negative voltage are less likely to equal one another. As the values move to the center range of the data, the performance begins to equal one another. 

**Part 2-Op Amps and frequency response**   
d. Did the integrating and differentiating circuits perform the mathematical operations expected?  Explain. 
- These circuits did perform the mathematical operations expected. For the integrating op amp, we could see on the oscilloscope how the waves being produced on the channels was the integral of the type of wave. Similarly, on the differentiating op amp, the type of wave in channel 2 was the derivative of the type of wave produced in channel 1. 

# Conclusion
In conclusion, this lab showed a variety of principles that apply to op amps. One of the major topics covered was understanding how gain is theoretically estimated and then calculated from an op amp circuit. This lab analyzed where gain is most likely to match theoretical calculations, and where the real life application may result in different values. Finally, we were able to compare a integrating and differentiating op amp to see how they performed the expected operation on the voltage of a circuit. Looking at the oscilloscope for these two circuits was a great visual representation of what is happening to voltage within the circuit at two different op amp arrangements. 