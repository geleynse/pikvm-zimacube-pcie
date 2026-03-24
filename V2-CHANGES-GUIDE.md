# v2 PCIe — Schematic Changes from v1 Base

The v2 schematic starts as a fresh copy of v1 (commit `5d9f974`). These changes convert it from a USB-C-powered HAT to a self-powered PCIe card with standby power survivability.

**Time estimate:** 45-60 minutes in KiCad schematic editor.

---

## Starting Point (v1 copy as-is)

30 components, 81 wires, 35 no-connects, 0 ERC errors.

**Components present:**

| Ref | Value | Lib | Role |
|-----|-------|-----|------|
| J1 | Pi_GPIO_2x20 | Connector_Generic:Conn_02x20_Odd_Even | GPIO header (bottom) |
| J2 | ATX_FrontPanel_2x5 | Connector_Generic:Conn_02x05_Odd_Even | ATX ribbon cable |
| **J3** | **USB_C_Receptacle** | **Connector:USB_C_Receptacle** | **⬅ REMOVE (power input)** |
| J5 | Fan_JST_XH | Connector_Generic:Conn_01x02 | Fan header |
| J6 | I2C_Breakout | Connector_Generic:Conn_01x04 | I2C |
| J7 | UART_Breakout | Connector_Generic:Conn_01x03 | UART |
| U1-U4 | PC817 | Isolator:PC817 | ATX optocouplers |
| Q1 | 2N7002 | Transistor_FET:2N7002 | Fan PWM |
| F1 | PPTC_3A | Device:Polyfuse | Overcurrent protection |
| D1-D3 | LEDs | Device:LED | Status LEDs |
| D4 | 1N4148 | Device:D | Fan flyback diode |
| R1-R4 | 220R | Device:R | Optocoupler drive |
| R5 | 4.7k | Device:R | 3.3V pull-up (U3/GPIO21 power LED sense) |
| R6 | 4.7k | Device:R | 3.3V pull-up (U4/GPIO22 HDD LED sense) |
| R7 | 10k | Device:R | Fan MOSFET Q1 gate pull-down |
| R8 | 1k | Device:R | LED D2 (blue) current limit |
| R9 | 1k | Device:R | LED D3 (yellow) current limit |
| R10 | 1k | Device:R | LED D1 (green) current limit |
| **R11** | **5.1k** | **Device:R** | **⬅ REMOVE (USB-C CC1 pull-down)** |
| **R12** | **5.1k** | **Device:R** | **⬅ REMOVE (USB-C CC2 pull-down)** |
| C1 | 100uF | Device:C | Bulk cap |
| C2 | 100nF | Device:C | HF decoupling |

**Not present (already removed from v1):** J4 (OTG header), U5 (USBLC6), D5 (Schottky SS14)

---

## Design Overview: Dual-Power Architecture

```
                     HOST ON                              HOST OFF (S5)
                    ┌──────────────────────┐            ┌──────────────────┐
  PCIe 12V (25W) ──→ Q5 rev-pol → U6 buck ──→ 5V ──┐  │  PCIe 12V: DEAD  │
                    │            12V→5V     │        │  │                  │
                    └──────────────────────┘        │  │  USB 5VSB: ALIVE │
                                                     ▼  └────────┬─────────┘
                                              ┌──────────┐       │
  USB 9-pin VCC ──→ U7 (LM66100) ──→ 5VSB ──→│ U7+U8    │       │
  (standby 5V)     ideal diode #1             │ OR-ing   │──→ +5V rail ──→ Pi
                                              │ outputs  │
  Buck 5V output ──→ U8 (LM66100) ──→ 5V ───→│ tied     │
                     ideal diode #2           └──────────┘

  Host ON:  Buck 5V wins (~5.0V vs ~4.8V USB). Full power.
  Host OFF: USB 5VSB takes over. Pi stays alive at idle.
  Backfeed: Blocked by LM66100 (< 0.1µA reverse current).
```

