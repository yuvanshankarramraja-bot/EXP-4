# EXPERIMENT NO. 4 – HALF WAVE AND FULL WAVE BRIDGE RECTIFIERS

| Name: YUVAN SHANKAR RAM K R  | | Reg. No.: 26017383  | |
|---|---|---|---|
| Date:25-11-2026 | | Batch / Section: 26ODJ121  | |

---

## AIM

To study the half wave and full wave bridge rectifiers with and without filter and to observe their input and output waveforms using Proteus.

## COMPONENTS AND EQUIPMENT REQUIRED

| S. No. | Components / Equipment |
|:---:|:---|
| 1 | Diodes |
| 2 | Resistor (load) |
| 3 | Capacitors (filter) |
| 4 | Step-down transformer |
| 5 | Voltmeter |
| 6 | Ammeter |
| 7 | Breadboard |
| 8 | CRO |
| 9 | Connecting wires |
| 10 | Simulation software – Proteus Design Suite |

## THEORY

A rectifier changes AC to DC and is an essential part of a power supply. The unique property of a diode, permitting current to flow in only one direction, is utilised in rectifiers.

### Half wave rectifier

Mains supply is applied to the primary of the step-down transformer. All the positive half cycles of the stepped-down AC supply pass through the diode and all the negative half cycles are eliminated. The peak value of the output voltage is less than the peak value of the input voltage by about 0.6 V because of the voltage drop across the diode. For a half wave rectifier, **Vrms = Vm/2** and **Vdc = Vm/π**, where Vrms is the RMS value of the output, Vdc is the average value of the output and Vm is the peak value of the output.

### Full wave bridge rectifier

During the positive half cycle of the secondary voltage, diodes D1 and D3 are forward biased and D2 and D4 are reverse biased, so current flows through the secondary winding, D1, the load resistor and D3. During the negative half cycle, D2 and D4 are forward biased and D1 and D3 are reverse biased, so current flows through the secondary winding, D2, the load resistor and D4. In both half cycles the current through the load resistor is in the same direction. The peak output voltage is less than the peak input voltage by about 1.2 V due to the drop across two diodes. For a full wave bridge rectifier, **Vrms = Vm/√2** and **Vdc = 2Vm/π**.

### Filters

All rectifier outputs contain a considerable amount of ripple in addition to the DC component. To remove the AC components, a filter is connected at the output of the rectifier. Capacitor input, choke input, RC, CRC, LC and CLC filters are commonly used; the capacitor input filter is the simplest and cheapest. A high-value capacitor C is connected in shunt with the load resistor RL. The capacitor charges to the peak voltage when a half cycle appears at the output. After the peak, the capacitor discharges slowly through RL, since the diode is reverse biased by the capacitor voltage. Before the capacitor voltage drops substantially, the next output cycle arrives and the capacitor recharges to the peak.

## PROCEDURE

1. Wire up the half wave rectifier circuit without capacitor after testing all the components.
2. Switch on the mains supply. Observe the transformer secondary voltage waveform and the output voltage waveform across the load resistor simultaneously on the CRO.
3. Connect the capacitor filter across the load and observe the waveforms. Repeat for different capacitor values.
4. Repeat the above steps for the full wave bridge rectifier.
5. Simulate both rectifiers, with and without filter, in Proteus and capture the input and output waveforms on the virtual oscilloscope.

## CIRCUIT DIAGRAMS

### Half wave rectifier without filter

<img width="1600" height="1214" alt="WhatsApp Image 2026-12-04 at 8 42 32 PM" src="https://github.com/user-attachments/assets/d42e7718-dd68-4fa6-82fb-08278aa133fa" />



**Figure 1:** Half wave rectifier without filter

### Half wave rectifier with filter

<img width="1600" height="1218" alt="WhatsApp Image 2026-12-04 at 8 42 32 PM (1)" src="https://github.com/user-attachments/assets/410d7e82-9710-46ca-a0d6-d3983212ae2b" />


**Figure 2:** Half wave rectifier with filter

TABULATION:
<img width="1600" height="995" alt="image" src="https://github.com/user-attachments/assets/2209a1ce-173e-45a5-b714-c28e78d77759" />

### Full wave bridge rectifier without filter

<img width="1600" height="1231" alt="image" src="https://github.com/user-attachments/assets/0b977988-33b8-4c9a-b5de-bc436ca557fe" />


**Figure 3:** Full wave bridge rectifier without filter

### Full wave bridge rectifier with filter

