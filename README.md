# EXPERIMENT NO. 5 – ZENER DIODE AS VOLTAGE REGULATOR

| **Name:** | YASHVANDAN K | **Reg. No.:** | 212225100060 |
|---|---|---|---|
| **Date:** |05-12-26 | **Batch / Section:** | 26OD2248|

---

## AIM

To study the Zener diode as a voltage regulator and to obtain its line regulation and load regulation characteristics.

## APPARATUS REQUIRED

| S. No. | Name of the apparatus | Range | Quantity |
|:---:|:---:|:---:|:---:|
| 1 | Zener diode | 1N4735A | 1 |
| 2 | Resistors | 1 kΩ, 10 kΩ | 1 each |
| 3 | Regulated power supply | (0–30) V DC | 1 |
| 4 | Breadboard | — | 1 |
| 5 | Digital ammeter | (0–200) mA | 1 |
| 6 | Digital voltmeter | (0–20) V DC | 1 |
| 7 | Decade resistance box (load RL) | — | 1 |
| 8 | Connecting wires | — | As required |
| 9 | Simulation software | Proteus Design Suite | 1 |

## THEORY

A Zener diode is a heavily doped p-n junction diode, specially made to operate in the breakdown region. When reverse biased beyond a particular voltage, called the Zener breakdown voltage (Vz), it starts conducting heavily. Once it conducts, it maintains an almost constant voltage across its terminals whatever the current through it, i.e. it has a very low dynamic resistance. A series resistor Rs is connected to limit the current, since a high current can permanently damage the device.

In a Zener voltage regulator, the Zener diode is connected in reverse bias in parallel with the load, and the series resistor Rs is connected between the supply and the load. Any change in input voltage or load current changes the Zener current, while the output voltage across the load stays nearly constant at Vz.

**Line regulation:** the ability of the regulator to keep the output voltage constant when the input voltage varies, with the load kept constant.

**Load regulation:** the ability of the regulator to keep the output voltage constant when the load resistance (load current) varies, with the input voltage kept constant.

## PRECAUTIONS

1. While doing the experiment, do not exceed the ratings of the Zener diode; this may damage the diode.
2. Connect the voltmeter and ammeter in correct polarities as shown in the circuit diagram.
3. Do not switch ON the power supply unless the circuit connections have been checked as per the circuit diagram.

## PROCEDURE

### A. Line regulation

1. Connections are made as per the line regulation circuit diagram, with a fixed load resistance RL.
2. Vary the regulated power supply (input) voltage Vin in steps.
3. For each input voltage, note the output voltage Vo across the load and tabulate the readings.
4. Plot a graph of input voltage Vin (x-axis) versus output voltage Vo (y-axis).

### B. Load regulation

1. Connections are made as per the load regulation circuit diagram.
2. Set the input voltage Vin to a constant value above the Zener voltage.
3. Note the no-load output voltage VNL with the load disconnected.
4. Connect the load and vary the load resistance RL in steps; note the output voltage Vo for each value and tabulate the readings.
5. Plot a graph of load resistance RL (x-axis) versus output voltage Vo (y-axis).

## CIRCUIT DIAGRAM

### A. Line regulation

<img width="1079" height="437" alt="WhatsApp Image 2026-12-05 at 07 34 16" src="https://github.com/user-attachments/assets/bfc04eb1-2da7-4e7f-867e-dcedb97a5058" />

**Figure 1:** Zener voltage regulator – line regulation

### B. Load regulation

<img width="997" height="416" alt="WhatsApp Image 2026-12-05 at 07 34 16 (1)" src="https://github.com/user-attachments/assets/8605e4d8-256c-4429-b7ac-e7097bd07759" />


**Figure 2:** Zener voltage regulator – load regulation

## SIMULATION USING PROTEUS

Build the Zener regulator circuit in Proteus using the 1N4735A, the series resistor and the load. Vary the input voltage (line regulation) and the load resistance (load regulation), and paste screenshots showing the meter readings.

### A. Line regulation – simulation

<img width="1465" height="886" alt="WhatsApp Image 2026-12-05 at 07 31 48" src="https://github.com/user-attachments/assets/28c81bd9-b7e7-4ecf-b2e7-37ca46f69c66" />


**Figure 3:** Proteus simulation – line regulation

### B. Load regulation – simulation

<img width="1465" height="886" alt="WhatsApp Image 2026-12-05 at 07 31 48 (1)" src="https://github.com/user-attachments/assets/2ed7666f-2866-4865-b09d-77a7e08110ec" />

**Figure 4:** Proteus simulation – load regulation

## TABULATION

### A. Line regulation (RL = 10 Ω, constant)

| S. No. | Input voltage Vin (V) | Output voltage Vo (V) |
|:---:|:---:|:---:|
| 1 |12V | 6.29V|
| 2 |13V |6.29V |
| 3 |14V |6.30V |
| 4 |15V |6.30V |
| 5 |16V | 6.30V|
| 6 |17V |6.31V |


### B. Load regulation (Vin = 12V V, constant)

| S. No. | Load resistance RL (Ω) | Output voltage Vo (V) |
|:---:|:---:|:---:|
| 1 |100 |6.25 |
| 2 |200 |6.26 |
| 3 |300 |6.27 |
| 4 |400 |6.28 |
| 5 |500 |6.28 |
| 6 |600 |6.28 |


## FORMULAE

- **% Line regulation = (ΔVo / ΔVin) × 100**
- **% Load regulation = (VNL − VFL) / VFL × 100**
- **Series resistance Rs = (Vin − Vz) / (Iz + IL)**

ΔVo – change in output voltage; ΔVin – change in input voltage; VNL – no-load output voltage; VFL – full-load output voltage; Vz – Zener voltage; Iz – Zener current; IL – load current.

## MODEL GRAPH

### A. Line regulation (Vin vs Vo)

<img width="1600" height="1062" alt="WhatsApp Image 2026-12-06 at 22 25 45" src="https://github.com/user-attachments/assets/f2bfe870-cfff-4a12-a557-82fa40a37da8" />


**Figure 5:** Line regulation characteristics

### B. Load regulation (RL vs Vo)

<img width="1600" height="1482" alt="WhatsApp Image 2026-12-06 at 22 25 53" src="https://github.com/user-attachments/assets/e175287f-8952-43b3-b846-5c9052e036f5" />


**Figure 6:** Load regulation characteristics

## RESULT

Thus, the Zener diode was used as a voltage regulator, and its line regulation and load regulation characteristics were obtained.
