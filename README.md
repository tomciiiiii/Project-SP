# Project-SP

Project SP began with a simple question:
What actually makes a sampler sound like a sampler?

Project SP is an open-source research project focused on understanding how classic digital samplers create their characteristic sound.
Rather than cloning a specific machine, the goal is to study and document every engineering decision involved in sampler design—from the analog input stage to the digital signal processing pipeline and audio output.
Every design choice will be explained, calculated, measured and documented.

---

## Reading Order

### Part I – Analog Input
1. Input Interface
2. Operational Amplifier
3. Input Protection
4. Gain Stage
5. Anti-Alias Filter

### Part II – Analog to Digital Conversion
6. Sample and Hold
7. ADC Introduction
8. SAR ADC
9. Quantization
10. Dither
11. Sampling Rate
12. Clock
13. Jitter

### Part III – Digital Domain
14. Digital Audio Memory
15. Sample Playback
16. Pitch Shifting
17. Interpolation

### Part IV – Back to Analog
18. DAC
19. Reconstruction Filter
20. Output Stage

---

## Mission

Build knowledge before building hardware.
The objective is not simply to reproduce a vintage sampler, but to understand:

- Analog audio front-end design
- Anti-alias filtering
- Sample & Hold circuits
- ADC architecture
- Memory organization
- Pitch algorithms
- DAC behaviour
- Reconstruction filters
- Output amplifier design
- DSP implementation
- System architecture

---

## Project Philosophy
> Understanding before implementation.

Every resistor.
Every capacitor.
Every filter.
Every algorithm.

If it exists in the design, there should be a reason for it.
Whenever possible, decisions will be supported by:

- Engineering calculations
- Measurements
- Datasheets
- Listening tests
- References to original service manuals

---
## Repository Structure

The repository is organized into three major domains:

- Theoretical knowledge
- Engineering research and mathematical verification
- Hardware and firmware implementation

The Engineering Notebook represents the central
design record of Project SP.

The theoretical documentation provides the scientific
and technical foundation, while the Engineering
Notebook documents the actual design process.

### Current Repository Structure

```text
Project-SP/
│
├── analog/
│   ├── 00_input/
│   │   ├── 01_Input_Interface.md
│   │   ├── 02_Operational_Amplifier.md
│   │   ├── 03_Input_Protection.md
│   │   ├── 04_Gain_Stage.md
│   │   └── 05_Anti_Alias_Filter.md
│   │
│   └── 01_conversion/
│       ├── 06_Sample_And_Hold.md
│       ├── 07_ADC_Introduction.md
│       ├── 08_SAR_ADC.md
│       ├── 09_Quantization.md
│       ├── 10_Dither.md
│       ├── 11_Sampling_Rate.md
│       ├── 12_Clock.md
│       └── 13_Jitter.md
│
├── digital/
│   ├── 14_Digital_Audio_Memory.md
│   ├── 15_Sample_Playback.md
│   ├── 16_Pitch_Shifting.md
│   └── 17_Interpolation.md
│
├── docs/
│   ├── 01_Design_Goals.md
│   ├── 01_System_Architecture.md
│   ├── 02_Project_Philosophy.md
│   └── 03_Roadmap.md
│
├── Engineering_Notebook/
│   ├── 001_Input_Stage.md
│   ├── 002_Input_Protection.md
│   └── 003_Input_Gain.md
│
├── hardware/
│   └── Project-SP/
│       ├── 01_Input_Stage.kicad_sch
│       ├── 02_Input_Gain.kicad_sch
│       ├── Project-SP.kicad_pcb
│       ├── Project-SP.kicad_pro
│       └── Project-SP.kicad_sch
│
├── output/
│   ├── 18_DAC.md
│   ├── 19_Reconstruction_Filter.md
│   └── 20_Output_Stage.md
│
├── .gitignore
├── LICENSE
└── README.md
```

Local application settings, temporary files
and repository maintenance files are omitted
from this overview.

### Planned Repository Extensions

```text
Project-SP/
│
├── hardware/
│   └── BOM/
│
├── firmware/
│
├── media/
│
└── tests/
    ├── simulations/
    ├── measurements/
    ├── validation/
    └── audio/
```

