# Laboratory Report for Lab 2 of BAE305 Spring 2025
# Lab 2 – For Good Measure: Basic Circuits
* By: Leah Moylan and Makenna Hull 
* Date Submitted: February 10, 2025

# Summary

The goal of this lab is to practice dealing with basic circuits. We utilized Ohm's Law, Kirchhoff's current law (KCL), and Kirchhoff's voltage law (KVL). Thevenin's, Norton's, and superposition theorems were also used. In this lab, we soldered on a basic circuit, measured voltages and currents on a series circuit, and confirmed KVL, KCL, Thevenin, Norton, and superposition theorems using a parallel circuit. Generally, our measured and calculated values agreed with each other.   

# Materials

* Solder protoboard
* Resistors (1kΩ, 2.2 kΩ, 2.2 kΩ, 5.1 kΩ, 4.7 kΩ, 6.8 kΩ, 15 kΩ, 220 kΩ)
* Soldering station
* Small piece of solder
* Prototyping breadboard

# Assembly Procedures

**Part 1 - Series Circuit**
1. We used the DMM to measure resistance of the seven provided resistors.
* We set the DMM to resistance.
* We placed one lead on each side of the resistor.
* We recorded the measured resistance.

2. We built the below circuit on the solder protoboard.
<p align="center">
<img width=50% src="https://github.com/makennahull/BAE305-SP25-Lab2/blob/main/Circuit Drawing 1.png">
</p>
<p align="center">
  <em>Figure 1. Series Circuit</em>
</p>

<p align="center">
<img width=50% src="https://github.com/makennahull/BAE305-SP25-Lab2/blob/main/Solderpic.jpg">
</p>
<p align="center">
  <em>Figure 2. Series Circuit on solder protoboard </em>
</p>

3. We soldered the circuit.
* We set the temperature of the soldering iron to 500 &deg;C.
* We wiped the end of the soldering iron on a damp sponge. 
* We placed the tip of the piece of solder in contact with the resistor and held the soldering iron to it.
* When a small bead of solder had formed around the resistor, we placed the soldering iron back in the stand.
* We repeated these steps for each connection on the protoboard.
<p align="center">
<img width=50% src="https://github.com/makennahull/BAE305-SP25-Lab2/blob/main/Soldercircuit.jpg">
</p>
<p align="center">
  <em>Figure 3. Soldered circuit </em>
</p>

4. We added two wires to the solder protoboard to connect to the power supply.
* We placed the end of one wire in the terminal of R1 and the end of another wire in the terminal of R3.
* We soldered the wires to the protoboard using the method above in step 2.

5. We connected the circuit to the DCPS.
* We plugged the red lead into "Main Output" and the black lead into "1-36 VDC."
* We connected the red lead to the wire connected to the terminal of R1.
* We connected the black lead to the wire connected to the terminal of R3.
* We set the DCPS to 10VDC.

6. We measured the voltage drop across each resistor in the circuit.
* We set the DMM to voltage.
* We held one lead to each side of the resistor and recorded the displayed voltage.
* We repeated this for all three resistors in the circuit.

7. We measured the current in the circuits.
* We set the DMM to current.
* We connected the DMM in series to R1 and recorded the current.

**Part 2 - Parallel Circuit**

_2.1 - KCL_
1. We built the circuit shown below on the prototyping breadboard.
<p align="center">
<img width=50% src="https://github.com/makennahull/BAE305-SP25-Lab2/blob/main/Circuit Drawing 2.png">
</p>
<p align="center">
  <em>Figure 4. Series-Parallel Circuit </em>

</p>
<p align="center">
<img width=50% src="https://github.com/makennahull/BAE305-SP25-Lab2/blob/main/Parallel5resistor.jpg">
</p>
<p align="center">
  <em>Figure 5. Series-Parallel circuit on breadboard </em>
</p>

