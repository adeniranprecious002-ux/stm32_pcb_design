# STM32 Sensor and Brushed-Motor Node (KiCad 10)

A compact 2-layer board that combines an STM32F103 microcontroller, a 6-axis IMU, and a brushed DC motor driver with current sensing. It is designed as a small actuator-and-sensor node of the kind used in robotic joints, and was built as a hardware design portfolio project.

**Status:** schematic and PCB design complete. ERC and DRC pass with zero violations (KiCad 10.0.5). The board has **not been fabricated or tested yet**, and no firmware has been written. Fabrication and bring-up are the next steps.

Designed by Precious Adeniran (MSECE, Carnegie Mellon University Africa).

![3D render, top](docs/STM32_DESIGN_3D.png)

## Features

- **MCU:** STM32F103C8T6 (LQFP-48), 16 MHz crystal, SWD header, boot-mode switch
- **Power:** USB-C (5 V) into an AMS1117-3.3 LDO, with a filtered analog supply for VDDA
- **IMU:** ST LSM6DSO (accelerometer and gyroscope) on I2C2, address 0x6A
- **Motor driver:** TI DRV8876PWPR brushed DC H-bridge, 4.5 V to 37 V motor supply, integrated current sensing and regulation
- **Encoder input:** 4-pin quadrature header (3.3 V, GND, A, B)
- **Expansion:** USART header, I2C header
- **Board:** 55 mm x 50 mm, 2 layers, 1.6 mm, full ground pour on the bottom layer, four M2 mounting holes

## Block diagram

```mermaid
flowchart LR
    USB["USB-C (5 V, D+/D-)"] --> LDO["AMS1117-3.3"]
    LDO --> MCU["STM32F103C8T6"]
    USB <--> MCU
    MCU <-- "I2C2" --> IMU["LSM6DSO IMU"]
    MCU -- "2x PWM/dir, nSLEEP" --> DRV["DRV8876 H-bridge"]
    DRV -- "IPROPI (ADC), nFAULT" --> MCU
    VM["External motor supply"] --> DRV
    DRV --> MOTOR["Brushed DC motor"]
    ENC["Quadrature encoder"] --> MCU
    SWD["SWD header"] <--> MCU
```

## Key signals

| Function | MCU pin | Notes |
|---|---|---|
| Motor input 1 (EN/IN1) | PA0 (TIM2_CH1) | PWM |
| Motor input 2 (PH/IN2) | PA1 (TIM2_CH2) | PWM |
| Motor current sense (IPROPI) | PA2 (ADC1_IN2) | read while a low-side FET conducts |
| Driver sleep (nSLEEP) | PB0 | high enables the driver |
| Driver fault (nFAULT) | PB1 | open-drain, 10 k pull-up |
| Encoder A / B | PA6 / PA7 (TIM3_CH1 / CH2) | hardware quadrature mode |
| I2C2 SCL / SDA | PB10 / PB11 | 1.5 k pull-ups |
| USB D- / D+ | PA11 / PA12 | 1.5 k D+ pull-up |
| SWDIO / SWCLK | PA13 / PA14 | 4-pin header |
| USART1 TX / RX | PB6 / PB7 | needs the USART1 pin remap |

## Design decisions

- **USB-C sink:** CC1 and CC2 each have their own 5.1 k pull-down to ground, and the A and B data pin pairs are tied together so the cable works in either orientation.
- **USB pull-up:** the F103 has no internal D+ pull-up, so a 1.5 k resistor to 3.3 V identifies the device as full-speed.
- **Supply decoupling:** one 100 nF capacitor per VDD pin, bulk capacitance at the regulator, and a ferrite bead with 10 nF and 1 uF capacitors filtering VDDA.
- **Crystal load capacitors:** sized for a 10 pF load using CL = 2 x (CL0 - Cstray) with 5 pF of stray capacitance, giving 10 pF capacitors.
- **Driver configuration:** PMODE tied high (PWM mode). IMODE tied to ground (fixed off-time current chopping, automatic retry after overcurrent). These are latched when nSLEEP goes high, so they are set by wiring.
- **Current limit:** VREF is set to about 2.5 V by a 16 k / 51 k divider from 3.3 V, and RIPROPI is 2.5 k. The datasheet relation I(TRIP) x A(IPROPI) = VREF / RIPROPI, with A(IPROPI) = 1000 uA/A, gives a limit of about 1 A. IPROPI stays below the 3.3 V ADC range.
- **Driver supply pins:** 0.1 uF bypass and 100 uF bulk capacitor on VM, 22 nF between CPH and CPL, and 100 nF between VCP and VM, as in the datasheet's recommended components.
- **Why no CAN:** on the STM32F103 the CAN controller shares PA11 and PA12 with USB, so this board uses USB and UART for communication. A newer STM32 with FDCAN would be the choice for a CAN-based revision.

