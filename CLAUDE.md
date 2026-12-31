# kasm_small_asm_board: project preferences and decisions

Read this before changing anything in this project.

## Preferences (apply to everything)

Parts
- The board is assembled by JLCPCB. Every part must be available at jlcpcb.com/parts. Check live stock before choosing.
- Prefer Basic or Extended Preferred parts (no loading fee). Use other Extended parts only when nothing suitable exists.
- Use as few unique parts as possible. Merge close values when the circuit allows it, and re-check the circuit after merging.
- Default passive size is 0603. Go larger only for voltage, capacitance or power reasons.
- Every fitted component gets an `LCSC` field with its JLCPCB part number (hidden).

Schematic style
- Draw components wired directly to the pins they serve. Do not leave support parts floating in separate blocks joined only by net labels.
- Net labels are fine as net names on wires, and for links where a wire would cross the whole sheet.
- The 100nF supply bank may stay as a bank on the power rail.

Layout
- One solid ground plane, no split. Keep the TDC area away from switchers and actuator current paths.
- SiC461 AGND joins GND at one point only (NT1).

## Architecture

Power: 48V -> SiC461 -> 12.2V bus, then
- 1.8V actuators: TPSM8S6C24 (planned, about 21.6A theoretical worst case), split into switched banks
- 3.3V MCU: TPSM863253 (planned)
- 3.3V TDC: RC filter + TPS7A49 LDO from 12V (planned)
- JLCPCB availability of these planned parts is not checked yet.

MCUs
- Main MCU (U1, `main_mcu.kicad_sch`): the only one with Ethernet. Handles the TDC7200s, Ethernet, and passing messages to the other MCUs.
- Ethernet (`ethernet.kicad_sch`): LAN8742A PHY (address 0, REF_CLK Out mode) and HR911105A jack, 100 Mbit. PHY has its own 25MHz crystal.
- Firmware: hold ETH_RST_N (PD10) low at least 25ms after power-up, then drive it high BEFORE Ethernet init. The MCU gets no RMII clock until then.
- 25MHz crystals: use C18213377 everywhere. The PHY needs ESR of 30 ohm or less, so do not swap in C9006 (50 ohm).
- 3 actuator MCUs: 24 actuator channels each (72 total), DRV8838 drivers, timer-driven control loops.
- Actuator MCUs must be able to use either an external high-resolution ADC or their internal ADCs, so the two can be compared.
- MCU part: H753 for main and H750 for actuators, unless one common part is cheaper. Leaning to STM32H743ZIT6 (C114408, pin compatible, cheapest). U1 stays H753 until the firmware developer confirms the port.