2. We verified the DCPS is within 0.1V of 12V.
* We set the DMM to Voltage.
* We connected the leads of the DMM to the leads of the DCPS and measured the voltage.

3. We measured the current through all of the resistors in the circuit.
* We set the DMM to current.
* We connected the DMM in series to one resistor at a time and recorded the current.

_2.2 - KVL_
1. We measured the voltage across all of the resistors in the circuit.
* We set the DMM to voltage.
* We connected the DMM in parallel to one resistor at a time and recorded the voltage.

2. We calculated the voltage drop for each resistor.
* We used Ohm's Law (V=IR), the currents recorded in Table 2: Measured Currents, and the resistances recorded in Table 1: Resistance Values to calculate the voltages.

3. We Removed R5 from the circuit.
</p>
<p align="center">
<img width=50% src="https://github.com/makennahull/BAE305-SP25-Lab2/blob/main/Parallel4resistor.jpg">
</p>
<p align="center">
  <em>Figure 6. Series-Parallel circuit on breadboard with R5 removed </em>
</p>

4. We measured the voltage across R4 (V<sub>TH<sub>).
* We set the DMM to voltage.
* We connected the DMM in parallel to R4 and recorded the voltage.

5. We measured I<sub>N<sub>.
* We set the DMM to current.
* We connected the DMM to the terminals of R4 and recorded the current.

6. We measured the equivalent resistance of the whole passive circuit (R<sub>TH</sub>/R<sub>N</sub>).
* We removed the DCPS from the circuit.
* We used a wire to connect the disconnected ends of R1 and R3.
* We set the DMM to resistance and measured the resistance across R1 and R3.

# Test Equipment
1. Fluke 87 V DMM
2. DC Power Supply (DCPS)

# Test Procedures

**Using the DMM**

- As a Voltmeter

We set the dial to Volts and plugged the red lead into the voltage spot. We placed the DMM in parallel with the element being measured. This was done by placing one DMM lead on either side of the element.

- As a Ammeter

We set the dial to Amperes and plugged the red lead into the current spot. We placed the DMM in series with the element being measured. This was done by disconnecting one end of the element and placing the DMM lead to it and connecting the other DMM lead to the adjacent element.

- As an Ohm meter

We set the dial to Ohms and plugged the red lead into the voltage spot. We measured resistance by placing the DMM leads on either side of the resistor.


**Step specifics (numbering corresponds to assembly procedures)**

Part 1 - Series Circuit

7. 
* We disconnected the side of R1 next to R2.
* We held one lead to the disconnected side of R1 and one lead to R2 on the side of R1 and recorded the current. 

Part 2 - Parallel Circuit

2.1 - KCL

1. 
* Resistors in series were placed with one end of each in the same row in adjacent columns.
* Resistors in parallel were placed in adjacent columns with both ends in the same rows.


# Test Results
The results obtained for step 1.1 of this lab are shown in the table below. 

**Table 1: Resistance Values**
|Expected Resistance (Ω)| Actual Resistance (Ω)|
|----------|----------|
|2200|2176|
|4700|4655|
|220000|218100|
|6800|6670|
|15000|14880|

The results obtained for step 1.2 of this lab are shown in the table below. 

**Table 1: Voltage Drop in Series Circuit**
|Voltage Label|Voltage Drop (Volts)|
|----------|----------|
|V<sub>1<sub>|1.19|
|V<sub>2<sub>|2.66|
|V<sub>3<sub>|6.15|

**Table 2: Current in Series Circuit**
|Current Label|Current (mA)
|----------|----------|
|I<sub>1<sub>|1.21|
|I<sub>2<sub>|1.21|
|I<sub>3<sub>|1.21|

The results obtained for step 2.1.5 of this lab are shown in the table below.

**Table 2: Measured Currents**
|Current Label|Measured Value (mA)|
|----------|----------|
|I<sub>1<sub>|1.82|
|I<sub>2/3<sub>|0.17|
|I<sub>4<sub>|0.02|
|I<sub>5</sub>/I<sub>L</sub>|1.62|   