## Verification so far

- ERC: 0 violations
- DRC: 0 violations, with the project's design rules (0.2 mm minimum clearance, 0.6 mm vias with 0.3 mm drills)
- Schematic and footprints checked against the DRV8876 datasheet (SLVSDS7B) pin table, recommended components, and land pattern
- 3D viewer review of component orientation, connector placement, and board outline

## Bring-up test plan

Not yet performed.

1. **Visual and continuity:** inspect solder joints, then check for shorts between VBUS and ground, and between 3.3 V and ground.
2. **Power:** apply USB 5 V from a current-limited source, and measure the 3.3 V and 3.3 VA rails.
3. **MCU:** connect over SWD, confirm the device ID, and flash a blink test.
4. **USB:** confirm enumeration on a host.
5. **IMU:** read the WHO_AM_I register over I2C and confirm the expected value from the datasheet, then log accelerometer data at rest (about 1 g on the vertical axis).
6. **Motor driver, no load:** apply a low motor supply (for example 12 V), drive nSLEEP high, and observe the outputs with a scope under PWM.
7. **Motor driver, with load:** connect a small brushed motor, step through duty cycles, and compare IPROPI voltage against a measured motor current.
8. **Current limit:** stall the motor briefly with a current-limited supply, and confirm current chopping near 1 A and the nFAULT behavior.
9. **Encoder:** feed a known quadrature signal and confirm counts in hardware encoder mode.

## Known limitations and next revision

- Thermal vias under the DRV8876 use 0.2 mm drills (the footprint default). Some low-cost fab processes need larger drills, so check the fab's limits or enlarge them.
- The motor supply and output traces are 0.25 mm wide, which is acceptable for the roughly 1 A current limit but should be widened.
- The IMU sits fairly close to the motor driver and bulk capacitor, so a revision should move it farther away to reduce heat and noise coupling.
- No ESD protection on the USB data lines, and no TVS or reverse-polarity protection on the motor supply input.
- The AMS1117 can be sensitive to low-ESR ceramic output capacitors, so check regulator stability on the bench or use an LDO that is stable with ceramics.
- Most passives are 0402, which suits assembly services but is hard to hand-solder.
- The USB-C shield pin is left unconnected, as in the reference tutorial design.

## Bill of materials

46 components in 25 line items. See `STM32_DESIGN.csv` for the full list.

| Part | Reference | Notes |
|---|---|---|
| STM32F103C8T6 | U2 | LQFP-48 |
| DRV8876PWPR | U4 | HTSSOP-16, exposed pad |
| LSM6DSO | U3 | LGA-14 |
| AMS1117-3.3 | U1 | SOT-223 |
| USB-C receptacle | J4 | GCT USB4110 footprint |
| 16 MHz crystal | Y1 | 3225, 4-pin |
| 100 uF electrolytic | C19 | motor supply bulk capacitor, voltage rating to be chosen to suit the supply |

## Repository contents

```
STM32_DESIGN.kicad_pro     KiCad project
STM32_DESIGN.kicad_sch     Schematic
STM32_DESIGN.kicad_pcb     PCB layout
STM32_DESIGN.csv           Bill of materials
gerbers/                   Fabrication outputs
libs/                      Imported symbol, footprint, and 3D model libraries (LSM6DSO, DRV8876PWPR)
docs/                      Renders
```

Open the project in KiCad 10. The imported libraries are included so it opens without missing symbols or footprints.

## Credits

The STM32 hardware design workflow follows Phil's Lab KiCad tutorials. Symbols and footprints for the LSM6DSO and DRV8876PWPR were imported from SnapMagic (SnapEDA).