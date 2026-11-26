
# MOSFET Differential Amplifier Design and Analysis

### Electronics II — Analog Circuit Design Project

## Overview

This project focuses on the theoretical analysis, design, and simulation of MOSFET-based differential amplifiers.

The objective is to investigate the behavior of differential amplifier configurations, including resistive-load and active-load topologies, and evaluate their electrical characteristics.

The project combines analytical circuit calculations with LTspice simulations to examine differential gain, common-mode behavior, input and output resistance, and output voltage swing.

## Project Objectives

The main objectives of this project include:

- Designing MOSFET differential amplifier circuits.
- Determining transistor operating points.
- Analyzing differential-mode amplification.
- Investigating common-mode signal rejection.
- Calculating input and output resistances.
- Evaluating output voltage swing.
- Performing AC and transient simulations.
- Comparing analytical predictions with simulation results.

## Circuit Design

### 1. Resistive-Load Differential Amplifier

The first circuit consists of a MOSFET differential pair with resistive loads and a tail current source.

The circuit is designed to amplify differential input signals while suppressing common-mode signals.

The analysis includes:

- DC operating point calculations
- Transistor saturation conditions
- Drain current calculations
- Small-signal transconductance
- Differential voltage gain
- Common-mode gain
- Common-mode rejection ratio
- Input and output resistance
- Output voltage swing

### 2. Active-Load Differential Amplifier

The second configuration investigates a MOSFET differential amplifier using active transistor loads.

The circuit is analyzed to study the influence of active loading on voltage gain and amplifier performance.

Theoretical calculations are performed to determine suitable transistor operating conditions and estimate the circuit's small-signal characteristics.

## Theoretical Analysis

### Differential Voltage Gain

Differential voltage gain is defined as:

$$
A_d = \frac{V_{out}}{V_{id}}
$$

where:

- `Vout` is the output voltage.
- `Vid` is the differential input voltage.

For a differential input:

$$
V_{id}=V_{in1}-V_{in2}
$$

The voltage gain is evaluated using small-signal transistor models and verified through AC simulations.

### Common-Mode Gain

Common-mode signals are applied equally to both amplifier inputs.

$$
V_{in1}=V_{in2}=V_{CM}
$$

The common-mode gain is defined as:

$$
A_{CM}=\frac{V_{out}}{V_{CM}}
$$

An ideal differential amplifier completely rejects common-mode signals.

### Common-Mode Rejection Ratio

CMRR measures the ability of a differential amplifier to reject common-mode signals.

$$
CMRR=\left|\frac{A_d}{A_{CM}}\right|
$$

In decibels:

$$
CMRR_{dB}=20\log_{10}(CMRR)
$$

A higher CMRR indicates better common-mode rejection.

### Input Resistance

Input resistance is defined as:

$$
R_{in}=\frac{V_{in}}{I_{in}}
$$

The input resistance of MOSFET-based amplifier stages is typically high due to the insulated gate structure.

### Output Resistance

Output resistance is determined by analyzing the small-signal behavior of the circuit as observed from its output terminal.

$$
R_{out}=\frac{V_{test}}{I_{test}}
$$

### Output Voltage Swing

The output voltage swing is investigated by determining the voltage range over which the transistors remain in their intended operating regions.

The analysis considers:

- MOSFET saturation constraints
- Biasing conditions
- Supply voltage limitations
- Output signal distortion

## Simulation Methodology

All circuit simulations were performed using LTspice.

### DC Operating Point Analysis

DC analysis was used to verify:

- Drain-source voltages
- Gate-source voltages
- Transistor drain currents
- MOSFET operating regions

### AC Analysis

AC simulations were performed to investigate the frequency-domain behavior of the amplifier.

The main quantities evaluated include:

- Differential voltage gain
- Common-mode gain
- Frequency response
- Common-mode rejection

### Transient Analysis

Transient simulations were used to investigate the time-domain behavior of the circuits.

Sinusoidal input signals were applied to evaluate:

- Differential amplification
- Common-mode response
- Output waveform characteristics
- Signal distortion
- Output voltage swing

## Performance Evaluation

The following characteristics were investigated for the amplifier configurations:

| Parameter | Analysis |
|-----------|----------|
| DC Operating Point | Analytical and Simulation |
| Differential Gain | AC and Transient |
| Common-Mode Gain | AC and Transient |
| CMRR | Analytical and Simulation |
| Input Resistance | Circuit Analysis |
| Output Resistance | Circuit Analysis |
| Output Voltage Swing | Transient Simulation |

The results were used to examine the relationship between circuit topology, transistor biasing, and amplifier performance.

## Key Concepts Explored

- MOSFET Differential Pairs
- Resistive and Active Loads
- Small-Signal Circuit Modeling
- Differential-Mode Amplification
- Common-Mode Rejection
- MOSFET Biasing
- Input and Output Impedance
- Voltage Swing Limitations
- AC and Transient Analysis

## Tools and Technologies

- LTspice
- Analog Circuit Design
- MOSFET Small-Signal Models
- DC Operating Point Analysis
- AC Frequency Analysis
- Transient Simulation

## Key Takeaways

This project provided practical experience in analyzing and designing MOSFET differential amplifiers.

The main learning outcomes include:

1. Understanding the operation of MOSFET differential pairs.
2. Evaluating the influence of load configurations on amplifier behavior.
3. Applying small-signal models to calculate circuit parameters.
4. Investigating differential and common-mode responses.
5. Understanding the importance of transistor biasing and saturation conditions.
6. Using LTspice to verify theoretical calculations.

## Future Improvements

Potential extensions of this project include:

- Exploring additional active-load configurations.
- Improving differential voltage gain.
- Optimizing common-mode rejection.
- Investigating multistage amplifier architectures.
- Evaluating frequency compensation techniques.

## Author

**Parnia Parhizi**

Electrical Engineering Undergraduate

Electronics II — University Course Project
