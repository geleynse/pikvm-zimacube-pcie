# ZimaCube PiKVM PCIe Card v2.1

A PCIe form-factor card that mounts a Raspberry Pi 4 inside a ZimaCube Pro NAS for use as a [PiKVM](https://pikvm.org). Self-powered from the PCIe slot -- no external power supply needed.

**Wayward Signal Systems** -- waywardsignalsystems.com

---

> **CRITICAL SAFETY WARNING**
>
> The USB 9-pin header (J4) on this PCB does **NOT** connect VCC/5V pins.
> Only D+, D-, and GND traces are routed. The Pi 4 is powered exclusively
> from PCIe 12V via the on-board buck converter and pogo pins.
>
> The ZimaCube's USB 2.0 motherboard header also supplies 5V on pins 1 and 5.
> If both 5V sources were connected, current would backfeed between the
> buck converter output and the ZimaCube's 5V rail, **damaging both devices**.
>
> **Do not modify J4 to add VCC traces. Do not use a modified cable that
> bridges VCC. This is not optional.**

---

## Table of Contents

- [Overview](#overview)
- [Block Diagram](#block-diagram)
- [Board Specs](#board-specs)
- [Schematic Diagrams](#schematic-diagrams)
- [Pi 4 Pogo Pin Placement Guide](#pi-4-pogo-pin-placement-guide)
- [USB OTG Connection](#usb-otg-connection)
- [PCIe Pinout](#pcie-pinout)
- [Bill of Materials](#bill-of-materials)
- [PCB Layout Guidelines](#pcb-layout-guidelines)
- [ZimaCube Installation Guide](#zimacube-installation-guide)
- [JLCPCB Ordering Instructions](#jlcpcb-ordering-instructions)
- [Build Notes](#build-notes)
- [Files](#files)

---

## Overview

The Pi 4 mounts **face-down** on the PCB, connected via pogo pins (P75-E2 type) to test pads and GPIO header vias on the Pi's underside. The card plugs into the ZimaCube's PCIe x1 slot and draws power from the 12V rail.

### What it does

- Runs PiKVM inside the ZimaCube enclosure
- Full ATX power/reset control via optocouplers
- HDMI capture via Waveshare TC358743 HDMI-to-CSI board
- USB OTG to ZimaCube's internal USB 2.0 header (via USB-C adapter cable)
- Fan speed control via GPIO PWM
- Status LEDs visible through bracket window
- I2C and UART breakout headers
- PCIe signal test pads for future v3 PCIe bridge work

---

## Block Diagram

```
                          ZimaCube Pro NAS
                    ┌──────────────────────────┐
                    │                          │
                    │   PCIe x1 Slot           │
                    │   ┌──────────────┐       │      USB 2.0 9-pin
                    │   │ 12V  3.3V GND│       │      header on mobo
                    │   └──┬───┬────┬──┘       │      ┌─────────┐
                    │      │   │    │          │      │ D+ D- G │
                    └──────┼───┼────┼──────────┘      └────┬────┘
                           │   │    │                      │
    ┌──────────────────────┼───┼────┼──────────────────────┼──────────────┐
    │  PiKVM PCIe Card     │   │    │                      │              │
    │                      │   │    │                      │              │
    │  ┌───┐  ┌────┐  ┌───┴┐  │    │                 ┌────┴────┐         │
    │  │ F1├──┤ Q5 ├──┤ U1 │  │    │                 │ J4 9-pin│         │
    │  │3A │  │rev-│  │buck│  │    │                 │ NO VCC! │         │
    │  │   │  │pol │  │12>5│  │    │                 └────┬────┘         │
    │  └───┘  └────┘  └──┬─┘  │    │                     │              │
    │                     │    │    │                 ┌───┴───┐          │
    │                +5V──┤    │    │                 │  D5   │          │
    │                     │  +3V3   │                 │USBLC6 │          │
    │                     │    │    │                 │ TVS   │          │
    │  ┌──────────────────┼────┼────┼─────────┐      └───┬───┘          │
    │  │ Pogo Pin Array   │    │    │         │          │              │
    │  │                  │    │    │         │     USB-C cable          │
    │  │  TP34: +5V ──────┘    │    │         │     from Pi port        │
    │  │  TP7:  +5V_SYS        │    │         │          │              │
    │  │  TP11: +3V3 ──────────┘    │         │          │              │
    │  │  PP3:  GND ────────────────┘         │          │              │
    │  │  PP4:  GND                           │          │              │
    │  │                                      │          │              │
    │  │  GPIO vias ──┬── U2/U3 (ATX out)     │          │              │
    │  │              ├── U4/U5 (ATX sense)   │          │              │
    │  │              ├── Q4 (fan PWM)        │          │              │
    │  │              ├── J6 (I2C)            │          │              │
    │  │              └── J7 (UART)           │          │              │
    │  └──────────────────────────────────────┘          │              │
    │                                                    │              │
    │  ┌──────────┐                                      │              │
    │  │ Pi 4     │ USB-C port ──────────────────────────┘              │
    │  │ FACE DOWN│                                                     │
    │  │          │ CSI ──── Waveshare TC358743 ──── HDMI in            │
    │  └──────────┘                                                     │
    │                                                                   │
    │  D2(grn) D3(blu) D4(yel)  ← Status LEDs (bracket window)        │
    │                                                                   │
    └───────────────────────────────────────────────────────────────────┘
```

---

## Board Specs

| Parameter | Value |
|-----------|-------|
| PCB size | 150mm x 64mm |
| Layers | 2 (1.6mm FR4) |
| Form factor | Low-profile PCIe x1 card |
| Power input | 12V from PCIe slot (3A polyfuse protected) |
| Power output | 5V @ 3A (MP1584EN buck converter) |
| Copper weight | 1oz (35um) |
| Min trace/space | 0.2mm/0.2mm |
| Min drill | 0.3mm |

---

## Schematic Diagrams

### Power Supply (12V to 5V)

```
PCIe 12V (J1 pins A2,A3,B2,B3)
    │
    ▼
┌───────────┐
│ F1        │ MF-MSMF300 Polyfuse, 3A hold, 30V
│ Resettable│ Trips on overcurrent, auto-resets
└─────┬─────┘
      │ +12V_FUSED
      ▼
┌───────────┐    100k
│ Q5        │◄───/\/\/──── GND (gate pull-down)
│ AO3401A   │
│ P-MOSFET  │    Source: +12V_FUSED
│ SOT-23    │    Drain:  +12V_PROTECTED
└─────┬─────┘    Gate:   tied to source via 100k (always ON)
      │ +12V_PROTECTED
      ▼
┌───────────────────────────────────────┐
│ U1 — MP1584EN Buck Module             │
│ Input: +12V_PROTECTED                 │
│ Output: +5V @ 3A                      │
│ Pre-set trimmer to 5.00V before mount │
│ Module includes: inductor, Schottky,  │
│ feedback resistors, input/output caps │
│ Switching freq: ~1.5MHz               │
└─────┬─────────────────────────────────┘
      │ +5V
      ├──── C1 100uF/25V electrolytic (bulk)
      ├──── C2 100nF/50V ceramic (HF decoupling)
      │
      ├──── Pogo TP34 (Pi 5V power in)
      ├──── Pogo TP7 (Pi 5V_SYS backup)
      ├──── Waveshare TC358743 power
      ├──── J5 fan header pin 1
      └──── R9 → D2 green LED → GND

PCIe 3.3V (J1 pins A10,A11,B10) → +3V3 rail (direct, no regulator)
    ├──── R5 pull-up (U4 collector → GPIO21)
    ├──── R6 pull-up (U5 collector → GPIO22)
    └──── J6 I2C header pin 1
```

### ATX Control (4x PC817 Optocouplers)

```
OUTPUT — Power Button (U2):                OUTPUT — Reset Button (U3):

GPIO24 ──/\/\/── U2 pin1 (LED+)           GPIO25 ──/\/\/── U3 pin1 (LED+)
          R1                                        R2
          220R    U2 pin2 (LED-) ── GND             220R    U3 pin2 ── GND
                  U2 pin4 (coll) ──┐                        U3 pin4 ──┐
                  U2 pin3 (emit) ──┤ ATX                    U3 pin3 ──┤ ATX
                                   │ PWR_BTN                          │ RST
                                   └── J2                             └── J2


INPUT — Power LED sense (U4):              INPUT — HDD LED sense (U5):

ATX PWR_LED+ ──/\/\/── U4 pin1            ATX HDD_LED+ ──/\/\/── U5 pin1
(from J2)      R3      U4 pin2 ── LED-    (from J2)      R4      U5 pin2 ── LED-
               220R                                       220R
                                +3V3                                    +3V3
                                 │                                       │
                                R5 4.7k                                 R6 4.7k
                                 │                                       │
               U4 pin4 (coll) ──┤                      U5 pin4 (coll) ──┤
               U4 pin3 (emit) ── GND                   U5 pin3 (emit) ── GND
                                 │                                       │
                                 ├── GPIO21                              ├── GPIO22
                                 │                                       │
                                R10 1k                                  R11 1k
                                 │                                       │
                                D3 Blue LED                             D4 Yellow LED
                                 │                                       │
                                GND                                     GND
```

### USB OTG Data Path

```
   Pi 4 USB-C Port (OTG mode)
        │
        │  USB-C to 9-pin motherboard header cable
        │  (external cable, not on PCB)
        │
        ▼
   ┌──────────────────────────────────────────────┐
   │  J4 — 9-pin USB 2.0 Motherboard Header      │
   │  (standard 2x5 minus key pin)                │
   │                                              │
   │  Pin 1: VCC ── NO COPPER (not connected!)    │
   │  Pin 2: D-  ──┐                              │
   │  Pin 3: D+  ──┤                              │
   │  Pin 4: GND ──┤                              │
   │  Pin 5: VCC ── NO COPPER (not connected!)    │
   │  Pin 6: D-  ──┤ (second port, optional)      │
   │  Pin 7: D+  ──┤                              │
   │  Pin 8: GND ──┤                              │
   │  Pin 9: KEY    (blocked)                     │
   └──────┬─────────┘
          │ D+/D-
          ▼
   ┌──────────────┐
   │  D5          │ USBLC6-2SC6 (SOT-23-6)
   │  TVS/ESD     │ Bidirectional TVS diode
   │  Protection  │ Clamp voltage: 5.25V
   └──────┬───────┘ Protects against ESD on USB lines
          │
          │ Cable to ZimaCube internal USB 2.0 9-pin header
          │
          ▼
   ZimaCube motherboard USB 2.0 header
   (D+ D- GND only — VCC wire in cable NOT CONNECTED)
```

### Fan Control

```
GPIO18 (Pi pin 12) ──/\/\/── Q4 gate
                     R8 10k
                              ├── R7 10k ── GND (pull-down)
                              │
                     ┌────────┴────────┐
                     │ Q4 — 2N7002     │
                     │ N-MOSFET SOT-23 │
                     │ Gate:  FAN_GATE │
                     │ Source: GND     │
                     │ Drain:  FAN_SW  │
                     └────────┬────────┘
                              │
              J5 pin2 (fan-) ─┘
              J5 pin1 (fan+) ── +5V
                              │
              D6 1N4148 ──────┤ Flyback diode
              (K→+5V, A→fan-) │ across J5
```

---

## Pi 4 Pogo Pin Placement Guide

The Pi 4 mounts **face-down** on the PCB. Pogo pins on the PCB press upward against pads and vias on the Pi's underside.

### IMPORTANT: Pi 4 Test Pad Corrections

**The Pi 4 does NOT have USB D+/D- test pads on the bottom of the board.**

On the Pi 4, there are **no USB D+/D- test pads** on the bottom of the board. PP22 and PP23 are **Ethernet LED** test points -- shorting them will interfere with networking. USB OTG is accessed via the Pi 4's USB-C port using an adapter cable.

### Correct Pi 4 Test Points (from official Raspberry Pi 4 schematics)

| Test Point | Signal | Location on Pi 4 Bottom | Notes |
|------------|--------|------------------------|-------|
| TP34 | +5V | Near USB-C connector area | Main 5V input rail |
| TP7 | +5V_SYS | Near power management IC | System 5V rail (after ideal diode) |
| TP11 | +3.3V | Near 3.3V regulator | 3.3V verification point |
| PP3 | GND | Near USB-C connector | Ground reference |
| PP4 | GND | Near Ethernet jack | Redundant ground |

### Power Pogo Pins

| Pogo Ref | Pi 4 Pad | Net | Purpose |
|----------|----------|-----|---------|
| POGO_TP34a | TP34 | +5V | Primary 5V power feed |
| POGO_TP34b | TP34 | +5V | Redundant (same pad, two contact points) |
| POGO_TP7 | TP7 | +5V | 5V_SYS backup power path |
| POGO_TP11 | TP11 | +3V3 | 3.3V rail verification |
| POGO_PP3 | PP3 | GND | Ground |
| POGO_PP4 | PP4 | GND | Redundant ground |

### GPIO Pogo Pins (via GPIO header through-hole vias)

The Pi 4's 40-pin GPIO header has through-hole vias that are accessible from the bottom of the board. These vias are at standard 2.54mm pitch in a 2x20 grid.

| Pogo Ref | Pi Header Pin | GPIO | Function | Via Position |
|----------|---------------|------|----------|-------------|
| POGO_GPIO24 | Pin 18 | GPIO24 | ATX power button OUT | Row 9, Col 2 |
| POGO_GPIO25 | Pin 22 | GPIO25 | ATX reset button OUT | Row 11, Col 2 |
| POGO_GPIO21 | Pin 40 | GPIO21 | ATX power LED sense IN | Row 20, Col 2 |
| POGO_GPIO22 | Pin 15 | GPIO22 | ATX HDD LED sense IN | Row 8, Col 1 |
| POGO_GPIO18 | Pin 12 | GPIO18 | Fan PWM | Row 6, Col 2 |
| POGO_GPIO2 | Pin 3 | GPIO2 | I2C SDA | Row 2, Col 1 |
| POGO_GPIO3 | Pin 5 | GPIO3 | I2C SCL | Row 3, Col 1 |
| POGO_GPIO14 | Pin 8 | GPIO14 | UART TX | Row 4, Col 2 |
| POGO_GPIO15 | Pin 10 | GPIO15 | UART RX | Row 5, Col 2 |
| POGO_GND | Pin 6 | GND | GPIO ground reference | Row 3, Col 2 |

**Total pogo pins: 14** (6 power/GND + 8 GPIO + 1 GND reference - 1 shared = 14 unique pins)

### Pi 4 GPIO Header Pinout Reference

```
Looking at Pi 4 from TOP (component side), GPIO header at top-right:

            3V3  (1) (2)  5V
  GPIO2/SDA (3) (4)  5V
  GPIO3/SCL (5) (6)  GND    ◄── POGO_GND
    GPIO4   (7) (8)  GPIO14 ◄── POGO_GPIO14 (UART TX)
      GND   (9) (10) GPIO15 ◄── POGO_GPIO15 (UART RX)
   GPIO17  (11) (12) GPIO18 ◄── POGO_GPIO18 (Fan PWM)
   GPIO27  (13) (14) GND
   GPIO22  (15) (16) GPIO23 ◄── POGO_GPIO22 (HDD LED sense)
            ...
   GPIO24  (18)                 ◄── POGO_GPIO24 (ATX PWR BTN)
            ...
   GPIO25  (22)                 ◄── POGO_GPIO25 (ATX RST BTN)
            ...
   GPIO21  (40)                 ◄── POGO_GPIO21 (ATX PWR LED sense)

Note: When Pi is FACE DOWN, the pin numbering is mirrored left-right.
Verify pogo positions against a real Pi 4 before ordering PCBs.
```

### Mounting

- 4x M2.5 alignment pegs at 58 x 49mm spacing (Pi 4 mounting hole pattern)
- M2.5 screws from the top compress the Pi against pogo pin springs
- P75-E2 pogo pins provide 1.5mm travel
- Spring force ensures reliable contact at all temperature ranges

---

## USB OTG Connection

The Pi 4's USB OTG mode is accessed through its USB-C port, **not** through test pads on the bottom of the board.

### Why Not Pogo Pins for USB?

The Pi 4 has **no USB D+/D- test pads** on the bottom of the board. PP22 and PP23 exist on Pi 4 but they are **Ethernet LED signals** -- connecting pogo pins to them would interfere with networking. There is no way to access USB data from the bottom of a Pi 4 via pogo pins.

### Connection Method

1. A **USB-C male to 9-pin USB 2.0 motherboard header** cable connects the Pi 4's USB-C port to the J4 header on the PCB
2. This cable routes **externally** -- it is not part of the PCB
3. The J4 header on the PCB connects (via D5 TVS protection) to a cable going to the ZimaCube's internal USB 2.0 9-pin header
4. The ZimaCube's existing USB-A WiFi dongle stays in place -- USB OTG and WiFi work simultaneously

### J4 Header Pinout (Standard 9-pin USB 2.0 Motherboard Header)

```
       ┌─────────────┐
       │ 1   2   3   │    Pin 1: VCC  ── NOT CONNECTED ██████
       │ ■   ○   ○   │    Pin 2: USB1 D-
       │             │    Pin 3: USB1 D+
       │ 5   6   7   │    Pin 4: GND
       │ ■   ○   ○   │    Pin 5: VCC  ── NOT CONNECTED ██████
       │             │    Pin 6: USB2 D- (optional)
       │ 4   8   KEY │    Pin 7: USB2 D+ (optional)
       │ ○   ○   X   │    Pin 8: GND
       └─────────────┘    Pin 9: KEY (blocked, no pin)

   ██ = No copper trace. VCC intentionally disconnected.
```

---

## PCIe Pinout

### PCIe x1 Card Edge Power Pins (active)

| Pin | Signal | Net | Notes |
|-----|--------|-----|-------|
| A2, A3, B2, B3 | +12V | +12V | Main power input (via F1 polyfuse) |
| A10, A11, B10 | +3.3V | +3V3 | Direct to 3.3V rail |
| A17, A18, B17, B18 | GND | GND | Ground |

### PCIe x1 Signal Pins (routed to test pads only)

| Pin | Signal | Test Pad | Notes |
|-----|--------|----------|-------|
| B14 | PETp0 (TX+) | TP1 | Differential pair, 100 ohm |
| B15 | PETn0 (TX-) | TP2 | |
| A14 | PERp0 (RX+) | TP3 | Differential pair, 100 ohm |
| A15 | PERn0 (RX-) | TP4 | |
| B13 | REFCLK+ | TP5 | 100MHz reference clock |
| A13 | REFCLK- | TP6 | |
| A11 | PERST# | TP7 + J8 | Active-low reset from host |
| B11 | WAKE# | TP8 + J9 | Active-low wake signal |
| B5 | SMCLK | J6 pin 3 | PCIe SMBus clock (shared with I2C) |
| A5 | SMDAT | J6 pin 2 | PCIe SMBus data (shared with I2C) |

All high-speed signals maintain 100 ohm differential impedance routing. No active termination -- test pads only. Future v3 may add a PCIe-to-USB bridge IC.

---

## Bill of Materials

### Connectors

| Ref | Value | MPN | Qty | Notes |
|-----|-------|-----|-----|-------|
| J1 | PCIe x1 card edge | PCIE-098-02-F-D-RA | 1 | 98-pin right-angle |
| J2 | 2x5 ATX header | 67996-210HLF | 1 | Front panel ribbon cable |
| J4 | 9-pin USB 2.0 header | 67996-210HLF | 1 | **VCC NOT CONNECTED** |
| J5 | 2-pin JST-XH | B2B-XH-A(LF)(SN) | 1 | 5V fan |
| J6 | 4-pin header | M20-9990446 | 1 | I2C + PCIe SMBus |
| J7 | 3-pin header | M20-9990346 | 1 | UART debug |
| J8 | 2-pin header | M20-9990246 | 1 | PERST# (optional) |
| J9 | 2-pin header | M20-9990246 | 1 | WAKE# (optional) |

### Power Components

| Ref | Value | MPN | Qty | Notes |
|-----|-------|-----|-----|-------|
| F1 | Polyfuse 3A | MF-MSMF300 (Bourns) | 1 | 1812 SMD, 30V |
| Q5 | P-MOSFET | AO3401A | 1 | SOT-23, reverse polarity |
| U1 | Buck module | MP1584EN-LF-Z | 1 | 12V-to-5V, 3A, pre-built module |
| C1 | 100uF/25V | UVR1E101MDD1TD | 1 | Electrolytic, D8mm radial |
| C2 | 100nF/50V | GRM21BR71H104KA01L | 1 | MLCC 0805 |
| C3 | 100nF/50V | GRM21BR71H104KA01L | 1 | MLCC 0805 |

### ATX Control

| Ref | Value | MPN | Qty | Notes |
|-----|-------|-----|-----|-------|
| U2-U5 | PC817 | PC817 | 4 | DIP-4 optocouplers |
| R1-R4 | 220R | RC0805FR-07220RL | 4 | 0805, LED current limiters |
| R5, R6 | 4.7k | RC0805FR-074K7L | 2 | 0805, collector pull-ups |

### Fan / USB / LEDs

| Ref | Value | MPN | Qty | Notes |
|-----|-------|-----|-----|-------|
| Q4 | 2N7002 | 2N7002 | 1 | SOT-23 N-MOSFET |
| R7, R8 | 10k | RC0805FR-0710KL | 2 | 0805, gate resistors |
| D5 | USBLC6-2SC6 | USBLC6-2SC6 | 1 | SOT-23-6 TVS on USB D+/D- |
| D6 | 1N4148 | 1N4148 | 1 | DO-35 flyback diode |
| D2 | LED green 3mm | LTST-C191KGKT | 1 | Power good |
| D3 | LED blue 3mm | LTST-C191TBKT | 1 | ATX power state |
| D4 | LED yellow 3mm | LTST-C191YBKT | 1 | HDD activity |
| R9-R11 | 1k | RC0805FR-071KL | 3 | 0805, LED resistors |

### Mechanical / Misc

| Ref | Value | MPN | Qty | Notes |
|-----|-------|-----|-----|-------|
| PG1-4 | M2.5 pegs | -- | 4 | Pi 4 alignment, 58x49mm |
| H1-2 | M2.5 mount | -- | 2 | Waveshare TC358743 |
| TP1-8 | Test pads | -- | 8 | PCIe signal test points |
| POGO | P75-E2 | P75-E2 | 14 | 1.5mm travel pogo pins |

### External Items (not on PCB)

| Item | Notes |
|------|-------|
| USB-C to 9-pin USB 2.0 header cable | Routes Pi USB-C OTG to J4 |
| Waveshare TC358743 HDMI-to-CSI board | HDMI capture, mounts on H1/H2 |
| CSI ribbon cable (~5cm) | Waveshare to Pi CAMERA port |
| Low-profile PCIe bracket (blank) | Cut for Ethernet, HDMI, LED window |
| M2.5 x 6mm screws + nuts | Pi 4 and Waveshare mounting |

---

## PCB Layout Guidelines

### Board Layout Overview

```
Y=0  ┌────────┬──────────────────────────────────────────────────────┬─────────────┐
     │Bracket │                                                      │ POWER       │
     │ edge   │  Pi 4 footprint (pogo pin array) — centered          │ F1 Q5 U1    │
     │        │  85x56mm face-down, 4x M2.5 pegs                    │ C1 C2 C3    │
     │Status  │                                                      │             │
     │ LEDs   │  Test pad pogos    GPIO via pogos                    │ ATX optos   │
     │ D2 D3  │  (TP34,TP7,TP11,  (GPIO array,                     │ U2 U3 U4 U5 │
     │ D4     │   PP3,PP4)         center-right)                    │ R1-R6       │
     │        │                                                      │ J2 header   │
     │        │  Waveshare TC358743                                  │             │
     │        │  mount (H1 H2)                                       │             │
     │ J6 I2C │  HDMI facing bracket                                 │             │
     │ J7 UART│                                                      │             │
     │        │  USB TVS: D5 + J4 (9-pin)       Fan: Q4 R7 R8 J5 D6│             │
Y=64 ├────────┴──────────────────────────────────────────────────────┴─────────────┤
     │                    J1 — PCIe x1 Card Edge Connector (bottom edge)           │
     └─────────────────────────────────────────────────────────────────────────────┘
     X=0                         X=75                                         X=150
```

### Critical Layout Rules

**Buck Converter Noise Isolation:**

The MP1584EN switching converter operates at ~1.5MHz. High-frequency switching noise on the LX (switch node) pin, inductor, and input/output traces can couple into nearby signal traces, especially USB data lines.

- **Keep the buck converter section (U1, inductor, LX trace) as FAR as possible from USB data traces and pogo pins.** The power section is placed at X=130-148, while USB/pogo pins are at X=20-65. This provides >60mm of separation.
- **Star-ground** the buck input and output decoupling capacitors. C1, C2, and C3 ground connections should converge at a single point near U1, then connect to the ground plane via a short, wide trace or via.
- **Short, fat traces** on the switching loop: U1 IN to C3, U1 OUT to C1/C2. Minimize loop area.
- The ground pour on the bottom layer (B.Cu) provides a continuous return path. **Do not break the ground plane** under signal traces.

**Ground Loop Considerations:**

Ground loops are not a concern in this design because all ground references share the ZimaCube motherboard's ground plane: PCIe GND, USB GND (via J4), and HDMI GND (via Waveshare) all connect back to the same ZimaCube chassis ground. The PCB's bottom-layer ground pour ties everything together.

**General Rules:**

- PCIe edge connector along bottom edge (Y=64)
- Pi 4 footprint centered on board
- Waveshare between Pi and bracket
- ATX + power section on right side (away from bracket and USB)
- Status LEDs near bracket (X<18, visible through bracket window)
- Ground pour on B.Cu covers full board
- USB differential pair (D+/D-) routed as 90 ohm impedance-matched pair
- PCIe differential pairs maintain 100 ohm impedance (test pad routes only)

---

## ZimaCube Installation Guide

### Prerequisites

- ZimaCube Pro (or compatible) with available PCIe x1 slot
- Raspberry Pi 4 Model B (any RAM variant)
- PiKVM OS flashed to SD card
- Assembled PCIe card (components soldered, tested)
- USB-C to 9-pin USB 2.0 motherboard header cable
- Waveshare TC358743 HDMI-to-CSI board + CSI ribbon cable
- Low-profile PCIe bracket with cutouts
- HDMI cable (short, from rear panel to Waveshare)

### Step-by-Step Installation

1. **Power off the ZimaCube** completely. Unplug AC power.

2. **Prepare the Pi 4:**
   - Flash PiKVM OS to the SD card
   - Insert SD card into Pi 4
   - Verify the Pi 4 boots correctly on a bench setup first

3. **Prepare the PCIe card:**
   - Verify MP1584EN buck module is preset to exactly 5.00V (use a multimeter)
   - Mount the Waveshare TC358743 on H1/H2 with M2.5 screws
   - Connect CSI ribbon cable from Waveshare to Pi 4 CAMERA port

4. **Mount the Pi 4 face-down on the PCB:**
   - Align Pi 4 mounting holes with M2.5 pegs (PG1-PG4)
   - Lower Pi 4 face-down onto pogo pins
   - Secure with M2.5 screws from the top, compressing pogo springs
   - Verify all pogo pins make contact (check continuity)

5. **Connect the USB-C OTG cable:**
   - Plug the USB-C end into the Pi 4's USB-C port
   - Route the cable along the PCB edge
   - The 9-pin end will connect to J4 after the card is installed

6. **Install the PCIe card:**
   - Remove the blank PCIe bracket from the ZimaCube
   - Slide the card into the PCIe x1 slot
   - Secure with the bracket screw

7. **Connect internal cables:**
   - **USB OTG:** Connect the 9-pin cable from J4 to the ZimaCube's internal USB 2.0 header
   - **ATX:** Connect a 10-pin ribbon cable from J2 to the ZimaCube's ATX front panel header (parallel connection -- the ZimaCube's front panel is soldered to the motherboard, so no splitter needed)
   - **HDMI:** Route a short HDMI cable from the rear bracket cutout to the Waveshare board

8. **Verify before powering on:**
   - Check that J4 VCC pins are NOT connected to anything
   - Check that the ATX ribbon cable is oriented correctly
   - Ensure no cables interfere with fans or other components

9. **Power on and test:**
   - Apply AC power to the ZimaCube
   - The green LED (D2) should illuminate when the PCIe card gets power
   - Access PiKVM at the Pi's IP address via Ethernet
   - Test ATX power button, reset, and video capture

---

## JLCPCB Ordering Instructions

### Gerber Generation (KiCad 9)

1. Open `pikvm-zimacube-pcie.kicad_pcb` in KiCad 9
2. **File > Plot** (or **File > Fabrication Outputs > Gerbers**)
3. Settings:
   - Output directory: `gerbers/`
   - Layers: F.Cu, B.Cu, F.SilkS, B.SilkS, F.Mask, B.Mask, Edge.Cuts
   - Check "Use Protel filename extensions"
   - Check "Generate Gerber job file"
4. Click **Plot**
5. Click **Generate Drill Files...**
   - Format: Excellon
   - Drill units: mm
   - Zeros format: Decimal
   - Click **Generate Drill File**
6. Zip the entire `gerbers/` directory

### JLCPCB Order Settings

| Parameter | Value |
|-----------|-------|
| Base Material | FR-4 |
| Layers | 2 |
| Dimensions | 150 x 64 mm |
| PCB Qty | 5 (minimum) |
| PCB Thickness | 1.6mm |
| PCB Color | Green (or preference) |
| Surface Finish | HASL (lead-free) or ENIG |
| Copper Weight | 1oz outer |
| Gold Fingers | **Yes** (PCIe card edge) |
| Gold Finger Chamfer | 30 degrees |
| Confirm Production File | Yes |
| Remove Order Number | Specify a location |
| Min Track/Space | 6/6 mil (0.15mm) |
| Min Hole Size | 0.3mm |

### Important Notes

- **Gold fingers are required** for the PCIe card edge connector. This adds cost (~$3-5 extra) but ensures reliable contact in the PCIe slot.
- **Chamfered edges** on the card edge connector side (bottom edge, Y=64) make insertion easier.
- If JLCPCB asks about the board outline, confirm 150 x 64mm rectangle.
- Production time is typically 3-5 business days + shipping.
- For prototype quantities, standard 5-board order at JLCPCB is ~$7-12 + shipping.

---

## Build Notes

1. **Pi 4 test pad locations** -- TP34, TP7, and TP11 positions must be verified against a physical Pi 4 Model B before committing to final PCB production. The official Pi 4 schematics (available from raspberrypi.com) show approximate locations, but SMD pad positions vary slightly between Pi 4 board revisions (1.1, 1.2, 1.4, 1.5).

2. **GPIO via positions** -- Pi 4 GPIO through-hole vias are accessible from the bottom. The via grid follows 2.54mm pitch but the header is offset from the board edge. Measure against a real Pi 4 to confirm the pogo grid alignment.

3. **Buck module preset** -- The MP1584EN module MUST be preset to exactly 5.0V before installation. The trimmer pot on the module is fragile. Adjust with a multimeter connected, then lock with a drop of nail polish or thread locker.

4. **Polyfuse sizing** -- MF-MSMF300 (1812 SMD) holds at 3A, trips at 6A. Pi 4 draws ~3A max under heavy load. Waveshare adds ~0.3A. Total budget ~3.3A. The polyfuse will hold fine under normal operation but will trip if there's a short.

5. **USB VCC isolation** -- The J4 USB header intentionally has no copper on VCC pins (1 and 5). This is a safety feature, not a manufacturing defect. Do not "fix" this by adding jumper wires.

6. **Bracket cutouts** -- The rear bracket needs cutouts for:
   - Ethernet RJ45 passthrough (for an Ethernet cable from the Pi)
   - HDMI input slot (for Waveshare HDMI cable from external source)
   - LED window (for D2/D3/D4 status LEDs)
   - Fabricate from standard low-profile blank PCIe bracket stock using a Dremel or file.

7. **PCIe lane termination** -- TX/RX/REFCLK test pads have no termination. Do not connect to active PCIe devices without proper AC coupling and termination. This is for future v3 development only.

8. **ESD precautions** -- The USBLC6-2SC6 (D5) provides TVS protection on the USB data lines, but standard ESD handling practices should be followed during assembly.

---

## Connector Summary

| Ref | Type | Pinout |
|-----|------|--------|
| J1 | PCIe x1 card edge | Power + signal lanes |
| J2 | 2x5 ATX front panel | PWR_BTN, RST, PWR_LED+/-, HDD_LED+/- |
| J4 | 9-pin USB 2.0 internal | D+, D-, GND only (**NO VCC**) |
| J5 | 2-pin JST-XH fan | +5V, FAN_SW |
| J6 | 4-pin I2C | +3V3, SDA, SCL, GND |
| J7 | 3-pin UART | TX, RX, GND |
| J8 | 2-pin PERST# (optional) | PCIE_PERST_N, GND |
| J9 | 2-pin WAKE# (optional) | PCIE_WAKE_N, GND |

---

## Files

| File | Description |
|------|-------------|
| `pikvm-zimacube-pcie.kicad_pro` | KiCad 9 project file |
| `pikvm-zimacube-pcie.kicad_sch` | Schematic (text-annotation style with lib_symbols) |
| `pikvm-zimacube-pcie.kicad_pcb` | PCB layout with footprints and traces |
| `BOM.csv` | Bill of materials with real part numbers |
| `README.md` | This file |

---

## License

Wayward Signal Systems -- Internal project. Not for redistribution without permission.
