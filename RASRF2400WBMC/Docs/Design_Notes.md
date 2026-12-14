#  RASRF2400WBMC - Design Notes
>  This document is a living record of design decisions made during development. Rev A has been brought up, see [Startup Test Report](https://github.com/MinDans/RA-Sentinel/blob/main/RASRF2400WBMC/Docs/StartupTestReport_RevA.md). Rev B is based on its findings, see [Hardware Description](https://github.com/MinDans/RA-Sentinel/blob/main/RASRF2400WBMC/Hardware_Description.md).
---

## 1. Motivation and Design Goals

The single-channel RASRF2400WB board can detect the presence a WiFi attack (e.g. jamming, spoofing), but cannot determine where the attacker is physically located. In dense environments - offices, apartment buildings, public venues - this limits the usefulness of the detection: an alert without a direction is difficult to act on.

The RASRF2400WBMC adds a spatial dimension to RA-Sentinel's detection capability by implementing a 4-element antenna array with phase-coherent reception. From the phase differences measured across channels, the RASBB FPGA can compute the Angle of Arrival (AoA) of any detected transmission.

---

## 2. Angle of Arrival (AoA) Theory

### 2.1 Basic Principle

Angle of Arrival (AoA) allows the determination of the direction a wireless signal is coming from. Four directional antennas connected to four receivers are arranged to each "look" in a different direction, together covering the full 360° surroundings. When a device transmits a signal, each antenna receives it at a slightly different moment, and by precisely measuring those tiny timing differences the system can calculate the exact angle the signal came from. Using four antennas instead of just two or three improves accuracy and eliminates ambiguities. 

### 2.4 Algorithms Considered

To be added

---

## 3. Phase Coherence Strategy

**Rev A:**
All 4 MAX2831 transceivers must share a single reference clock to ensure phase coherence across channels. Any independent oscillator drift would introduce pseudo-random phase offsets that make AoA estimation impossible.

**Approach:**
- Route a single master clock (from RASBB or an on-board TCXO) to all four MAX2831 REF_CLK inputs
- Use matched-length PCB traces from the clock source to each transceiver
- Use matched-length traces from ADC outputs to the PCIe connector

The MAX2831 requires a 40 MHz reference clock. This is consistent with the 40 MHz TCXO already used on the RASRF2400WB board.


**Rev B:**
Rev A showed phase errors that did not calibrate away (Findings_RevA items 7 and 8). Rev B changes the approach:
- One 40 MHz fanout still drives all MAX2837s and the ADC, but the clock traces are no longer length matched. Each MAX2837 has its own PLL, so every channel has a fixed phase offset anyway.
- This offset is measured with a reference tone from a fifth MAX2837, switched into all four inputs. The four reference feed lines are length matched, so the tone arrives in phase at every input.
- One 8-channel ADC instead of two, so all channels share one timing domain.
- MAX2837 instead of MAX2831: balanced PLL loop filter, and SPI readback to check that all chips are set the same.
- ADC LVDS lanes are length matched to LCLK.

---

## 4. ADC and Data Path

**Rev A:**
Each MAX2831 produces a baseband I/Q analog output. Each of the 4 channels feeds an ADC for digitisation. The digitised streams are serialised for transport over the PCIe interface to the RASBB.

Data rate estimate per channel:
- 6-bit I, 6-bit Q @ 40 MSPS = 480 Mbit/s per channel (ADC3424 D0 only - D1 pairs not connected)
- 4 channels = 1.92 Gbit/s total

**Rev B:**
Each MAX2837 I/Q output is buffered by an OPA4354 and digitised by one ADS5295 (12-bit, 40 MSPS, 1-wire LVDS):
- 12-bit x 40 MSPS = 480 Mbit/s per lane, one lane per I or Q
- 8 lanes = 3.84 Gbit/s toal, plus LCLK and FCLK
  
---

## 5. PCB Stack-up 

**Rev A** The RASRF2400WBMC PCB will use a **6-layer stack-up**:

| Layer | Function                     |
|-------|------------------------------|
| Top   | RF and signal routing        |
| L2    | Ground plane                 |
| L3    | Power plane/signal routing   |
| L4    | Power plane/signal routing   |
| L5    | Ground plane                 |
| L6    | Signal routing               |

**Rev B** uses a **4-layer stack-up** (JLCPCB JLC04161H-7628, 1.6 mm):

| Layer | Function |
|-------|----------|
| Top   | RF and signal routing |
| L2    | Ground plane |
| L3    | Power planes |
| Bottom | Signal routing |
