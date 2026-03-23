# v2 PCIe Card Schematic Wiring Guide

The v2 schematic starts from the same component base as v1. Before wiring:

1. **Run Annotate** (Tools → Annotate Schematic) to fix reference designators
2. **Remove J3** (USB-C power receptacle) — v2 is powered from PCIe, not USB-C
3. **Add these v2-specific components:**
   - Buck converter module: search KiCad library for `Regulator_Switching:MP1584` or use a generic 3-pin regulator symbol (VIN, VOUT, GND) + external inductor
   - P-MOSFET: `Transistor_FET:AO3401A` or similar (SOT-23, reverse polarity protection)
   - Input cap: `Device:C` 22µF (buck converter input)
   - Inductor: `Device:L` 33µH (buck converter)
   - PCIe connector: use net labels for PCIe signals (no standard KiCad symbol needed for power-only tapping)
4. **Change J4** from 4-pin to `Connector_Generic:Conn_02x05_Odd_Even` (9-pin USB header)

Then delete all wires and follow this guide.

**KiCad shortcuts:** `W` wire, `P` power symbol, `L` net label, `G` grab, `R` rotate

---

## Step 0: Place Power Symbols

- `+12V` — PCIe input power
- `+5V` — buck converter output (Pi power, fan, optocouplers)
- `+3V3` — from PCIe 3.3V rail (pull-ups, LEDs)
- `GND` — everywhere

---

## Step 1: PCIe Power Input + Buck Converter

**Circuit:** PCIe 12V → polyfuse → reverse protection MOSFET → buck converter → 5V

```
Net label "+12V_PCIe" ──→ F1 pin 1 (3A polyfuse)
                          F1 pin 2 ──→ Q5 source (P-MOSFET AO3401A)
                                       Q5 gate ──→ GND (always on, blocks reverse)
                          Q5 drain ──→ Net label "+12V_PROTECTED"

+12V_PROTECTED ──→ C_IN pin 1 (22µF input cap)
                   C_IN pin 2 ──→ GND
+12V_PROTECTED ──→ U6 VIN (MP1584EN)
                   U6 GND ──→ GND
                   U6 SW ──→ L1 pin 1 (33µH inductor)
                             L1 pin 2 ──→ +5V
                   U6 FB ──→ (feedback divider, see MP1584EN datasheet)
                   U6 EN ──→ +12V_PROTECTED (always enabled)

+5V ──→ C1 pin 1 (100µF output cap)
         C1 pin 2 ──→ GND
+5V ──→ C2 pin 1 (100nF decoupling)
         C2 pin 2 ──→ GND
```

**Note:** If using a pre-made MP1584EN module board instead of bare chip, just show it as a 3-pin block (VIN, VOUT, GND) and skip L1/FB details.

---

## Step 2: PCIe 3.3V Rail

```
Net label "+3V3_PCIe" ──→ +3V3 power symbol
```

Simple — PCIe slot provides 3.3V directly. Used for optocoupler pull-ups and status LEDs.

---

## Step 3: PCIe Signal Test Pads (optional, for documentation)

Place text labels or net labels for future reference:
```
Net labels (not connected to anything, just placed on sheet for reference):
  "PCIe_TX+" "PCIe_TX-" "PCIe_RX+" "PCIe_RX-"
  "PCIe_REFCLK+" "PCIe_REFCLK-"
  "PCIe_PERST#" "PCIe_WAKE#"
  "PCIe_SMBus_SCL" "PCIe_SMBus_SDA"
```

---

## Steps 4-7: ATX Control (identical to v1)

Same circuits as v1 WIRING-GUIDE.md Steps 1-4:
- **U1 + R1:** GPIO24 → 220Ω → PC817 → ATX PWR_BTN
- **U2 + R2:** GPIO25 → 220Ω → PC817 → ATX RST
- **U3 + R3 + R5:** ATX PWR_LED → 220Ω → PC817 → 4.7kΩ pull-up → GPIO21
- **U4 + R4 + R6:** ATX HDD_LED → 220Ω → PC817 → 4.7kΩ pull-up → GPIO22

---

## Step 8: J2 ATX Front Panel Header (2×5)

Same as v1:
```
J2 pin 1  ──→ "ATX_PLED+"      J2 pin 2  ──→ "ATX_PLED-"
J2 pin 3  ──→ "ATX_PWR+"       J2 pin 4  ──→ "ATX_PWR-"
J2 pin 5  ──→ "ATX_HLED+"      J2 pin 6  ──→ "ATX_HLED-"
J2 pin 7  ──→ "ATX_RST+"       J2 pin 8  ──→ "ATX_RST-"
J2 pin 9  ──→ GND              J2 pin 10 ──→ (no connect)
```

---

## Step 9: USB OTG via 9-pin Header (J4)

**⚠️ CRITICAL: VCC pins must NOT connect to +5V!**

