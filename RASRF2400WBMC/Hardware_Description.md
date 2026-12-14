# RASRF2400WBMC - Hardware Description

## What this board does

The RASRF2400WBMC is the RF front end for the directional extension of RA-Sentinel. Where the original single-channel board can tell you *that* a WiFi attack is happening, this one can tell you *where it's coming from*. It does that by receiving the same signal on four separate antennas simultaneously and measuring the phase difference between channels - from which the RASBB can calculate the Angle of Arrival (AoA).

The board was designed to plug into the same PCIe slot as the single-channel RASRF_2400WB. No hardware changes to the RASBB are needed. Rev B needs an updated FPGA pin assignment and gateware for the new ADC and the reference DAC.

---

## Rev B

Rev B is based on the Rev A bring-up findings ([Findings_RevA.md](https://github.com/MinDans/RA-Sentinel/blob/main/RASRF2400WBMC/Hardware/Findings_RevA.md)):

| ID | Finding (Rev A) | Implementation (Rev B) |
|----|-----------------|------------------------|
| 1 | ADC designators missing on silkscreen | Fixed|
| 2 | No pull-up on ADC1_CS | Only one ADC CS left, pulled up to 1V8_LVDD  |
| 3 | SPI_SCLK / SPI_MOSI floating at the level shifter A-side | Both lines are held low by the MAX2837 input dividers |
| 4 | ADC RESET to an MCU GPIO | ADS5295 RESET and PD pulled low. The ADC is reset over SPI after power-up |
| 5 | 1.8 MHz spur on the 3.3 V input | 47 uF  capacitor at the PCIe 3.3 V input. New ferrite FB5 with 10 uF + 100 nF separates the digital 3.3 V (MCU, level shifter, RF switches, DAC) from the input. The TCXO and LD1117 input ferrites were already on Rev A |
| 6 | Two ADC3424 -> one 8-channel ADC | One ADS5295, see Signal chain |
| 7 | MAX2831 -> MAX2837 | MAX2837 with differential PLL loop filter and SPI readback (DOUT). New balun and baseband buffers, see Signal chain |
| 8 | TX reference from one MAX | Fifth MAX2837 in TX-only mode, see Calibration reference |
| 9 | RF switch in front of each MAX input | HMC849A SPDT between each antenna and its balun, one CAL line for all four |
| 10 | DAC for the test signal | TAD5242 audio DAC driven by the FPGA over I2S on three spare J7 pairs |

Further changes in Rev B:
- RSSI of all four channels on MCU ADC pins (in Rev A, three of them were on pins without ADC function)
- TCXO control voltage driven by the MCU
- ADC LCLK on J7 A40/A39, a clock-capable FPGA pin on the RASBB (RX12)
- PCB 6 -> 4 layers
  
---
## Signal chain

**Rev A:**
Four antennas connect through balun transformers (HHM1902B1) directly into four MAX2831 transceivers. The MAX2831 is a direct-conversion 2.4 GHz chip - it downconverts the incoming signal to baseband I/Q, which comes out as a differential analog signal. Those analog outputs feed two ADC3424 converters (Texas Instruments, 12-bit capable - **6-bit effective**, quad-channel, 40 MSPS). Only the D0 LVDS output pairs are connected; D1 pairs are left unconnected. Each ADC handles two channels (I+Q each), so ADC #1 digitises CH1 and CH2, and ADC #2 handles CH3 and CH4. The resulting LVDS streams go through the PCIe connector to the RASBB, where the FPGA picks them up.

Total digital data rate: four channels x 6-bit I/Q x 40 MSPS = ~ 1.92 Gbit/s.

```
ANT 1 --+
ANT 2 --+--[ 4x MAX2831 ]-[ I/Q analog ]-[ ADC3424 #1 ]-[ LVDS D0 ]-|
ANT 3 --+                                  [ ADC3424 #2 ]-[ LVDS D0 ]-|-[ PCIe ] -> RASBB
ANT 4 --+                                                              +
```

**Rev B:**
Each of the four antennas goes through an HMC849A RF switch and a TDK HHM1946A1 balun into a MAX2837 transceiver. The MAX2837 downconverts the incoming signal to baseband I/Q, which comes out as a differential analog signal. The MAX2837 baseband outputs need a load of at least 10 kΩ, while the ADC input is about 1 kΩ. So every channel has an OPA4354 quad op-amp as a unity-gain buffer. The eight buffered I/Q pairs go into one ADS5295 (Texas Instruments, 8-channel, 12-bit, run at 40 MSPS). The ADC runs in 1-wire mode: one LVDS lane per input plus LCLK and FCLK, ten pairs in total. They go through the PCIe connector to the RASBB, where the FPGA picks them up.

Total digital data rate: four channels x 12-bit I/Q x 40 MSPS = 3.84 Gbit/s (480 Mbit/s per lane).

```
ANT 1 --[ HMC849A ]-[ balun ]-[ MAX2837 ]-[ OPA4354 ]--+
ANT 2 --[ HMC849A ]-[ balun ]-[ MAX2837 ]-[ OPA4354 ]--+  I/Q analog
ANT 3 --[ HMC849A ]-[ balun ]-[ MAX2837 ]-[ OPA4354 ]--+--[ ADS5295 ]-[ 8x LVDS + LCLK/FCLK ]-[ PCIe ] -> RASBB
ANT 4 --[ HMC849A ]-[ balun ]-[ MAX2837 ]-[ OPA4354 ]--+
            ^
            | CAL_RF1..4, one per switch
        [ 4-way star ]-[ 30 dB pad ]-[ HMC849A ]-[ balun ]-[ MAX2837 TX ]-[ TAD5242 ] <- I2S <- RASBB
                                          |
                                          +--> J9 TX out (CAL = 0)
```
## Calibration reference

A fifth MAX2837 runs in TX-only mode as the reference transmitter. Its output goes through a balun and a second HMC849A, which selects one of two paths:

- **CAL = 1** - the reference goes through an attenuator and a 4-way splitter to the four input switches, which then select it instead of the antennas. The tone level at each receiver input is set over SPI.
- **CAL = 0** - the input switches select the antennas, and the reference transmitter drives J9 (SMA) as a  TX output.

One MCU pin (CAL, PA12) drives all five switches. It has a 100 kΩ pull-down, so the antennas are selected after reset. A second pin enables the reference transmitter.

The TX baseband comes from a TAD5242 DAC, driven by the FPGA over I2S on three spare J7 pairs at 1.8 V. The DAC outputs feed TXBB I/Q. A fixed DC offset on TXBB I (R161/R162) gives a CW carrier without the DAC.

---

## Clock distribution
**Rev A:**
Phase coherence across the four channels depends entirely on all four MAX2831 chips and both ADCs sharing a single reference clock. A 5PB1206NDGK8 clock fanout buffer takes the 40 MHz reference from an onboard TCXO and distributes it to six outputs: one per MAX2831 and one per ADC. PCB trace lengths from the fanout to each chip are matched.

**Rev B:**
Phase coherence across the four channels depends on all MAX2837 chips and the ADC sharing a single reference clock. A 5PB1206NDGK8 clock fanout buffer takes the 40 MHz reference from an onboard VC-TCXO and distributes it to six outputs (1.8 V LVCMOS, 33 Ω series resistor at each output): four for the receive MAX2837s, one for the reference MAX2837 and one for the ADS5295.

The clock traces are not length matched in Rev B. Each MAX2837 has its own PLL, so every channel has a fixed phase offset anyway. This offset is measured and removed with the calibration tone. The CAL_RF lines are matched instead.

The TCXO control voltage (VC) is set by the MCU: PWM on PB8, 2-pole RC filter (about 5 Hz), TLV9001 buffer. J5 is an option for an external VC.

---

## Housekeeping MCU

**Rev A:**
A STM32C031K6U6 manages startup and configuration. It talks to all four MAX2831 chips and both ADC3424s over a shared SPI bus, with individual chip selects per device. A level shifter (SN74AXC4T774RSVR) handles the voltage translation between the STM32 and the ADCs SPIs pins. The STM32 also has an I2C interface connected to the RASBB, so the RASBB can send configuration commands or read status without the STM32 needing a standalone firmware update for each parameter change.

**Rev B:**
A STM32C031K6U6 manages startup and configuration. It talks to the five MAX2837 chips over a shared SPI bus with individual chip selects per device. The MAX2837 runs from 3.0 V, so each logic line into it has a 1 kΩ series resistor and a 10 kΩ pull-down at the chip, which sets the high level to 3.0 V. Each MAX2837 has its own DOUT line back to the MCU, so the registers of all five chips can be read back and compared. The RSSI outputs of the four receive channels go to MCU ADC inputs.

The ADS5295 sits on the same SPI through the level shifter (SN74AXC4T774RSVR, 3.3 V <-> 1.8 V). Its RESET and PD pins are pulled low, and the ADC is reset in software over SPI after power-up.

The MCU also drives the CAL switch line, the reference TX enable and the TCXO VC. The STM32 has an I2C interface connected to the RASBB, so the RASBB can send configuration commands or read status without the STM32 needing a standalone firmware update for each parameter change.

---

## Power supply
**Rev A:**
The board takes 3.3 V from the PCIe connector and generates the additional rails locally:

- **1.8 V** - LD1117 LDO, for the ADC3424 core supply
- **3 V** - ADP7156 LDO, for the MAX2831 supply rails

**Rev B:** 
The board takes 3.3 V from the PCIe connector and generates the additional rails locally:

- **3.0 V** - ADP7156 LDO, for the five MAX2837 and the four OPA4354 
- **1.8 V** - LD1117 LDO (fed through FB1), for the ADS5295 (AVDD and LVDD each behind its own ferrite), the clock fanout, the level shifter B-side and the DAC IOVDD
- **3.3 V digital** - PCIe 3.3 V behind a ferrite (FB5), for the MCU, the level shifter A-side, the five RF switches, the TLV9001 and the DAC AVDD (through FB6)
- **TCXO** - PCIe 3.3 V through its own ferrite (FB2)

---

## Key components

**Rev A:**
| Part | Function |
|------|----------|
| Maxim MAX2831 x4 | 2.4 GHz direct-conversion transceiver, RX only in this design |
| TI ADC3424 x2 | 12-bit capable (6-bit effective, D0 only), quad-channel ADC, 40 MSPS, LVDS output |
| 5PB1206NDGK8 | 6-output clock fanout buffer, drives all four transceivers and both ADCs |
| STM32C031K6U6 | Housekeeping MCU - SPI config, I2C to RASBB |
| SN74AXC4T774RSVR | 4-bit dual-supply level shifter (3.3 V <-> 1.8 V) |
| HHM1902B1 x4 | 2.4 GHz balun, single-ended to differential conversion at antenna input |
| LD1117DT18  | 1.8 V LDO regulator |
| ADP7156ACPZ-3.0-R7 | 3.0 V LDO |

**Rev B:**
| Part | Function |
|------|----------|
| Maxim MAX2837 x5 | 2.3-2.7 GHz direct-conversion transceiver - 4x RX, 1x TX only as calibration reference |
| TI ADS5295 | 8-channel 12-bit ADC, 40 MSPS, 1-wire serial LVDS |
| TI OPA4354 x4 | Quad op-amp, unity-gain I/Q buffer between MAX2837 and ADC |
| ADI HMC849A x5 | SPDT RF switch - antenna / reference select (x4), reference routing (x1) |
| TDK HHM1946A1 x5 | 2.4 GHz balun, 50 Ω single-ended to 100 Ω differential |
| TI TAD5242 | Stereo audio DAC, I2S from the FPGA, baseband for the reference TX |
| 5PB1206NDGK8 | 6-output clock fanout buffer, drives all five transceivers and the ADC |
| TXC 7L-40.000MBS-T | 40 MHz VC-TCXO |
| STM32C031K6U6 | Housekeeping MCU - SPI config and readback, RSSI, CAL control, I2C to RASBB |
| SN74AXC4T774RSVR | 4-bit dual-supply level shifter (3.3 V <-> 1.8 V), SPI to the ADC |
| TI TLV9001 | Buffer for the TCXO control voltage |
| LD1117DT18 | 1.8 V LDO regulator |
| ADP7156ACPZ-3.0-R7 | 3.0 V low-noise LDO for the RF supply |

---

## Block diagram
![Block Diagram](https://raw.githubusercontent.com/MinDans/RA-Sentinel/main/RASRF2400WBMC/Images/RASRF2400WBMC_BlockDiagram.svg)

---

## PCBA
<div align="center">
  <img src="https://raw.githubusercontent.com/MinDans/RA-Sentinel/main/RASRF2400WBMC/Images/RASRF2400WBMC_RevA_front.jpg" width="400">
  <br><em>RASRF2400WBMC-Rev A: Top-side</em>
  <br><br>
  <img src="https://raw.githubusercontent.com/MinDans/RA-Sentinel/main/RASRF2400WBMC/Images/RASRF2400WBMC_RevA_back.jpg" width="400">
  <br><em>RASRF2400WBMC-Rev A Bottom-side</em>
</div>

---

## Design notes

See [Design Notes](https://github.com/MinDans/RA-Sentinel/blob/main/RASRF2400WBMC/Docs/Design_Notes.md) for antenna spacing derivation, AoA algorithm selection, phase coherence strategy, and the open questions list being worked through during the design phase.

---

*Hardware design: Mina Daneshpajouh*
*Firmware / signal processing: Tobias Weber*