The results obtained for step 2.2.3 of this lab are shown in the table below.

**Table 2: Voltage Comparisons**
|Voltage|Measured Voltage (V)|Calculated Voltage(V)|
|-----------|----------|----------|
|V<sub>1</sub>|8.45|8.47|
|V<sub>2/3</sub>|3.55|3.66|
|V<sub>4</sub>|3.55|4.36|
|V<sub>5</sub>|3.55|3.53|

The results obtained for step 2.3 of this lab are shown in the table below. 

**Table 3: Thevenin-Norton Equivalents**
|Circuit Element|Measured|Calculated|
|----------|----------|----------|
|V<sub>TH</sub>|9.69 V|9.53 V|
|I<sub>N</sub>|2.59 mA|2.52 mA|
R<sub>TH</sub>/R<sub>N</sub>|3.76 kΩ|3.79 kΩ|

# Discussion

Kirchhoff's Law states that the sum of all currents flowing into a load equals the sum of currents flowing out of the load. When analyzing our circuit, you can use the node at the top of the circuit to look at the relationship between all of the currents. In doing so, you have 1.82 mA= (0.17+0.02+1.62)mA. This gives you 1.82 mA= 1.81 mA. This 0.1 mA difference is acceptable and is likely due to rounding differences. So, yes, the measured currents are in agreement with Kirchhoff's Current Law. 

Kirchhoff's Voltage Law says that the sum of all voltages in a circuit are equal to zero. Looking at the loops in the parallel circuit, you can add V<sub>1</sub>, V<sub>2/3</sub>, and V<sub>in</sub>, you get that 8.45+3.55-12=0. While your answer is off by 0.05, we can claim that is due to rounding differences. The other two loops in the circuit have the same answer. So, the measured voltages agree with Kirchoff's Voltage Law. When finding our calculated voltages, we used the resistance values we measured at the beginning of the lab, which can be found in Table 1. Looking at those same loops, but using the calculated voltages, you get the following equations: 8.47+3.66-12=0, 8.47+4.36-12=0, and 8.47+3.53-12=0. The differences in these are 0.13, 0.83, and 0, respectively. Since our value for V<sub>4</sub> was within tolerance, it is more likely that this larger difference is due to the value we measured for the I<sub>4</sub>. 

To find the power delivered by the power supply and the power dissipated by each resistor, we used the following relationships: P=IV=V<sup>2</sup>/R=I<sup>2</sup>/R. We found the total power dissipated to be 0.021 W, while the power delivered was found to be 0.0218 W. The power delivered by the power supply and the total power dissipated are nearly equal. 

To calculate R<sub>TH</sub>, V<sub>TH</sub>, and I<sub>N</sub>, you have to use circuit analysis. To calculate V<sub>TH</sub>, you identify the terminals, remove the load, and can then find the open-circuit voltage, which we found to be 9.53 volts. This is in agreement with our measured value. To calculate I<sub>N</sub>,you identify the terminals, remove the load, and then short the terminals. You can then use Ohm's Law to calculate the current, which we found to be 2.52 mA. This also agrees with our measured value. To findR<sub>TH</sub>,you identify the terminals, remove the voltage source, and then calculate the equivalent resistance. We found this to be 3.79 kΩ, which agrees with our measured value. 


# Conclusion

To summarize, our goal was to confirm Kirchoff's Voltage Law, Kirchhoff's Current Law, and Thevenin, Norton, and superposition theorems by comparing our measured values with our calculated values. The calculated values were found using the laws and theorems mentioned above, as well as the resistor values we measured. With the exception of our V<sub>4</sub>, all of our measured and calculated voltages agreed with each other. We were also practicing our soldering skills by soldering together a series circuit. We did feel as though the soldering tutorial video aligned with the actual steps to solder successfully, so in future labs a different video or other instructions could be used.