The LM66100 dual-power design also eliminates the MOGOOD splitter cable from v1 — a standard USB-C to 9-pin header cable works unmodified since the ideal diodes prevent backfeed.

---

## Step-by-Step

### Step 0: Update Title Block

1. **File → Page Settings**
2. Title: `ZimaCube PiKVM PCIe Card v2`
3. Rev: `v2`
4. Comment 2: `PCIe x1 — 150x64mm 2-layer, dual-power (PCIe + USB 5VSB)`

---

### Step 1: Remove USB-C Power Input

Delete these 3 components and all their wires:

1. **J3** (USB_C_Receptacle) — select all connected wires, delete
2. **R11** (5.1kΩ) — CC1 pull-down
3. **R12** (5.1kΩ) — CC2 pull-down
4. Delete any orphaned +5V, GND, or PWR_FLAG symbols that were only connected to J3

**Keep F1** (polyfuse) — it stays in the power path but will be rewired.

**Disconnect F1** from the old J3 power path. Leave it floating for now — we'll reconnect it in Step 6.

You should have a gap in the power section. The rest of the schematic (ATX, fan, LEDs, GPIO, I2C, UART) is untouched.

---

### Step 2: Add PCIe Edge Connector (J8)

1. Press `A` (Add Symbol)
2. Search: **`Bus_PCI_Express_x1`** → library: **`Connector:Bus_PCI_Express_x1`**
3. Place it where J3 used to be (left side of power section)
4. Reference: **J8**, Value: `PCIe_x1`

**Wiring:**
```
J8 +12V pins (A2, A3, B1, B2) ──→ Wire together → Net label "+12V"
J8 +3V3 pins (A10, A11, B8)   ──→ Wire to existing +3V3 power symbols
J8 GND pins (A1, A4-A9, etc.) ──→ GND symbols
All unused pins                ──→ No Connect (X) symbols
```

Place a **PWR_FLAG** on the `+12V` net (ERC requires it for the new power source).

**Note:** The full PCIe symbol has ~36 pins. Most are data/clock that we don't use. Place No Connect on all unused pins to keep ERC clean.

---

### Step 3: Add Reverse Polarity Protection (Q5 + R13)

1. **`AO3401A`** — library: **`Transistor_FET:AO3401A`** (SOT-23, P-MOSFET)
   - Reference: **Q5**, Value: `AO3401A`
2. **`R`** — library: **`Device:R`**
   - Reference: **R13**, Value: `100k`

**Wiring:**
```
Net "+12V"         ──→ Q5 Source (S)
                       Q5 Gate (G)  ──→ R13 pin 1
                                       R13 pin 2 ──→ GND
                       Q5 Drain (D) ──→ Net "+12V_PROTECTED"
```

Gate pulled to GND via 100kΩ → VGS always negative → MOSFET always ON. Reversed polarity → VGS positive → MOSFET OFF → protection.

---

### Step 4: Add Buck Converter (U6: MP1584EN module)

The MP1584EN is not in standard KiCad 9 libs. Create a **custom symbol** (SOIC-8, 8 pins + exposed GND pad) or use a generic regulator as a stand-in during schematic capture.

**Components for the buck converter section:**

| Ref | Value | Library/Package | Role |
|-----|-------|----------------|------|
| U6 | MP1584EN | Custom symbol / SOIC-8 + exposed pad | Buck converter IC |
| L1 | 33µH | Inductor_SMD (10×10mm shielded, ≥3A) | Power inductor |
| D7 | SS34 | Device:D_Schottky / SMA | Freewheeling diode |
| C6 | 22µF/25V | Device:C / 1206 ceramic | Input cap |
| C7 | 22µF/25V | Device:C / 1206 ceramic | Output cap |
| C8 | 100nF/25V | Device:C / 0805 ceramic | Bootstrap cap |
| R14 | 52.3kΩ 1% | Device:R / 0805 | Feedback top (sets Vout) |
| R15 | 10kΩ 1% | Device:R / 0805 | Feedback bottom |