These directories will be introduced as the
corresponding development stages are reached.

The existence of a KiCad project or PCB file
does not indicate completed hardware design
or experimental validation.

The repository structure evolves alongside
the engineering development process.

---

## Engineering Methodology

Project SP follows a structured, iterative
engineering development process.

Each functional design unit, referred to as
a BRICK, progresses through the following stages:

1. Theory and research
2. Preliminary circuit design
3. Mathematical verification
4. Worst-case analysis
5. Simulation
6. Prototype implementation
7. Experimental verification
8. Design approval

If a design requirement is not satisfied,
the corresponding BRICK returns to the
appropriate development stage.

Every engineering decision must be traceable
to its theoretical, mathematical or
experimental justification.

No resistor without a reason.
No capacitor without a reason.
No IC without a reason.

Understanding before implementation.

### Engineering Notebook

The Engineering Notebook documents the actual
development process of Project SP.

Each functional design unit is referred to as
a BRICK.

Every BRICK contains:

- Design objectives
- Component selection
- Design parameters
- Mathematical verification
- Engineering decisions
- Experimental verification
- Technical references

The notebook is a living engineering document.

Preliminary calculations do not represent final
component approval or experimental validation.
---

### Engineering Notebook Progress

| BRICK | Functional Unit | Status |
|---|---|---|
| 001 | [Input Stage](Engineering_Notebook/001_Input_Stage.md) | Preliminary mathematical analysis completed |
| 002 | [Input Protection](Engineering_Notebook/002_Input_Protection.md) | Preliminary mathematical analysis completed |
| 003 | [Input Gain Control](Engineering_Notebook/003_Input_Gain.md) | Mathematical verification in progress |

Experimental verification and final design
approval remain pending for all BRICKs.

## Current Status

Last updated: 2026-12-29

### Project Milestones

- [x] Project repository created
- [x] Theoretical documentation structure established
- [x] Engineering Notebook established
- [x] Original SP-1200 service manual available
- [x] Daisy Seed 3 development platform ordered
- [x] Preliminary analog input architecture
- [ ] Complete analog front-end design
- [ ] Circuit simulation
- [ ] Prototype v0.1
- [ ] Experimental verification

### Engineering Notebook Progress

| BRICK | Functional Unit | Status |
|---|---|---|
| 001 | Input Stage | Preliminary mathematical analysis completed |
| 002 | Input Protection | Preliminary mathematical analysis completed |
| 003 | Input Gain Control | Mathematical verification in progress |

### BRICK 003 Progress

- [x] 4.1 Voltage Follower Theory
- [x] 4.2 Operational Amplifier Characteristics
- [x] 4.3 Input Common-Mode Voltage Analysis
- [x] 4.4 Output Voltage Swing
- [x] 4.5 Input Bias Current and DC Offset
- [ ] 4.6 Input Impedance Analysis
- [ ] 4.7 Output Isolation Resistor
- [ ] 4.8 Potentiometer Attenuation Analysis
- [ ] 4.9 Output Impedance Analysis
- [ ] 4.10 Thermal Noise Analysis
- [ ] 4.11 Operational Amplifier Noise
- [ ] 4.12 Gain Bandwidth Product
- [ ] 4.13 Slew Rate Analysis
- [ ] 4.14 Power Supply Decoupling
- [ ] 4.15 Power Consumption and Thermal Analysis
- [ ] 4.16 Stability and Capacitive Loading
- [ ] 4.17 Worst-Case Analysis
- [ ] 4.18 Protection Circuit Compatibility

Preliminary mathematical progress: 5/18 (27.78%)

### Open Engineering Questions

- Final analog supply voltage selection
- OPA2134 common-mode compatibility
- BAT42 reverse voltage and leakage behaviour
- Final bias return resistor selection
- Combined worst-case operating conditions
- Experimental validation of theoretical models

All current component selections remain subject
to final engineering approval.
---

## Long-term Goal

Create a fully documented educational platform that helps engineers, students and audio enthusiasts understand sampler architecture through practical experimentation and open documentation.

---

*"The journey is just as important as the hardware."*