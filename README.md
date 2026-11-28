## EXPERIMENT NO. 1 – VERIFICATION OF KIRCHHOFF'S LAWS

| **Name:** |Gowsalya M | **Reg. No.:** | 26019405 |
|---|---|---|---|
| **Date:** |28/11/2026| **Batch / Section:** |1-year IT |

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

<img width="874" height="486" alt="WhatsApp Image 2026-11-28 at 8 26 58 PM" src="https://github.com/user-attachments/assets/9547238e-5742-4ab8-b057-40761c52041d" />

**Figure 1:** KVL verification circuit

### B. KCL circuit diagram
<img width="902" height="613" alt="image" src="https://github.com/user-attachments/assets/968ec7f8-d6ee-48f9-83fc-2b5e9fb655f3" />

**Figure 2:** KCL verification circuit

## SIMULATION USING PROTEUS

Build the KVL and KCL circuits in Proteus using the same resistor values and supply voltage as the hardware circuit. Place DC voltmeters and DC ammeters from the Virtual Instruments mode, run the simulation, and paste a screenshot showing the meter readings for each circuit.

### A. KVL simulation

<img width="792" height="529" alt="image" src="https://github.com/user-attachments/assets/b42a9316-3ad1-436a-85a8-4fc73f0581bf" />


**Figure 3:** Proteus simulation of KVL circuit

### B. KCL simulation

<img width="890" height="563" alt="image" src="https://github.com/user-attachments/assets/9384b236-b40e-43ed-8723-a50c72246243" />

**Figure 4:** Proteus simulation of KCL circuit

## OBSERVATION AND TABULATION

### A. KVL – Voltage measurements

| S. No. | Supply voltage Vs (V) | VR1 (V) | VR2 (V) | VR3 (V) | VR1 + VR2 + VR3 (V) |
|:---:|:---:|:---:|:---:|:---:|:---:|
| Theoritical |60V|10V|20V|30V|60V|
| Practical |60V|10V|20V|30V|60V|

### B. KCL – Current measurements

| S. No. |Total current It (A) | Branch current I1 (A) | Branch current I2 (A)| I1 + I2 + I3 (A) |
|:---:|:---:|:---:|:---:|:---:|:---:|:---:|
| Theoritical |1.6A|1.2A|2.4A|5.2A|
| Practical |1.6A|1.2A|1.2A|5.2A|

## CALCULATIONS

### A. KVL

According to KVL, **Vs = VR1 + VR2 + VR3**.

Substitute the observed values and verify that the algebraic sum of the voltage drops is approximately equal to the supply voltage.


<img width="488" height="446" alt="image" src="https://github.com/user-attachments/assets/8dee4492-0857-4018-a626-2f9dcdfcc133" />

<img width="519" height="206" alt="image" src="https://github.com/user-attachments/assets/601e9381-c92d-48d5-92fd-5ea83ea4d21a" />

**Figure 5:** KVL calculation

### B. KCL

According to KCL, **It = I1 + I2 + I3**.
Substitute the observed values and verify that the total current entering the node is approximately equal to the sum of the branch currents.

<img width="437" height="428" alt="image" src="https://github.com/user-attachments/assets/a20930fe-a0cc-4736-996f-66ec81cbb094" />

<img width="374" height="423" alt="image" src="https://github.com/user-attachments/assets/26cffb06-79bc-405f-81cb-093290df5035" />

**Figure 6:** KCL calculation

## RESULT

Thus, Kirchhoff's Voltage Law (KVL) and Kirchhoff's Current Law (KCL) were verified experimentally and through Proteus simulation for the given circuits.
