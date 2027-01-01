# kasm_small_asm_board: project preferences and decisions

Read this before changing anything in this project.

## Preferences (apply to everything)

Parts
- The board is assembled by JLCPCB. Every part must be available at jlcpcb.com/parts. Check live stock before choosing.
- HARD RULE: do not use any part that JLCPCB does not have enough stock of to build about 10 boards (quantity per board x 10, plus some spare). Check live stock when choosing and again before ordering.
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

Power (`power.kicad_sch`): 48V -> SiC461 -> 12.2V bus, then
- 5.0V: TPSM863257. Feeds the two LDOs; also available for 5V analog parts.
- +3V3_TDC: TPS7A2033 LDO from 5V. TDC7200s (8 max), 8 coil oscillators in total (4 sensor/reference pairs), flip-flops and TCXO all share it. Budget 130mA.
- +3.3V: TPSM863253, 3A. MCU digital supply and Ethernet.
- +3V3_A: TPS7A2033 LDO from 5V. VDDA and ADC references for the actuator MCUs only.
- Order: 5V, +3V3_TDC, +3.3V, +3V3_A. TDC inputs must not be driven before their supply is up; STM32 VDDA must not lead VDD.
- 1.8V actuators (`actuator_1v8.kicad_sch`, used 3 times: banks A, B, C): TPS56C215, 12A, 400kHz forced CCM. 24 channels (7.2A worst case) per bank. Off until the bank MCU drives EN high. References are 5xx, 6xx, 7xx.

TDC / eddy-current sensors
- Reference design: ../tdc7200_LDC_eval_board (also has a To-Do list of fixes on its root sheet).
- Each coil oscillator gets its own ferrite + local caps off +3V3_TDC, so channels do not couple or lock through the supply.
- Tank capacitors: C0G only.

Current-sense ADC (14+ bits needed). Loop: 1kHz bandwidth or less, digital control at 12-15kHz
- Drawn: 200 mOhm 1206 shunt + INA181A1 (20x) = 4 mV/mA around 1.5V, then 1k + 47nF. +-300mA = 0.3V to 2.7V.
- REF2030 per bank gives VREF+ (3.0V) and VMID (1.5V, biases every INA181). Keep the STM32 VREFBUF disabled.
- On-chip ADCs run single-ended with averaging (not enough pins for 24 differential inputs).
- External ADC option: 3x ADS131M08 per bank on the same ISENSE nets, internal reference, gain 1, clock from PA8 (MCO1, 8.192MHz nominal, 8.4MHz max). Plan: fit on one bank only, leave off the other two in the JLCPCB order.
- INA181 in SC-70 (DCK) is numbered differently from SOT-23. Use the project symbol kasm_parts:INA181xDCK, NOT KiCad's Amplifier_Current:INA181.
- The old test board used 50 mOhm + INA181A3 (5 mV/mA), limited to about 11 bits at 5kHz by amplifier noise.

Actuator sheets
- `actuator_bank.kicad_sch` is used 3 times (A, B, C), and holds `actuator_channel.kicad_sch` 24 times. Editing either changes every copy.
- References: bank digit + channel + part, e.g. U2071 = bank B, channel 07, part 1. Bank-level parts are 19xx, 29xx, 39xx.
- Connectors: two DB25 female (C77838) per bank, 12 actuators each. Actuator n uses pins n and n+13. Pin 13 spare, shell to GND.
- The DB25 footprint matches the datasheet hole pattern, but its board-edge line is 7.70mm from the pins and the datasheet shows 8.10mm. Check at layout.
- HOST_* SPI pins (main MCU link) are not connected on the root sheet yet.

Actuator driver: DRV8838, PH/EN control (decided). LCSC C86667 had zero stock on 2027-01-01, so the user will have JLCPCB order them. This is an agreed exception to the stock rule. 72 per board, 720 for 10 boards plus spares. They must be in the JLCPCB parts library before the assembly order is placed.

Sensor and reference coil frequencies
- If offset on purpose: about 5% or more apart, measured as a ratio, and away from 16MHz/3 = 5.33MHz (TCXO).

MCUs
- Main MCU (U1, `main_mcu.kicad_sch`): the only one with Ethernet. Handles the TDC7200s, Ethernet, and passing messages to the other MCUs.
- Ethernet (`ethernet.kicad_sch`): LAN8742A PHY (address 0, REF_CLK Out mode) and HR911105A jack, 100 Mbit. PHY has its own 25MHz crystal.
- Firmware: hold ETH_RST_N (PD10) low at least 25ms after power-up, then drive it high BEFORE Ethernet init. The MCU gets no RMII clock until then.
- 25MHz crystals: use C18213377 everywhere. The PHY needs ESR of 30 ohm or less, so do not swap in C9006 (50 ohm).
- 3 actuator MCUs: 24 actuator channels each (72 total), DRV8838 drivers, timer-driven control loops.
- Actuator MCUs must be able to use either an external high-resolution ADC or their internal ADCs, so the two can be compared.
- MCU part: H753 for main and H750 for actuators, unless one common part is cheaper. Leaning to STM32H743ZIT6 (C114408, pin compatible, cheapest). U1 stays H753 until the firmware developer confirms the port.

Actuator MCU pin plan (STM32H743ZIT6, 144-pin; timer and ADC functions checked against the KiCad H753 symbol)
- Host SPI3 (to main MCU): SCK PC10, MISO PC11, MOSI PC12, NSS PA15
- External ADC SPI1: SCK PG11, MISO PG9, MOSI PD7, CS PD4 PD5 PD6, DRDY PG12
- Debug: SWDIO PA13, SWCLK PA14, SWO PB3
- Crystal: PH0, PH1
- Also: DRV_SLEEP_N PE2, 1V8_EN PE3, 1V8_PGOOD PE4, ADC_CLK PA8, ADC_SYNC_N PG13
- Channels may be swapped within the PWM group, the ISENSE group or the DIR group to ease layout. Update this table if so.

| Ch | PWM (EN) | DIR (PH) | ISENSE |
|---|---|---|---|
| 1 | PE5 | PB2 | PF3 |
| 2 | PE6 | PF15 | PF4 |
| 3 | PA0 | PE7 | PF5 |
| 4 | PA1 | PE8 | PF6 |
| 5 | PA2 | PE10 | PF7 |
| 6 | PA3 | PE12 | PF8 |
| 7 | PE9 | PE15 | PF9 |
| 8 | PE11 | PB12 | PF10 |
| 9 | PE13 | PB13 | PC0 |
| 10 | PE14 | PD8 | PC1 |
| 11 | PB10 | PD9 | PC2_C |
| 12 | PB11 | PD10 | PC3_C |
| 13 | PB14 | PD11 | PA4 |
| 14 | PB15 | PG6 | PA5 |
| 15 | PD12 | PG7 | PA6 |
| 16 | PD13 | PG8 | PA7 |
| 17 | PD14 | PD0 | PC4 |
| 18 | PD15 | PD1 | PC5 |
| 19 | PC6 | PD2 | PB0 |
| 20 | PC7 | PD3 | PB1 |
| 21 | PC8 | PB6 | PF11 |
| 22 | PC9 | PB7 | PF12 |
| 23 | PB4 | PB8 | PF13 |
| 24 | PB5 | PB9 | PF14 |