**MP1584EN Pinout (SOIC-8):**
```
Pin 1: BST   — bootstrap (100nF cap to SW)
Pin 2: GND   — ground (+ exposed pad underneath)
Pin 3: SW    — switch output (to inductor)
Pin 4: VIN   — power input (12V)
Pin 5: EN    — enable (tie to VIN = always on)
Pin 6: FB    — feedback (voltage divider midpoint)
Pin 7: COMP  — compensation (leave floating or add RC per datasheet)
Pin 8: FREQ  — frequency set (tie to GND for default ~1.5MHz)
```

**Wiring:**
```
Net "+12V_PROTECTED" ──→ U6 pin 4 (VIN)
                         U6 pin 5 (EN) ──→ "+12V_PROTECTED" (always enabled)
                         U6 pin 2 (GND) ──→ GND
                         U6 pin 8 (FREQ) ──→ GND (default frequency)
                         U6 exposed pad ──→ GND

C6 (22µF input): "+12V_PROTECTED" to GND (close to U6 pin 4)

U6 pin 1 (BST) ──→ C8 (100nF) ──→ U6 pin 3 (SW)

U6 pin 3 (SW) ──→ L1 pin 1 (33µH inductor)
                   L1 pin 2 ──→ Net "+5V_BUCK"

D7 (SS34): Cathode to U6 pin 3 (SW), Anode to GND (freewheeling)

C7 (22µF output): "+5V_BUCK" to GND (close to L1 output)

Feedback divider:
"+5V_BUCK" ──→ R14 (52.3kΩ) ──→ U6 pin 6 (FB) ──→ R15 (10kΩ) ──→ GND

Output voltage: V_OUT = 0.8V × (1 + 52.3k/10k) = 4.98V ≈ 5.0V
```

**PCB layout tips:**
- Keep C6, U6, D7, L1, C7 tight — short high-current loops reduce EMI
- SW trace is the noisy switching node — keep short and wide, no thin traces
- FB trace is sensitive — route away from SW, keep short to divider resistors
- GND exposed pad needs thermal relief vias to ground pour
- Input and output caps: place as close as possible to their respective pins

---

### Step 5: Add 9-Pin USB Motherboard Header (J4)

1. **`Conn_02x05_Odd_Even`** — library: **`Connector_Generic:Conn_02x05_Odd_Even`**
   - Reference: **J4**, Value: `USB_9Pin_Header`

This header provides **both** OTG data and standby power from the ZimaCube motherboard.

**Standard USB 2.0 9-pin motherboard header pinout:**
```
Pin 1:  VCC  ──→ Net "+5V_USB_SB" (standby power input!)
Pin 2:  VCC  ──→ Net "+5V_USB_SB" (tie to pin 1)
Pin 3:  D-   ──→ No Connect (X) — data goes through external cable
Pin 4:  D-   ──→ No Connect (X) — port 2, unused
Pin 5:  D+   ──→ No Connect (X) — data goes through external cable
Pin 6:  D+   ──→ No Connect (X) — port 2, unused
Pin 7:  GND  ──→ GND
Pin 8:  GND  ──→ GND
Pin 9:  Key  ──→ No Connect (X) — blocked pin
Pin 10: (no pin / shrouded key)
```

**⚠️ VCC is connected** — through the LM66100 ideal diode (Step 6). No backfeed.

**⚠️ D+/D- are NOT connected on the PCB.** OTG data goes through an external USB-C to 9-pin cable from the **Pi 4's own USB-C port** to this header. The Pi's USB-C is the only port that supports gadget/device mode for PiKVM. The cable plugs into J4's corresponding socket on the ZimaCube motherboard side — this header is just the receiving end.

**⚠️ USB 5VSB standby power requirement:** The USB header must provide ≥600mA on the 5V pins in standby (S5) state for the Pi to survive host power-off. Most ATX PSUs provide 2-3A on the 5VSB rail. Verify the ZimaCube's BIOS has **"USB Power in Standby"** or **"ErP Ready: Disabled"** (ErP disables standby power to save energy).

Place a **PWR_FLAG** on the `+5V_USB_SB` net.

