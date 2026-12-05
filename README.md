## EXPERIMENT NO. 1 – VERIFICATION OF KIRCHHOFF'S LAWS

| **Name:** | J Shyam Sundar | **Reg. No.:** | 26004326 |
|---|---|---|---|
| **Date:** | 05-12-2026 | **Batch / Section:** | 19EE305-26ODJ102 |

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

<img width="878" height="600" alt="image" src="https://github.com/user-attachments/assets/59a64b20-e901-4d42-8246-f5f64a8cac96" />


**Figure 1:** KVL verification circuit

### B. KCL circuit diagram

<img width="880" height="657" alt="image" src="https://github.com/user-attachments/assets/49b11e95-d801-4ebc-8179-89d6bec7cece" />


**Figure 2:** KCL verification circuit

## SIMULATION USING PROTEUS

Build the KVL and KCL circuits in Proteus using the same resistor values and supply voltage as the hardware circuit. Place DC voltmeters and DC ammeters from the Virtual Instruments mode, run the simulation, and paste a screenshot showing the meter readings for each circuit.

### A. KVL simulation

<img width="751" height="360" alt="image" src="https://github.com/user-attachments/assets/e6e71ae7-da22-4be8-95e8-8498bab98dc1" />


**Figure 3:** Proteus simulation of KVL circuit

### B. KCL simulation

<img width="747" height="365" alt="image" src="https://github.com/user-attachments/assets/53d25b27-b570-49fc-bfb4-d5e6d173d37c" />


**Figure 4:** Proteus simulation of KCL circuit

## OBSERVATION AND TABULATION

### A. KVL – Voltage measurements

<img width="876" height="337" alt="image" src="https://github.com/user-attachments/assets/c742b9f5-b61c-455d-97cc-d0f722311fea" />


### B. KCL – Current measurements

<img width="867" height="345" alt="image" src="https://github.com/user-attachments/assets/cd4e6a08-fd22-4efd-a2b5-86b441285928" />


## CALCULATIONS

### A. KVL

According to KVL, **Vs = VR1 + VR2 + VR3**.

Substitute the observed values and verify that the algebraic sum of the voltage drops is approximately equal to the supply voltage.

<img width="1322" height="722" alt="image" src="https://github.com/user-attachments/assets/23d38e17-fb11-40f9-8f15-01cb9bd246f5" />
<img width="1052" height="360" alt="image" src="https://github.com/user-attachments/assets/0a7e0112-69ea-4403-9f4f-8dc3c5a92577" />



**Figure 5:** KVL calculation

### B. KCL

According to KCL, **It = I1 + I2 + I3**.

Substitute the observed values and verify that the total current entering the node is approximately equal to the sum of the branch currents.

<img width="1066" height="768" alt="image" src="https://github.com/user-attachments/assets/4905a5e7-11f6-4b52-8873-aa1d0c57850a" />
<img width="966" height="555" alt="image" src="https://github.com/user-attachments/assets/6f026c98-068d-42ab-bb50-3f63cd8ee8e6" />


**Figure 6:** KCL calculation

## RESULT
Thus, the kirchhoff's voltage law and kirchhoff's current law has been verified successfully.
