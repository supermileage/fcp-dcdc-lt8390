# fcp-dcdc-lt8390
Unidirectional 4-switch buck-boost DC-DC converter for fuel cell + supercap powertrain, including LTpowerCAD sizing, LTspice simulations, schematics and PCB layout

Design, simulation, and PCB files for a unidirectional 4-switch synchronous buck-boost DC-DC converter based on the **Analog Devices LT8390** controller for a hydrogen fuel cell and supercapacitor powertrain

## Goal
Interface a fuel cell stack ($V_{\text{IN}} \approx 16.0\text{ V–}28.8\text{ V}$) with a variable/floating supercapacitor and motor bus ($V_{\text{OUT}} \approx 18.3\text{ V–}28.3\text{ V}$, $32\text{ V}$ motor controller limit) while:
- Operating seamlessly across **Buck**, **4-Switch Buck-Boost**, and **Boost** regions.
- Regulating fuel cell current via `ISP`/`ISN` and `CTRL` with zero reverse current back into the stack.
- Maintaining high efficiency ($\ge 97\%$ target) and safe component temperatures at $T_a \approx 50^\circ\text{C}$.

## Repository Structure
- `sim/ltpowercad/` — `.ltpc` design files, loss/thermal checks, loop compensation settings, and exported summaries.
- `sim/ltspice/` — `.asc` schematics, custom symbols/models, and transient testbenches (`T1–T9`).
- `e-cad/sch/` — Schematic capture files.
- `e-cad/pcb/` — PCB layout files, stackup/fab notes, and gerbers.
- `docs/` — Design notes, parameter matrices, and verification checklists.