Standard 9-pin USB 2.0 motherboard header pinout:
```
J4 pin 1  ──→ NO CONNECT (VCC — deliberately isolated!)
J4 pin 2  ──→ Net label "USB_DM_A" (D- port A)
J4 pin 3  ──→ Net label "USB_DP_A" (D+ port A)
J4 pin 4  ──→ GND
J4 pin 5  ──→ (key pin, blocked)
J4 pin 6  ──→ NO CONNECT (VCC — deliberately isolated!)
J4 pin 7  ──→ Net label "USB_DM_B" (D- port B, optional)
J4 pin 8  ──→ Net label "USB_DP_B" (D+ port B, optional)
J4 pin 9  ──→ GND
```

USB data lines go through TVS protection:
```
USB_DP_A ──→ U5 (USBLC6-2SC6) I/O ──→ (to Pi via external USB-C cable)
USB_DM_A ──→ U5 I/O ──→ (to Pi via external USB-C cable)
U5 VCC ──→ +3V3
U5 GND ──→ GND
```

**Note:** The Pi connects to J4 via a USB-C to 9-pin cable. The cable's VCC wire should be cut as an extra safety measure (belt and suspenders with the PCB VCC isolation).

---

## Step 10: Fan Control (Q1 + R7 + D6 + J5)

Same as v1:
```
"GPIO18" ──→ Q1 gate (2N7002) + R7 (10kΩ) to GND
J5 pin 1 (+) ──→ +5V + D6 cathode
J5 pin 2 (-) ──→ Q1 drain + D6 anode
Q1 source ──→ GND
```

---

## Step 11: Status LEDs (D1-D3 + R8-R10)

Same as v1:
```
+5V ──→ R8 (1kΩ) ──→ D1 green ──→ GND    (power good)
"GPIO21" ──→ R9 (1kΩ) ──→ D2 blue ──→ GND  (ATX power mirror)
"GPIO22" ──→ R10 (1kΩ) ──→ D3 yellow ──→ GND (HDD mirror)
```

---

## Step 12: Pogo Pin Connections (replaces J1 GPIO header in v1)

In v2, the Pi connects via pogo pins instead of a GPIO header. Represent these as net labels on the schematic connecting to the circuits:

**Power pogo pins:**
```
+5V ──→ Net label "POGO_TP34" (Pi 5V test pad)
+5V ──→ Net label "POGO_TP7" (Pi 5V_SYS, redundant)
GND ──→ Net label "POGO_GND" (multiple Pi GND test pads)
```

**GPIO pogo pins (connect to same nets as the circuits):**
```
Net label "GPIO24" ──→ "POGO_PIN18" (Pi GPIO header pin 18 via)
Net label "GPIO25" ──→ "POGO_PIN22"
Net label "GPIO21" ──→ "POGO_PIN40"
Net label "GPIO22" ──→ "POGO_PIN15"
Net label "GPIO18" ──→ "POGO_PIN12"
Net label "GPIO2"  ──→ "POGO_PIN3" (I2C SDA)
Net label "GPIO3"  ──→ "POGO_PIN5" (I2C SCL)
Net label "GPIO14" ──→ "POGO_PIN8" (UART TX)
Net label "GPIO15" ──→ "POGO_PIN10" (UART RX)
GND ──→ "POGO_PIN6"
```

**Tip:** You can represent the pogo pin array as a custom symbol or just as a block of net labels on the schematic. The PCB footprint is where the actual pogo pin pad positions matter.

---

## Step 13: I2C Breakout Header (J6, 4-pin)

```
J6 pin 1 ──→ +3V3
J6 pin 2 ──→ "GPIO2" (SDA) + "PCIe_SMBus_SDA" (bonus: shared I2C bus)
J6 pin 3 ──→ "GPIO3" (SCL) + "PCIe_SMBus_SCL"
J6 pin 4 ──→ GND
```

---

## Step 14: UART Breakout Header (J7, 3-pin)

```
J7 pin 1 ──→ "GPIO14" (TX)
J7 pin 2 ──→ "GPIO15" (RX)
J7 pin 3 ──→ GND
```

---

## Step 15: Waveshare CSI Mount

No electrical connections on schematic — just mechanical mounting holes on the PCB. Add a text note on the schematic:
```
"Waveshare TC358743 CSI board mounts via 2x M2.5 standoffs.
CSI ribbon cable connects to Pi CAMERA port.
HDMI input connects via external cable through PCIe bracket."
```

---

## Step 16: Final Checks

1. **Run Annotate** (Tools → Annotate Schematic)
2. **Run ERC** (Inspect → Electrical Rules Check)
3. Add "no connect" flags to unused pins (especially J4 pins 1, 5, 6)
4. Verify all power symbols placed
5. Verify net labels match between pogo pins and circuit blocks
6. Add text notes for PCIe test pads and Waveshare mount
7. Save!

---

## Key Differences from v1

| Feature | v1 HAT | v2 PCIe |
|---------|--------|---------|
| Power source | J3 USB-C → polyfuse → Schottky → 5V | PCIe 12V → polyfuse → P-MOSFET → buck → 5V |
| Pi connection | 2×20 GPIO header (J1) | Pogo pins (TP34, GND, GPIO vias) |
| USB OTG | 4-pin header (J4) | 9-pin motherboard header (J4), VCC isolated |
| Extra components | — | Buck converter, inductor, P-MOSFET, input cap |
| Removed | — | J3 (USB-C), D5 (Schottky), J1 (GPIO header) |
