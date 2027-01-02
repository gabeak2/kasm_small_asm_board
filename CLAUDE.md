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

Footprints (checked against maker drawings 2027-01-01)
- OK: SMB jack, HR911105A, SWD header, ASTX-H11, LAN8742A pad size. Inductors only by body size.
- Corrected copies in `kasm_parts.pretty`: screw terminal (1.5mm holes, maker drawing) and the TPSM8632x module (KiCad's has 12 unplated 0.2mm holes in the power pads, removed; add plated vias in layout).
- Ethernet PHY is LAN8742Ai-CZ (C621425, -40 to +85C), because the telescope runs at -6 to +8C.

Layout
- One solid ground plane, no split. Keep the TDC area away from switchers and actuator current paths.
- SiC461 AGND joins GND at one point only (NT1).

## Architecture

48V input (top of `power.kicad_sch`, generic until the backplane is defined): 5.08mm screw terminal, 4A slow fuse, IRFR5410 reverse-polarity FET, SMCJ48A clamp. Worst-case input about 1.3A at 48V (estimate). SiC461 absolute maximum is 66V and the clamp can reach 77V at full surge current, so it only covers small spikes. Not hot-swap protection; the backplane version needs that.

Power (`power.kicad_sch`): 48V -> SiC461 -> 12.2V bus, then
- 5.0V: TPSM863257. Feeds the two LDOs; also available for 5V analog parts.
- +3V3_TDC: TPS7A2033 LDO from 5V. TDC7200s (10), 10 coil oscillators (5 sensor/reference pairs), flip-flops, clock buffers and TCXO all share it. Budget about 190mA.
- +3.3V: TPSM863253, 3A. MCU digital supply and Ethernet.
- +3V3_A: TPS7A2033 LDO from 5V. VDDA and ADC references for the actuator MCUs only.
- Order: 5V, +3V3_TDC, +3.3V, +3V3_A. TDC inputs must not be driven before their supply is up; STM32 VDDA must not lead VDD.
- 1.8V actuators (`actuator_1v8.kicad_sch`, used 3 times: banks A, B, C): TPS56C215, 12A, 400kHz forced CCM. 24 channels (7.2A worst case) per bank. Off until the bank MCU drives EN high. References are 5xx, 6xx, 7xx.

TDC / eddy-current sensors
- Reference design: ../tdc7200_LDC_eval_board (also has a To-Do list of fixes on its root sheet).
- Each coil oscillator gets its own ferrite + local caps off +3V3_TDC, so channels do not couple or lock through the supply.
- Tank capacitors: C0G only.
- DRAWN: 10 coils = 5 sensor/reference pairs, on `main_mcu.kicad_sch`. Pairs 1-4 use the eval-board oscillator (`tdc_coil_floating.kicad_sch`), pair 5 the new grounded-coil one (`tdc_coil_grounded.kicad_sch`), to compare them. References 4cc1...: coils 01-05 = S1-S5, 06-10 = R1-R5; shared clock parts are 49xx.
- SMB jacks (C5250064). On pairs 1-4 THE SMB SHELL IS LIVE (gate input): never ground it. On pair 5 the shell is GND. Jack footprint checked against the maker's drawing.
- Gating: a timer counts oscillator edges and raises START_GATE, then STOP_GATE, in hardware. Group 1 = S1 R1 S2 R2, group 2 = S3 R3 S4 R4, taking turns on TIM1, TIM3, TIM4, TIM8 (group 1 clocks CH1, group 2 CH2; START = CH3, STOP = CH4). Hold the idle group in clear. 250us per group gives 2000 samples/s.
  Pair 5 has its own timers: S5 = TIM2 (clock CH1, START CH3, STOP CH4). R5 = TIM15 (clock CH2, START CH1, STOP CH1N). CH1N is the inverse of CH1, so release STOP_CLR_R5_N only after START_GATE is high.
- Pair 5 can read an NTC over the same coax: at the sensor, 10k NTC in parallel with 47-100nF C0G, between the coil's cold end and the shield. Read on PA4 (S5) and PA5 (R5), ratiometric to VDDA: (10k+NTC)/(20k+NTC). Works without an NTC too (reads 1/2). Pairs 1-4 have none; the old NTCs were not much use.
- SPI: sensors on SPI1, references on SPI4, so a pair can be read at the same time.
- 16MHz clock: ASTX-H11 TCXO (C2007320, 469 in stock; the old ECS part has none) into two CDCLVC1106 buffers.
- +3V3_TDC load is now about 190mA (estimate) of the LDO's 300mA.
- Old firmware: ../../projects/pico_tdc7200. PIO counts N oscillator cycles (7000 by default = 1.4ms), gates change on the falling edge, START_GATE may stay high until after STOP (avoids the double-start race). The timer plan above does the same. 250us slots mean N of about 1000.
- Grounded oscillator is from an ideal model only (2uH, Q 40, 2ns gates), NOT bench tested. Cable is about 6 inches (about 15pF). Cable capacitance tunes it by roughly -950ppm per pF, so match sensor and reference cables.
- Position sensor spec (REQ-3-KASM-008): <10nm rms over 10Hz, range >200um, >2000 samples/s, drift <20nm/K (tbd).

Current-sense ADC (14+ bits needed). Loop: about 500Hz bandwidth, 12-15kHz control (see "KASM L3 requirements" below)
- Drawn: 200 mOhm 1206 shunt + INA181A1 (20x) = 4 mV/mA around 1.5V, then 1k + 47nF. +-300mA = 0.3V to 2.7V.
- REF2030 per bank gives VREF+ (3.0V) and VMID (1.5V, biases every INA181). No resistor at VREF+: the MCU starts in external-reference mode. Keep the STM32 VREFBUF disabled, and enable its clock (__HAL_RCC_VREF_CLK_ENABLE) before setting HIZ, or the setting is ignored.
- 100nF on VMID at every INA181 (C..6), because H-bridge switching noise coupled into VMID on the previous board. About 2.5uF per bank; the REF2030 is stable to 10uF. No series resistor: the INA181 REF pin needs a low impedance.
- The shunt is in line with the actuator, so the INA181 inputs step by up to 1.8V at each PWM edge. Trigger the on-chip ADC away from the edges.
- On-chip ADCs run single-ended with averaging (not enough pins for 24 differential inputs).
- External ADC option: 3x ADS131M08 per bank on the same ISENSE nets, internal reference, gain 1, clock from PA8 (MCO1, 8.192MHz nominal, 8.4MHz max). Plan: fit on one bank only, leave off the other two in the JLCPCB order.
- INA181 in SC-70 (DCK) is numbered differently from SOT-23. Use the project symbol kasm_parts:INA181xDCK, NOT KiCad's Amplifier_Current:INA181.
- The old test board used 50 mOhm + INA181A3 (5 mV/mA), limited to about 11 bits at 5kHz by amplifier noise.

Layout plan: no size limit yet (development board). Each actuator bank (MCU, 1V8 supply, 24 channels, ADCs, IDC header) must be one self-contained block, laid out once and cloned for the other two. Banks stack along the left edge with all actuator headers on that edge; power, main MCU, Ethernet and sensors on the right, SMB jacks on the right edge. Keep everything a bank needs inside `actuator_bank.kicad_sch`.
- Floorplan (agreed 2027-01-01, narrowed 2027-01-02): 132 x 300mm, all connectors on the top face. Banks A, B, C at x 1.5 to 91.5mm, 95mm pitch. Inside a bank, left to right: header, two columns of 12 channels (odd numbers left, even numbers right, so each row sits near its header pins and each ADC beside its 8 channels), ADCs, then MCU above the 1V8 supply.
- Right side (x 97 to 132mm), top to bottom: 48V input and power, Ethernet, main MCU with the sensor supply and clock in a narrow column to its right, then the 10 coils. 12V strip between the banks and the right side. Sensor cables leave opposite the actuator ribbons (agreed).
- First placement done 2027-01-01 (parts only, no tracks, board file still 2 layers). Board corner is at (60, 50) in the file. Every channel, bank, coil and supply is a KiCad group. Silkscreen references of R, C and ferrites are hidden. Coils top to bottom: S1 R1 S2 R2 S3 R3 S4 R4 S5 R5.
- The KiCad MCP tools save the board and rewrite the .kicad_pro file (dropping ERC, BOM and sheet settings). Run them on a copy and check `git diff` on the .kicad_pro afterwards.
- Layers: try 4 first, go to 6 if it does not route well (agreed 2027-01-01). The board file is still set to 2.
- Design rules follow https://jlcpcb.com/capabilities (multilayer FR4, 1oz outer copper, no-surcharge vias): 0.1mm track and gap minimum, via 0.45/0.2mm minimum, 0.2mm copper to a routed edge (0.4mm if V-cut), silkscreen text 1.0mm / 0.15mm. Limits Board Setup cannot hold are in `kasm_small_asm_board.kicad_dru`. Routing defaults (Default net class): 0.15mm track and gap, 0.45/0.2mm via. Power nets still need their own wider class.
- Ideas for shrinking later: bring the two channel columns closer (a channel is 11.65mm wide in a 17mm slot, up to about 8mm in total, if routing allows); headers without latches (saves about 30mm height). Channel layout is the user's own (A CH01), copied to all 72; row pitch 6.92mm leaves no spare height.

Actuator sheets
- `actuator_bank.kicad_sch` is used 3 times (A, B, C), and holds `actuator_channel.kicad_sch` 24 times and `actuator_1v8.kicad_sch` once. Editing either changes every copy.
- References: bank digit + channel + part, e.g. U2071 = bank B, channel 07, part 1. Bank-level parts are 19xx, 29xx, 39xx.
- Connector: one vertical 2x25 2.54mm IDC box header with latches (C9044) per bank. Actuator n uses pins 2n-1 (A) and 2n (B), neighbouring ribbon wires. Pins 49 and 50 spare. Keep 28AWG ribbon to about 1m. Maker drawing not available; footprint is KiCad's standard latched type.
- Main MCU link: shared SPI3 bus, main MCU is master. U1: SCK PC10, MISO PC11, MOSI PC12 (33 ohm at the source on SCK and MOSI), chip selects PD0 (A), PD1 (B), PD2 (C).
- Firmware: enable the internal pull-up on PA15 (NSS) of each actuator MCU, and drive MISO only while selected.
- Programming the bank MCUs over Ethernet: U1 loads them through ST's ROM bootloader on SPI3 (the host link uses exactly its pins: PC10, PC11, PC12, PA15; AN2606). U1 drives BANK_BOOT0 PD5 (shared by all banks) and BANK_RST_A_N PD8, B PD9, C PD11 (open-drain only). Hold BOOT0 high, pulse one bank's reset, then send the image. Bootloader SPI: mode 0, hardware NSS, 8MHz maximum.
- 10k pull-ups per bank for the bootloader: R1902 on PB15 (also PWM14; the bootloader ignores SPI if PB15 is low) and R1903 on PA11. Firmware: set up all PWM pins BEFORE raising DRV_SLEEP_N, because R1902 holds channel 14 on until then.
- CSA stays for this revision, so on-chip and external ADCs can be compared on the same signal.

Actuator load (TNO variable reluctance actuators). Full +-300mA is required.
- Model: 2.7 ohm + (17mH || 220 ohm), in parallel with a 95mH + 140 ohm + 47nF series branch (resonance 2.38kHz).
- 300mA steady needs about 0.95V (1.36V with hot coil and 0.5 ohm of cable), so 1.8V and the 200 mOhm shunt are enough. Maximum is about 566mA.
- Inductance limits speed: at 1.8V a full +-300mA sine only works up to about 47Hz, and 0 to 300mA takes about 4ms. A higher rail is the only real fix.
- Keep 1.8V (proposed 2027-01-01): at 1kHz it still drives about 18mA peak around zero, 4 to 8mA on top of a 300mA hold. Seeing only needs tens of nm per ms. A higher rail adds loss in the 220 ohm branch (V squared).

KASM L3 requirements that drive this board (Notion "KASM L3 Requirements Database", read 2027-01-01; it changes, so re-check)
- 026: transfer function -3dB bandwidth >= 1kHz. 027: update rate >= 2kHz. 040: command latency < 200us. 041: jitter +-50us.
- 022: stroke > 30um peak-to-valley, goal 50um. 031: position resolution < 3nm (about 13.3 to 14 bits of stroke).
- 504: report applied actuator values at the command rate. 200: < 100W into the dome, whole KASM. 413: vacuum compatible if left in place during recoating.
- Engineering target is about 500Hz, not 1kHz: the actuators have resonances at about 2.5kHz and below. The engineers have flagged this to the scientists; 026 itself still says 1kHz.
- Current loop: 12-15kHz control is enough for 500Hz with either ADC. Modelled -3dB is about 0.85kHz at 15kHz (on-chip ADC). If 1kHz comes back: 30kHz with the on-chip ADC gives about 1.6kHz.
- 411 (15 clustered actuators): ignore for now, it predates the current architecture (user, 2027-01-01).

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
