# Laboratory Report for Lab 3 of BAE305 Spring 2024
# Lab 3 – Lets Switch: Transistors as Switches
* By: Noah Gallegos, Kyler Kromer
Submitted: 2/17/2025

# Summary
The goal of this lab is to examine diodes and transistors, with a primary focus on bipolar junction transistors (BJTs). throughout the experiment, the BJT will function as both a switch and a current control device to regulate the current flowing through an LED. The LED's brightness can be adjusted using a potentiometer, which controls the voltage applied to the circuit.

Building on knowledge from previous labs, we will construct more complex circuits incorporating transistors and diodes. This will allow us to analyze how different components influence voltage across a component and the current at various points in the circuit.
 

# Materials
List materials used in the lab (not the testing equipment, but that used to build the lab project)
8 Resistors (R1 = 1 kOhm, R2 = 2.2 kOhm, R3 = 5.1 kOhm, Part 2: R1 = 4.7 kOhm, R2 = 6.8 kOhm, R3 = 15 kOhm, R4 = 220 kOhm, R5 = RL = 2.2kOhm), Solder Protoboard, Soldering Station, small piece of solder, wires 

# Assembly Procedures
Provide basic summary of steps performed in lab (**Do not copy and paste from lab assignment.**) The important part here is to provide detail that you had to develop in the lab which will be more important in later labs.
You must include Schematics, Engineering Drawings, and Programming if appropriate in this section.

Step 1: Measure the resistors and record the measured resistance of each resistor by using the DMM. To complete the reading, set the black and red leads in the "COM" port (black lead) and the "VOhm" port (red lead). Then, set the DMM dial to the Ohms setting and touch the leads to the ends of the resistor, reading the value of resistance. 

Step 2: The second step is to build the circuit shown below and measure the voltages at each test point. The way to read the voltages is to connect the DMM in parallel to the component you are measuring. You will need to have the leads plugged into the same ports as in step 1 and change the DMM dial to the DC voltage setting. Then connect each lead to one end of the component to read the voltage. Measure the components and the T numbers from the schematic with the switch on and off. A picture below shows how the figure should look and how the voltages are measured. 

