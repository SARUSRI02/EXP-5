# EXPERIMENT NO. 5 – ZENER DIODE AS VOLTAGE REGULATOR

| **Name:** | | **Reg. No.:** | |
|---|---|---|---|
| **Date:** | | **Batch / Section:** | |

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


<img width="1182" height="806" alt="Screenshot 2026-12-07 131532" src="https://github.com/user-attachments/assets/2cdb144e-7835-4c67-8d1d-7fe9cd461c4e" />


**Figure 1:** Zener voltage regulator – line regulation

### B. Load regulation

<img width="1051" height="596" alt="Screenshot 2026-12-07 131616" src="https://github.com/user-attachments/assets/3526f9d4-06c8-4a76-aece-6d7c3102266f" />


**Figure 2:** Zener voltage regulator – load regulation

## SIMULATION USING PROTEUS

Build the Zener regulator circuit in Proteus using the 1N4735A, the series resistor and the load. Vary the input voltage (line regulation) and the load resistance (load regulation), and paste screenshots showing the meter readings.

### A. Line regulation – simulation

<img width="1045" height="380" alt="Screenshot 2026-12-07 124657" src="https://github.com/user-attachments/assets/16aa31fa-69ba-412c-86d5-69ef909cb087" />

**Figure 3:** Proteus simulation – line regulation

### B. Load regulation – simulation

<img width="1047" height="352" alt="Screenshot 2026-12-07 124711" src="https://github.com/user-attachments/assets/03f965f7-f064-44a6-8477-48128b83c83f" />

**Figure 4:** Proteus simulation – load regulation

## TABULATION

### A. Line regulation (RL = ________ Ω, constant)
<img width="968" height="580" alt="Screenshot 2026-12-07 133027" src="https://github.com/user-attachments/assets/6d0b972c-5398-4145-9d96-9bc75dbc2e83" />


### B. Load regulation (Vin = ________ V, constant; VNL = ________ V)
<img width="943" height="568" alt="Screenshot 2026-12-07 133044" src="https://github.com/user-attachments/assets/de1f6710-f9cf-4950-a157-06d206eb0cbf" />


## FORMULAE

- **% Line regulation = (ΔVo / ΔVin) × 100**
- **% Load regulation = (VNL − VFL) / VFL × 100**
- **Series resistance Rs = (Vin − Vz) / (Iz + IL)**

ΔVo – change in output voltage; ΔVin – change in input voltage; VNL – no-load output voltage; VFL – full-load output voltage; Vz – Zener voltage; Iz – Zener current; IL – load current.

## MODEL GRAPH

### A. Line regulation (Vin vs Vo)

<img width="1045" height="532" alt="Screenshot 2026-12-07 132429" src="https://github.com/user-attachments/assets/8d8c6c6b-8695-4044-9107-f0305f56a002" />


**Figure 5:** Line regulation characteristics

### B. Load regulation (RL vs Vo)

<img width="1007" height="477" alt="Screenshot 2026-12-07 132441" src="https://github.com/user-attachments/assets/0c7167f0-3b17-4ff7-9b8b-16d474021718" />


**Figure 6:** Load regulation characteristics

## RESULT

Thus, the Zener diode was used as a voltage regulator, and its line regulation and load regulation characteristics were obtained.