---

### Step 6: Add Dual-Power OR-ing Circuit (U7 + U8: 2× LM66100DCK)

Two ideal diode controllers with outputs tied = automatic power switchover.

**Add symbols:**
1. **`LM66100DCK`** × 2 — library: **`Power_Management:LM66100DCK`** (SOT-23-6)
   - Reference: **U7** (USB standby path), **U8** (PCIe buck path)
2. **`C`** × 3 — library: **`Device:C`**
   - Reference: **C3** (1µF, 0805, U7 input bypass)
   - Reference: **C4** (1µF, 0805, U8 input bypass)
   - Reference: **C5** (470µF, radial electrolytic, USB 5VSB bulk cap — absorbs inrush current during Pi startup on standby power and smooths voltage sag)

**LM66100DCK Pinout:**
```
Pin 1: VIN  — power input
Pin 2: GND  — ground
Pin 3: ~CE  — chip enable (active low — tie to GND = always on)
Pin 4: NC   — no connect
Pin 5: ST   — status (open collector, optional — tie to no-connect for now)
Pin 6: VOUT — power output (ideal diode, outputs OR together)
```

**Wiring U7 (USB standby path):**
```
Net "+5V_USB_SB"  ──→ U7 pin 1 (VIN)
                      U7 pin 2 (GND)  ──→ GND
                      U7 pin 3 (~CE)  ──→ GND
                      U7 pin 4 (NC)   ──→ No Connect (X)
                      U7 pin 5 (ST)   ──→ No Connect (X)
                      U7 pin 6 (VOUT) ──→ Net "+5V_OR"

C3 (1µF): "+5V_USB_SB" to GND (close to U7)
C5 (470µF electrolytic): "+5V_USB_SB" to GND (bulk cap — place near J4)
```

**Wiring U8 (PCIe buck path):**
```
Net "+5V_BUCK"  ──→ U8 pin 1 (VIN)
                    U8 pin 2 (GND)  ──→ GND
                    U8 pin 3 (~CE)  ──→ GND
                    U8 pin 4 (NC)   ──→ No Connect (X)
                    U8 pin 5 (ST)   ──→ No Connect (X)
                    U8 pin 6 (VOUT) ──→ Net "+5V_OR"

C4 (1µF): "+5V_BUCK" to GND (close to U8)
```

**Connect OR-ed output to polyfuse:**
```
Net "+5V_OR" ──→ F1 pin 1 (polyfuse input)
                 F1 pin 2 ──→ +5V rail (existing, feeds Pi and all loads)
```

**Complete power path:**
```
PCIe 12V → Q5 (rev-pol) → U6 (buck 12V→5V) → +5V_BUCK → U8 (LM66100) ─┐
                                                                           ├→ +5V_OR → F1 → +5V
USB 9-pin VCC (5VSB) → +5V_USB_SB → U7 (LM66100) ───────────────────────┘
```

---

### Step 7: Run ERC

1. **Inspect → Electrical Rules Check**
2. Expected issues to fix:
   - Unconnected PCIe pins → No Connect (X) symbols
   - New power nets need PWR_FLAG: `+12V`, `+5V_USB_SB`
   - Existing PWR_FLAGs on +5V and GND should still be valid
3. Target: **0 errors, 0 warnings**

---

### Step 8: Commit

```bash
cd ~/code/pikvm-zimacube-pcie
git add -A
git commit -m "feat: v2 schematic — PCIe power + USB 5VSB dual-power with LM66100 OR-ing

- Remove: J3 (USB-C), R11/R12 (CC pull-downs)
- Add: J8 (PCIe x1), Q5 (AO3401A rev-pol), U6 (MP1584EN buck)
- Add: J4 (9-pin USB header, VCC for standby + data cable mount)
- Add: U7+U8 (2x LM66100DCK ideal diode OR-ing)
- Pi survives host S5 on USB standby power
- OTG via external USB-C to 9-pin cable (no MOGOOD needed)"
```

---

## Component Summary

### Remove from v1 (3 components)