![image](https://github.com/user-attachments/assets/83cb64d8-a124-4562-af83-767cd964fd50)
Figure 1: A schematic of the circuit that needs to be built in step 2

![image](https://github.com/user-attachments/assets/e3b1e95c-90e0-4ca6-8e6c-2dfa4e40f325)
Figure 2: An image of the circuit built on the breadboard

![image](https://github.com/user-attachments/assets/d566a67a-ad3f-476d-82bd-4de8e11b915d)
Figure 3: Shows how to measure the voltage of one of the components, in this case, the LED voltage is being measured. Make sure that the voltages measured at each point are measured with respect to ground (T4 in the schematic). 

Step 3: Measure the current of the circuit. This can be done by interrupting the circuit and taking the reading. Make sure the red lead is plugged into the mA, microA port and the black lead is plugged into the COM port. Also, set the DMM dial to the Amps setting. 

![image](https://github.com/user-attachments/assets/d4493036-33c2-4311-b6b6-83ce4565f073)
Figure 4: A picture showing how to measure the current through the circuit.

Step 4: Build the circuit that is shown in the schematic below. After that, measure the voltages at each test point (Test point is the T then number on the schematic) and the voltages of the components with the switch on and off. Connect the point T7 to the 5VDC output and T1 to the main output. A picture shows this

![image](https://github.com/user-attachments/assets/f928517a-b658-4966-9294-5139bc10ba7b)
Figure 5: Schematic of the LED driven by a transistor with a fixed current that is being built in step 4. 

![image](https://github.com/user-attachments/assets/1131c52c-fcb8-4cb5-9d8f-4b89f2c077a8)
Figure 6: The physically built circuit from figure 5. 

Step 5: Measure both the voltages and the currents in the circuit. You can do this by referring to steps 2 and 3. Two pictures below show the current being measured and the voltage. 

![image](https://github.com/user-attachments/assets/db87c9d9-e899-4107-a121-cdf9877ef85b)
Figure 7: How to measure the voltage for one of the components in the circuit. 

![image](https://github.com/user-attachments/assets/9bc85179-0222-4ad7-acb9-b7e7e55f55ef)
Figure 8: Showing how to measure the current. Interrupt the circuit and measure the current. 

Step 6: Build the circuit that is shown in the schematic below. A picture below also shows the physical build. 

![image](https://github.com/user-attachments/assets/c5ad4077-8c7f-43b3-863e-e28f5217f198)
Figure 8: Schematic of the circuit built in step 6. 

![image](https://github.com/user-attachments/assets/acb367c5-1077-4cc6-9c75-37d7480b68ab)
Figure 9: Physical build of the circuit in step 6. 

Step 7: Measure the voltages through the test points and the circuit components. Refer to step 2 to know how to connect the DMM. A picture below shows how to read the current. 

![image](https://github.com/user-attachments/assets/f37ebeed-6b1f-4d22-b136-42d1fd095cf3)
Figure 10: Shows how to read the voltage across the test points and components in the circuit. 



# Test Equipment
1. Fluke 87 V DMM
2. Power Supply



# Test Results
Results for Part 1-Series Circuit, Step 5 from Assembly Procedures 

| Resistor | Voltage Drop | Current |
| -------- | ------------ | ------- |
| 1000     | 1.203 V      | ------- |
| 2200     | 2.665 V      | ------- |
| 5100     | 6.135 V      | ------- |
| -------- | ------------ | 1.23 mA |

Results from Part 2-Parallel Circuit 
| Current  | Measured Value | 
| -------- | ------------   | 
| I1       | 1.82 mA        | 
| I2/3     | 0.18 mA        | 
| I4       | 0.03 mA        | 
| I5/L     | 1.40 mA.       |
| -------- | ------------   | 

The currents are labeled on this figure accordingly: 

<img width="408" alt="image" src="https://github.com/user-attachments/assets/f5fed524-915d-4892-bbd1-c68ee664c991" />


Figure 8: Parallel circuit with the currents labeled. 

Results from Part 2-Parallel Circuit
| Voltage  | Measured Value | Calculated Voltages |
| -------- | ------------   | ------------------- |
| V1       | 8.45 V         | 8.534 V             |
| V2       | 3.536 V        | 3.74 V              |
| V3       | 3.538 V        | 3.68 V              |
| V4       | 3.537 V        | 3.08 V              |
| -------- | ------------   | ------------------- |

Results for the Power 
| Circuit Element | Calculated Power |
| --------------- | ---------------- |
| Source          | 2.203 mW         |
| R1              | 1.37 mW          |
| R2/3            | 0.517 mW         |
| R4              | 0.0633 mW        |
| R5              | 4.932 mW         |


Results from Part 2-Parallel Circuit
| -------- | Measured Value | Calculated |
| -------- | ------------   | -----------|
| VTH      | 9.69 V         | 11.76V     |
| IN       | 2.58 mA        | 2.53 mA    |
| RTH/RN   | 3.784 kOhms    | 4.607 kOhms|
| -------- | ------------   | ---------- |


# Discussion

# Conclusion
Summarize what your aim was, what you did and what were the most important results. If you have any ideas or feedback about the lab you can propose them here (no complaints).

The main aim of this lab was to use two different circuits (series and parallel) to verify KVL, KCL, Thevenin, Norton, and the Superposition Theorem. In addition, the aim of this lab also included successfully soldering a circuit on a protoboard. To verify these laws, we used a series and parallel circuit and measured the voltage drop and currents of each resistor, along with calculating the voltage drop and current using mathematical formulas. In addition, we removed the load resistor to create an equivalent resistance circuit with Thevenin voltage and Norton Current. The current flowing through the series circuit was found to be 1.23 mA and the main results were regarding the Thevenin voltage, Norton Current, and Equivalent Resistance. For the Thevenin voltage, we measured a value of 9.69V and calculated a value of 11.76V. For the Norton current our measured value was 2.58 mA and the calculated value was 2.53 mA. Lastly, the equivalent resistance of the circuit was measured as 3.784 kOhms and the calculated value was 4.607 kOhms. Therefore, user error was the most likely contribution to the Thevenin voltage and equivalent resistance values being so different between the measured and calculated values. 

As for feedback on the lab, this lab was a very good lab that taught us how to solder a breadboard and solder components, and also taught us how to create equivalent circuits using the Thevenin theorem. 