<img width="1600" height="1180" alt="image" src="https://github.com/user-attachments/assets/5c4a2fe5-7910-48a4-95c7-4da86de74703" />

**Figure 4:** Full wave bridge rectifier with filter
TABULATION:

<img width="1600" height="840" alt="image" src="https://github.com/user-attachments/assets/0611cd4b-fa89-4452-b3e1-a46cac15a78e" />

## SIMULATION AND WAVEFORMS USING PROTEUS

Build each rectifier in Proteus, with and without the capacitor filter. Use the virtual oscilloscope to display the input (secondary) and output waveforms together, and paste the screenshots below.

### Half wave rectifier without filter – waveform
<img width="1042" height="738" alt="1" src="https://github.com/user-attachments/assets/34d31cb8-ea99-4ec9-b5d7-57842019da0c" />

<img width="772" height="497" alt="5" src="https://github.com/user-attachments/assets/96ee23d1-87bc-47bb-9e7a-aa3e37971102" />


**Figure 5:** Proteus waveform – half wave rectifier without filter

### Half wave rectifier with filter – waveform
<img width="942" height="733" alt="2" src="https://github.com/user-attachments/assets/72399b84-acc7-49bb-922c-aeab93947d34" />

<img width="783" height="501" alt="6" src="https://github.com/user-attachments/assets/1cfe0d1d-c911-460b-8c7c-27a0114d434a" />

<img width="1600" height="1221" alt="image" src="https://github.com/user-attachments/assets/b3c027f3-c897-437a-a9e6-7c5a9ec6fffb" />

**Figure 6:** Proteus waveform – half wave rectifier with filter

### Full wave bridge rectifier without filter – waveform
<img width="830" height="488" alt="3" src="https://github.com/user-attachments/assets/35d806fc-4ff6-4fc9-ae89-c274e395b517" />


<img width="786" height="487" alt="7" src="https://github.com/user-attachments/assets/4c6bb610-4ed1-4605-aebb-8e59103953cd" />


**Figure 7:** Proteus waveform – full wave bridge rectifier without filter

### Full wave bridge rectifier with filter – waveform
<img width="582" height="769" alt="image" src="https://github.com/user-attachments/assets/e9b27e63-1157-4842-b7de-a2074035f8c5" />


<img width="778" height="495" alt="8" src="https://github.com/user-attachments/assets/bba4c16e-0976-42c4-9f46-40c74107afe3" />

<img width="1600" height="1200" alt="image" src="https://github.com/user-attachments/assets/87bd917f-f0dd-4d3e-a58a-bf63e92ba42e" />


**Figure 8:** Proteus waveform – full wave bridge rectifier with filter

## FORMULAE

### A. Half wave rectifier

- Average (DC) voltage: **Vdc = Vm / π**
- Average (DC) current: **Idc = Im / π**
- RMS voltage: **Vrms = Vm / 2**
- RMS current: **Irms = Im / 2**
- Ripple factor: **γ = √[(Vrms / Vdc)² − 1] = 1.21**
- Rectification efficiency: **η = Pdc / Pac × 100 = (Idc² RL) / (Irms² RL) × 100 = 40.6 %**
- Form factor: **FF = Vrms / Vdc = 1.57**
- Peak factor: **PF = Vm / Vrms = 2**
- Peak inverse voltage: **PIV = Vm**

### B. Full wave bridge rectifier

- Average (DC) voltage: **Vdc = 2Vm / π**
- Average (DC) current: **Idc = 2Im / π**
- RMS voltage: **Vrms = Vm / √2**
- RMS current: **Irms = Im / √2**
- Ripple factor: **γ = √[(Vrms / Vdc)² − 1] = 0.482**
- Rectification efficiency: **η = Pdc / Pac × 100 = (Idc² RL) / (Irms² RL) × 100 = 81.2 %**
- Form factor: **FF = Vrms / Vdc = 1.11**
- Peak factor: **PF = Vm / Vrms = √2 = 1.414**
- Peak inverse voltage: **PIV = Vm**

### C. With capacitor filter

- Half wave: **γ = 1 / (2√3 f C RL)**
- Full wave bridge: **γ = 1 / (4√3 f C RL)**

### D. Regulation

- **% Regulation = (VNL − VFL) / VFL × 100**

Vm – peak output voltage; Im – peak load current (Im = Vm / RL); RL – load resistance; f – supply frequency (50 Hz); C – filter capacitance; VNL – no-load voltage; VFL – full-load voltage.

## RESULT

Thus, the input and output waveforms of the half wave and full wave bridge rectifiers with and without filter were observed using Proteus.