| Ref | Value | Why |
|-----|-------|-----|
| J3 | USB_C_Receptacle | No USB-C power in v2 |
| R11 | 5.1kΩ | USB-C CC1 pull-down |
| R12 | 5.1kΩ | USB-C CC2 pull-down |

### Add for v2 (8 components)

| Ref | Value | KiCad Library Symbol | Package | Notes |
|-----|-------|---------------------|---------|-------|
| J8 | PCIe_x1 | `Connector:Bus_PCI_Express_x1` | Edge connector | 12V + 3.3V + GND |
| J4 | USB_9Pin_Header | `Connector_Generic:Conn_02x05_Odd_Even` | 2×5 pin header | Standby 5V + cable mount for OTG |
| Q5 | AO3401A | `Transistor_FET:AO3401A` | SOT-23 | Reverse polarity protection |
| R13 | 100kΩ | `Device:R` | 0805 | Q5 gate pull-down |
| U6 | MP1584EN | Custom symbol | SOIC-8 + exposed pad | 12V→5V buck converter IC |
| L1 | 33µH | `Inductor_SMD` | 10×10mm shielded | Buck power inductor |
| D7 | SS34 | `Device:D_Schottky` | SMA | Buck freewheeling diode |
| C6 | 22µF/25V | `Device:C` | 1206 ceramic | Buck input cap |
| C7 | 22µF/25V | `Device:C` | 1206 ceramic | Buck output cap |
| C8 | 100nF/25V | `Device:C` | 0805 ceramic | Bootstrap cap |
| R14 | 52.3kΩ 1% | `Device:R` | 0805 | Feedback divider top |
| R15 | 10kΩ 1% | `Device:R` | 0805 | Feedback divider bottom |
| U7 | LM66100DCK | `Power_Management:LM66100DCK` | SOT-23-6 | Ideal diode — USB standby path |
| U8 | LM66100DCK | `Power_Management:LM66100DCK` | SOT-23-6 | Ideal diode — PCIe buck path |
| C3 | 1µF | `Device:C` | 0805 | U7 input bypass |
| C4 | 1µF | `Device:C` | 0805 | U8 input bypass |
| C5 | 470µF/10V | `Device:C` | Radial electrolytic | USB 5VSB bulk cap (inrush/sag) |

### Keep from v1 (27 components, unchanged)

Everything else: J1, J2, J5-J7, U1-U4, Q1, F1, D1-D4, R1-R10, C1-C2.

### Modified from v1

| Ref | Change | Why |
|-----|--------|-----|
| F1 | Rewired: now after OR-ing output (was after J3 Schottky) | Protects combined 5V rail |

### Net Names

| Net | Source | Description |
|-----|--------|-------------|
| `+12V` | J8 PCIe connector | Raw 12V from PCIe slot |
| `+12V_PROTECTED` | Q5 drain | After reverse polarity protection |
| `+5V_BUCK` | U6 VOUT | 5V from buck converter |
| `+5V_USB_SB` | J4 VCC pins | 5V standby from USB header |
| `+5V_OR` | U7+U8 VOUT (tied) | OR-ed 5V before polyfuse |
| `+5V` | F1 output | Main rail to Pi and all loads |

---

## BOM Cost (v2 additions only)

| Part | ~Cost | Notes |
|------|-------|-------|
| MP1584EN IC | $0.50 | SOIC-8, widely available |
| 33µH inductor | $0.40 | Shielded 10×10mm |
| SS34 Schottky | $0.15 | SMA package |
| 2× LM66100DCK | $1.50 | SOT-23-6 |
| AO3401A | $0.30 | SOT-23 P-MOSFET |
| 470µF electrolytic | $0.20 | USB standby bulk cap |
| Ceramic caps (4×) | $0.30 | 22µF×2, 1µF×2, 100nF |
| Resistors (3×) | $0.10 | 100k, 52.3k, 10k |
| PCIe edge connector | $0.50 | Or gold fingers on PCB edge |
| **Total additions** | **~$4** | On top of v1 BOM (~$10) |
