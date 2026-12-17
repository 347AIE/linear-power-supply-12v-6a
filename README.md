# Linear Regulated Power Supply (12V / 6A, 72W Max)

Analog linear DC power supply designed, simulated, and built to deliver a regulated 12 V output up to 6 A (72 W maximum). The circuit combines an LM7812 voltage regulator with a Sziklai current-booster stage, thermal dissipation calculations, and a discrete BJT SCR overcurrent protection circuit sensing across a 0.1 Ω shunt resistor.

## Key Features
- Nominal Output: 12 V DC up to 6 A (72 W max)
- Current Boosting: Sziklai pass-transistor stage to exceed the ~1 A standalone limit of the LM7812
- Overcurrent Protection: Discrete BJT SCR latch triggered via a 0.1 Ω shunt resistor with manual reset
- Thermal & Filter Sizing: Bulk filter capacitor selection, maximum dissipation estimates up to 72 W, and heatsink thermal-resistance calculations
- Verification: Simulated in NI Multisim 14.0 and built on a physical prototype/PCB

## Repository Structure
- simulation/ — NI Multisim circuit file (fuente lm7812.ms14)
- media/ — Simulation captures and hardware/PCB photographs
- docs/ — Reserved for cleaned/updated technical documentation and PDF report

## Tools & Core Components
- Simulation: NI Multisim 14.0
- Core Hardware: LM7812, Sziklai BJT pass stage, discrete BJT SCR protection, 0.1 Ω shunt resistor, rectifier/filter stage, and heatsink

## Academic Context
Developed as part of coursework in Automation Engineering at Universidad Central "Marta Abreu" de Las Villas (UCLV), Cuba.
