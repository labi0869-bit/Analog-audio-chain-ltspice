# Analog Audio Signal Processing Circuit

A three-stage analog audio system designed and simulated in **LTspice**. It takes a **real microphone recording**, cleans it up with a band-pass filter, amplifies it with a **2N2222 common-emitter stage**, and shapes it with an **op-amp stage**. The result is written back out as a playable `.wav` file.

![Full circuit schematic](images/schematic.png)

---

## Key Results

| Parameter | Value |
|---|---|
| Overall gain | **63.3 dB** |
| Bandwidth | **1.61 kHz** |
| Amplifier transistor | 2N2222 (NPN BJT), common emitter |
| Input | Real audio (`input.wav`) |
| Output | Processed audio (`amplified.wav`, 16-bit, 48 kHz) |
| Analysis | Transient (20 s) |

---
## Project Files Link : https://www.linkedin.com/safety/go/?url=https%3A%2F%2Flnkd.in%2FgYhE3uC5&urlhash=5_W0&mt=IQv9u_AIrH_FVDwM0SjZqZK884vbcSg3M4jrD4vFzMdzsek38Y5z0kOUaSdJas4VvpeVLI73jztBrqJKqA-lbIFysn6EbDL3OTi4IkXdoUAp1oTutpblxBYyUXGWrlBF0vGBqoLWkKlU7p11ltiueWoDhrbRStmvcMGAg7PzKKGdqBcaYr2ZfYEGpQfucRluhrASUD-9GkX6hYEI65sEyqo&isSdui=true&lipi=urn%3Ali%3Apage%3Ad_flagship3_profile_creator_profile_all_content_view%3Bo%2FlOD3lSQ26pAbhJ0vlbgg%3D%3D

## Signal Chain

```
Microphone ──► Band-Pass Filter ──► BJT CE Amplifier ──► Op-Amp Stage ──► Output (.wav)
  (V1)          (C1 R1 / R2 C2)       (Q1, 2N2222)          (U1)
```

### 1. Band-Pass Filter
Conditions the raw microphone signal and removes unwanted low- and high-frequency noise.

| Section | Components | Corner frequency (calculated) |
|---|---|---|
| High-pass | C1 = 400 nF, R1 = 0.5 kΩ | f<sub>L</sub> = 1/(2πR1C1) ≈ **796 Hz** |
| Low-pass | R2 = 3 kΩ, C2 = 35 nF | f<sub>H</sub> = 1/(2πR2C2) ≈ **1.52 kHz** |

C3 (10 µF) couples the filtered signal into the amplifier and blocks DC.

### 2. BJT Common-Emitter Amplifier (2N2222)
The main gain stage, using voltage-divider bias for a stable operating point.

| Component | Value | Role |
|---|---|---|
| V2 | 15 V | Supply |
| R3 / R4 | 47 kΩ / 10 kΩ | Voltage-divider base bias |
| R5 | 2.2 kΩ | Collector load |
| R6 | 500 Ω | Emitter resistor for thermal and bias stability |
| C5 | 22 µF | Emitter bypass to get full AC gain |
| C4 | 3.3 µF | Output coupling capacitor |

**DC operating point (hand calculation):**
- V<sub>B</sub> = 15 × 10k / (47k + 10k) ≈ **2.63 V**
- I<sub>E</sub> ≈ (2.63 − 0.7) / 500 ≈ **3.9 mA**
- V<sub>C</sub> ≈ 15 − 3.9 mA × 2.2k ≈ **6.5 V**, which keeps Q1 in the active region with room to swing

### 3. Operational Amplifier Stage
Gives final gain and shapes the signal. It runs on **±5 V** supplies (V3, V4).

| Component | Value | Role |
|---|---|---|
| R9 | 1 kΩ | Input resistor |
| R8 | 100 kΩ | Feedback resistor (R8/R9 = 100) |
| R7 | 1.334 kΩ | Resistor at the non-inverting input |

---

## Simulating with Real Audio

LTspice can use a `.wav` file as a voltage source and save any node as a `.wav` file, so you can **listen** to the result of the simulation:

| Directive | Purpose |
|---|---|
| `wavefile=input.wav` | V1 plays the microphone recording into the circuit |
| `.tran 20` | 20-second transient simulation |
| `.wave "amplified.wav" 16 48k V(Vout)` | Saves node `Vout` as a 16-bit, 48 kHz audio file |

### Transient Result: Input vs Output
![Transient response: V(vin) vs V(vout)](images/transient_vin_vout.png)

The **blue** trace is the microphone input `V(vin)`, a small signal of a few hundred millivolts. The **green** trace is the amplified output `V(vout)`, which swings several volts over the roughly 16 s recording, so the amplification is clearly visible.

The output has flat tops at about **+3 V** and **−5.3 V**. This shows the louder parts of the recording are **clipping**, meaning the gain is high enough to drive the stage to its voltage limits. Lowering the gain or the input level would give a cleaner, undistorted output.

---

## How to Run
1. Install [LTspice](https://www.analog.com/en/resources/design-tools-and-calculators/ltspice-simulator.html) (free)
2. Download this repo and put `input.wav` in the same folder as the `.asc` file
3. Open the schematic from `ltspice/` and click **Run**
4. Probe the nodes to see waveforms, then play `amplified.wav` to hear the output

---

## What I Learned
- Hands-on **transistor biasing**: choosing the divider, emitter and collector resistors for a stable Q-point
- How **filter corner frequencies** shape the passband
- How **multi-stage amplification** adds gain and how stages load each other
- Using LTspice's audio-file input and output to test the circuit with a real signal

## Future Work
- Reduce the gain or add automatic gain control (AGC) to stop clipping on loud passages
- Widen the passband toward the full audio range (20 Hz – 20 kHz)
- Build the circuit on a breadboard and compare the measurements with the simulation

---

## Repository Structure
```
├── ltspice/     # LTspice schematic (.asc)
├── audio/       # input.wav and amplified.wav
├── images/      # Schematic and waveform screenshots
└── README.md
```

## Author
**Abilash H** ([LinkedIn](https://www.linkedin.com/in/abilash-h-vitc)), 3rd Semester project, ECE, VIT Chennai
