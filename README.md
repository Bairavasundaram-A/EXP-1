## EXPERIMENT NO. 1 – VERIFICATION OF KIRCHHOFF'S LAWS

| **Name:** |BAIRAVASUNDARAM A | **Reg. No.:** |26018731|
|---|---|---|---|
| **Date:** |20-11-2026| **Batch / Section:** |260DJ084 |

---

## AIM

a. To verify Kirchhoff's Voltage Law (KVL) for the given circuit.

b. To verify Kirchhoff's Current Law (KCL) for the given circuit.

## APPARATUS REQUIRED

| S. No. | Component | Range / Rating | Quantity |
|:---:|:---:|:---:|:---:|
| 1 | Resistor | 1 kΩ | 3 |
| 2 | DC Voltmeter | 0–30 V | 3 |
| 3 | DC Ammeter | 0–0.2 A | 3 |
| 4 | Breadboard | — | 1 |
| 5 | Regulated Power Supply (RPS) | 0–30 V | 1 |
| 6 | Connecting wires | As required | As required |
| 7 | Simulation software | Proteus Design Suite | 1 |

## THEORY

**Kirchhoff's Voltage Law (KVL):** The algebraic sum of all voltage rises and voltage drops around any closed loop in an electrical circuit is zero.

**Kirchhoff's Current Law (KCL):** The algebraic sum of currents at any node is zero. In other words, the total current entering a node is equal to the total current leaving the node.

## PROCEDURE

### A. Verification of KVL

1. Connect the circuit as shown in the KVL circuit diagram.
2. Ensure that the RPS output is set to zero volts before switching it on.
3. Check that all meters are correctly connected and set to their zero positions.
4. Switch on the RPS and gradually set the required input voltage within the specified range.
5. Measure and record the voltage across each resistor using the voltmeters.
6. Repeat the measurements for different input-voltage values and tabulate the readings.

### B. Verification of KCL

7. Connect the circuit as shown in the KCL circuit diagram.
8. Ensure that the RPS output is set to zero volts before switching it on.
9. Check that all meters are correctly connected and set to their zero positions.
10. Switch on the RPS and gradually set the required input voltage within the specified range.
11. Measure and record the current in each branch using the ammeters.
12. Repeat the measurements for different input-voltage values and tabulate the readings.

## CIRCUIT DIAGRAMS

### A. KVL circuit diagram


<img width="973" height="512" alt="Screenshot 2026-12-05 225121" src="https://github.com/user-attachments/assets/baa8cd27-4efa-446e-8fae-29ab8e0c1e84" />

<img width="1600" height="1204" alt="image" src="https://github.com/user-attachments/assets/c2142a40-4aa8-4777-8f40-143606aa711c" />

**Figure 1:** KVL verification circuit

### B. KCL circuit diagram

<img width="1600" height="1204" alt="image" src="https://github.com/user-attachments/assets/7a64f833-b8b7-45e2-a95e-7139a0e842bb" />

<img width="1600" height="1204" alt="image" src="https://github.com/user-attachments/assets/3155d18f-1fac-4d64-86cb-7f8b5e8e2dca" />


**Figure 2:** KCL verification circuit

## SIMULATION USING PROTEUS

Build the KVL and KCL circuits in Proteus using the same resistor values and supply voltage as the hardware circuit. Place DC voltmeters and DC ammeters from the Virtual Instruments mode, run the simulation, and paste a screenshot showing the meter readings for each circuit.

### A. KVL simulation
<img width="973" height="512" alt="Screenshot 2026-12-05 225121" src="https://github.com/user-attachments/assets/e5c74a14-b7b3-4cfe-96e5-298324d21a4f" />


**Figure 3:** Proteus simulation of KVL circuit

### B. KCL simulation

<img width="1012" height="532" alt="Screenshot 2026-12-05 225136" src="https://github.com/user-attachments/assets/e1ac93e8-aa24-430b-b913-40ac9221c4bc" />

**Figure 4:** Proteus simulation of KCL circuit

## OBSERVATION AND TABULATION

### A. KVL – Voltage measurements

<img width="555" height="280" alt="Screenshot 2026-12-05 230714" src="https://github.com/user-attachments/assets/076a1341-1487-4edb-83b0-b1d179b21895" />

### B. KCL – Current measurements
<img width="451" height="138" alt="Screenshot 2026-12-05 230720" src="https://github.com/user-attachments/assets/d3778540-5426-4dcf-9eed-eb3c12ea59c7" />


## CALCULATIONS

### A. KVL

According to KVL, **Vs = VR1 + VR2 + VR3**.

Substitute the observed values and verify that the algebraic sum of the voltage drops is approximately equal to the supply voltage.

<img width="1599" height="1255" alt="image" src="https://github.com/user-attachments/assets/a6b0c1f9-2674-4fcf-9191-67f6749b233f" />
<img width="1600" height="540" alt="image" src="https://github.com/user-attachments/assets/d38660b7-82bd-49f8-a839-c0f05f3ca2ee" />

**Figure 5:** KVL calculation

### B. KCL

According to KCL, **It = I1 + I2 + I3**.

Substitute the observed values and verify that the total current entering the node is approximately equal to the sum of the branch currents.
<img width="1600" height="1390" alt="image" src="https://github.com/user-attachments/assets/92e6d28c-eace-48ef-87ad-1ff2309944e7" />
<img width="1600" height="897" alt="image" src="https://github.com/user-attachments/assets/af0b2956-94ce-44c9-8638-c88520ab0091" />


 
**Figure 6:** KCL calculation

## RESULT

Thus, Kirchhoff's Voltage Law (KVL) and Kirchhoff's Current Law (KCL) were verified experimentally and through Proteus simulation for the given circuits.
