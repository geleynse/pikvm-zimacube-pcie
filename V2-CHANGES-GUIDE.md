# v2 PCIe — Schematic Changes from v1 Base

The current v2 schematic is a copy of v1 (commit `9168fc3`). It passes ERC because v1 was clean. These changes convert it from a USB-C-powered HAT to a PCIe-powered card with standby power survivability.

**Time estimate:** 45-60 minutes in KiCad schematic editor.

---

## Design Overview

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

  When host ON:  Buck 5V wins (higher voltage, ~5.0V vs ~4.8V USB)
  When host OFF: USB 5VSB takes over automatically (Pi stays alive)
  Reverse current: blocked by LM66100 (< 0.1µA)
```

**Why two LM66100s?** Each one is a single-input ideal diode. With outputs tied together, whichever input is higher supplies the load. No backfeed between PCIe buck and USB 5VSB. No switching lag — it's continuous OR-ing.

---

## Summary of Changes

| Action | Components | Why |
|--------|-----------|-----|
| **Remove** | J3 (USB-C), D5 (Schottky SS14), R11/R12 (CC pull-downs) | No USB-C power input on v2 — power comes from PCIe 12V |
| **Add** | PCIe edge connector, MP1584EN buck, AO3401A P-MOSFET, 100kΩ gate pull-down | 12V→5V primary power supply from PCIe slot |
| **Add** | 2× LM66100DCK ideal diodes, 2× 1µF bypass caps | Dual-power OR-ing: PCIe 5V + USB 5VSB standby |
| **Add** | 9-pin USB motherboard header (replaces J4) | OTG data + standby 5V power from ZimaCube mobo |
| **Add** | USB_DP / USB_DN net labels | Route OTG data from Pi USB-C port to 9-pin header |
| **Modify** | Title block | Update to "v2 PCIe Card" |

---

## Step-by-Step

### Step 0: Update Title Block

1. **File → Page Settings**
2. Title: `ZimaCube PiKVM PCIe Card v2`
3. Rev: `v2`
4. Comment 2: `PCIe x1 — 150x64mm 2-layer, dual-power (PCIe + USB 5VSB)`

---

### Step 1: Remove USB-C Power Input

Delete these components and all their wires:

1. **J3** (USB_C_Receptacle) — select, delete
2. **D5** (SS14 Schottky diode) — was between F1 and +5V
3. **R11** (5.1kΩ) — CC1 pull-down
4. **R12** (5.1kΩ) — CC2 pull-down
5. Any associated +5V, GND, or PWR_FLAG symbols that become orphaned

**Leave F1 (polyfuse) in place** — it stays in the power path.

Clean up any dangling wires. You should have a gap in the power section now.

---

### Step 2: Add PCIe Edge Connector

1. Press `A` (Add Symbol)
2. Search for **`Bus_PCI_Express_x1`** (library: `Connector:Bus_PCI_Express_x1`)
   - This is the full PCIe x1 symbol with all pins correctly labeled
   - **Fallback** if you want simpler: `Connector_Generic:Conn_02x04_Odd_Even` with manual labels
3. Place it on the left side where J3 used to be
4. Reference: **J8** (or next available)
5. Value: `PCIe_x1`

**PCIe power pins we care about:**
- +12V: pins A2, A3, B1, B2 (multiple for current sharing)
- +3.3V: pins A10, A11, B8 (for pull-up resistors — existing v1 usage)
- GND: pins A1, A4-A9, B4-B7, B9 (many ground pins)
- All other pins (data lanes, REFCLK, etc.): **No Connect** (X symbol)

**Wiring:**
```
J8 +12V pins ──→ Wire to net label "+12V"
J8 +3V3 pins ──→ Wire to existing +3V3 rail
J8 GND pins  ──→ GND symbols
All unused    ──→ No Connect (X) symbols
```

**Note:** The full PCIe symbol has ~36 pins. Most are data/clock that we don't use. Place No Connect on all unused pins to keep ERC clean.

---

### Step 3: Add Reverse Polarity Protection (Q5 + R13)

1. Add symbol: **`AO3401A`** (library: `Transistor_FET:AO3401A`) — this is the actual part
   - Reference: **Q5**
   - Value: `AO3401A`
   - Pin order: Gate, Drain, Source (GDS) — matches SOT-23 pinout
   - **Alternative:** `Transistor_FET:Q_PMOS_GDS` (generic P-MOSFET, same pinout)
2. Add symbol: **`R`** (library: `Device:R`)
   - Reference: **R13**
   - Value: `100k`

**Wiring:**
```
Net "+12V" ──→ Q5 Source (pin S)
                Q5 Gate (pin G) ──→ R13 pin 1
                                    R13 pin 2 ──→ GND
                Q5 Drain (pin D) ──→ Net "+12V_PROTECTED"
```

**How it works:** Gate pulled to GND via 100kΩ → P-MOSFET always ON (VGS is negative relative to source). If polarity reverses, VGS goes positive, MOSFET turns off.

---

### Step 4: Add Buck Converter (U6: MP1584EN module)

1. The MP1584EN is a **pre-built module** (not bare IC with external passives). It's NOT in the standard KiCad library. Best options:
   - **Option A (recommended):** Use `Connector_Generic:Conn_01x03` as a 3-pin header (VIN, VOUT, GND). Label it clearly. The module solders to header pins on the PCB.
   - **Option B:** Use `Regulator_Linear:L7805` or similar 3-pin regulator symbol as a stand-in (same VIN/VOUT/GND pinout). Change the value to `MP1584EN_Module`.
   - Reference: **U6**
   - Value: `MP1584EN`
2. The module has its own inductor, Schottky, and feedback resistors built in. You just connect 3 wires.

**Wiring:**
```
Net "+12V_PROTECTED" ──→ U6 VIN
                         U6 VOUT ──→ Net "+5V_BUCK"
                         U6 GND  ──→ GND
```

**Note:** The buck output goes to `+5V_BUCK` (not directly to the +5V rail). It feeds through the ideal diode OR-ing circuit (Step 6) before reaching the main +5V rail.

---

### Step 5: Replace J4 with 9-Pin USB Motherboard Header

The v1 J4 was a generic 4-pin OTG data header. Replace it with the full 9-pin:

1. Delete existing **J4**
2. Add symbol: **`Conn_02x05_Odd_Even`** (library: `Connector_Generic:Conn_02x05_Odd_Even`)
   - Reference: **J4**
   - Value: `USB_9Pin_Header`
3. Place in the USB section

**Standard USB 2.0 9-pin motherboard header pinout:**
```
Pin 1:  VCC   → Net "+5V_USB_SB" (standby power — NOW CONNECTED for dual-power)
Pin 2:  VCC   → Net "+5V_USB_SB" (tie to pin 1)
Pin 3:  D-    (Port 1)
Pin 4:  D-    (Port 2, unused)
Pin 5:  D+    (Port 1)
Pin 6:  D+    (Port 2, unused)
Pin 7:  GND
Pin 8:  GND
Pin 9:  Key   (blocked pin, no connect)
Pin 10: (no pin / shrouded key)
```

**⚠️ VCC is now CONNECTED** (changed from v1 / earlier v2 draft). The VCC pins carry USB 5V standby power which feeds through the ideal diode OR-ing circuit. The LM66100s prevent backfeed between the buck converter output and the USB 5VSB rail — this is the whole point of the dual-power design.

**Wiring:**
```
J4 Pin 1 (VCC) ──→ Net label "+5V_USB_SB"
J4 Pin 2 (VCC) ──→ Net label "+5V_USB_SB" (or wire to pin 1)
J4 Pin 3 (D-)  ──→ U5 (USBLC6 TVS) ──→ Net label "USB_DN"
J4 Pin 5 (D+)  ──→ U5 (USBLC6 TVS) ──→ Net label "USB_DP"
J4 Pin 7 (GND) ──→ GND
J4 Pin 8 (GND) ──→ GND
J4 Pin 4, 6    ──→ No Connect symbol (X)  (unused port 2)
J4 Pin 9 (Key) ──→ No Connect symbol (X)
```

The USB_DP/USB_DN labels connect to the Pi's USB data lines (through the OTG cable from Pi USB-C port).

---

### Step 6: Add Dual-Power OR-ing Circuit (U7 + U8: 2× LM66100DCK)

This is the key new feature. Two ideal diode controllers prevent backfeed while allowing automatic switchover between PCIe 5V (primary) and USB 5VSB (standby).

1. Add symbol: **`LM66100DCK`** (library: `Power_Management:LM66100DCK`) × 2
   - Reference: **U7** (USB standby path)
   - Reference: **U8** (PCIe buck path)
   - Value: `LM66100DCK` for both
2. Add symbol: **`C`** (library: `Device:C`) × 2
   - Reference: **C3** — Value: `1uF` (U7 input bypass)
   - Reference: **C4** — Value: `1uF` (U8 input bypass)

**LM66100DCK Pinout:**
```
Pin 1: VIN   — power input
Pin 2: GND   — ground
Pin 3: ~CE   — chip enable (active low, tie to GND to enable)
Pin 4: NC    — no connect
Pin 5: ST    — status output (open collector, power good)
Pin 6: VOUT  — power output (ideal diode)
```

**Wiring U7 (USB standby path):**
```
Net "+5V_USB_SB" ──→ U7 pin 1 (VIN)
                     U7 pin 2 (GND)  ──→ GND
                     U7 pin 3 (~CE)  ──→ GND (always enabled)
                     U7 pin 4 (NC)   ──→ No Connect (X)
                     U7 pin 5 (ST)   ──→ No Connect (X) (or optional LED)
                     U7 pin 6 (VOUT) ──→ Net "+5V_OR"

C3 (1µF): one pin to "+5V_USB_SB", other pin to GND (place close to U7)
```

**Wiring U8 (PCIe buck path):**
```
Net "+5V_BUCK" ──→ U8 pin 1 (VIN)
                   U8 pin 2 (GND)  ──→ GND
                   U8 pin 3 (~CE)  ──→ GND (always enabled)
                   U8 pin 4 (NC)   ──→ No Connect (X)
                   U8 pin 5 (ST)   ──→ No Connect (X) (or optional LED)
                   U8 pin 6 (VOUT) ──→ Net "+5V_OR"

C4 (1µF): one pin to "+5V_BUCK", other pin to GND (place close to U8)
```

**Then connect the OR-ed output to the polyfuse:**
```
Net "+5V_OR" ──→ F1 pin 1 (polyfuse)
                 F1 pin 2 ──→ +5V rail (existing, feeds Pi + everything else)
```

**Complete power path:**
```
PCIe 12V → Q5 (rev-pol) → U6 (buck 12V→5V) → +5V_BUCK → U8 (LM66100) ─┐
                                                                           ├→ +5V_OR → F1 → +5V → Pi
USB 9-pin VCC (5VSB) → +5V_USB_SB → U7 (LM66100) ───────────────────────┘
```

**Behavior:**
- **Host ON:** Buck outputs ~5.0V, USB 5VSB is ~4.8-5.0V. Buck wins (or both contribute). Pi runs at full power.
- **Host OFF (S5):** Buck dies (no 12V). USB 5VSB (~4.8V) seamlessly takes over via U7. Pi stays alive at idle.
- **Reverse current:** Both LM66100s block reverse flow (< 0.1µA). No backfeed between PCIe and USB rails.
- **Transition:** Continuous — no dropout, no reset. The LM66100 switchover is < 1µs.

---

### Step 7: Update README Safety Warning

The old warning about NEVER connecting USB VCC needs to be updated. The new text:

> **DUAL POWER DESIGN — USB VCC IS INTENTIONALLY CONNECTED**
>
> This board uses two LM66100 ideal diode ICs to OR the PCIe buck converter
> output with the USB 5V standby rail. This allows the Pi to survive host
> power-off (S5 state) using USB standby power, while preventing backfeed
> between the two 5V sources.
>
> Do NOT bypass the LM66100 circuits. Do NOT connect USB VCC directly to
> the +5V rail. The ideal diodes are critical for preventing damage.

---

### Step 8: Run ERC

1. **Inspect → Electrical Rules Check**
2. Fix any errors. Common issues:
   - Unconnected pins → add No Connect (X) symbols
   - Power pin not driven → make sure +12V and +5V_USB_SB have PWR_FLAG
   - New nets (+5V_BUCK, +5V_USB_SB, +5V_OR, +12V, +12V_PROTECTED) need PWR_FLAG where appropriate
3. You may need PWR_FLAG on:
   - `+12V` (from J8 PCIe connector)
   - `+5V_USB_SB` (from J4 USB header)

---

### Step 9: Commit

```bash
cd ~/code/pikvm-zimacube-pcie
git add -A
git commit -m "feat: v2 schematic — PCIe power + USB 5VSB dual-power with LM66100 OR-ing

- PCIe 12V → AO3401A rev-pol → MP1584EN buck → 5V (primary)
- USB 9-pin 5VSB → LM66100 ideal diode → 5V (standby)
- Two LM66100DCK OR outputs tied: automatic switchover, no backfeed
- Pi survives host S5 (soft-off) on USB standby power
- 9-pin USB header: VCC connected (through ideal diode), D+/D- for OTG"
```

---

## Component Summary

### Added (v2 new)

| Ref | Value | KiCad Library Symbol | Package | Notes |
|-----|-------|---------------------|---------|-------|
| J8 | PCIe_x1 | `Connector:Bus_PCI_Express_x1` | PCIe edge connector | 12V + 3.3V + GND (no-connect all data pins) |
| Q5 | AO3401A | `Transistor_FET:AO3401A` | SOT-23 | P-MOSFET reverse polarity protection |
| R13 | 100kΩ | `Device:R` | 0805 or THT | Gate pull-down for Q5 |
| U6 | MP1584EN | `Connector_Generic:Conn_01x03` (stand-in) | Module (pre-built) | 12V→5V buck, 3A |
| U7 | LM66100DCK | `Power_Management:LM66100DCK` | SOT-23-6 | Ideal diode — USB 5VSB path |
| U8 | LM66100DCK | `Power_Management:LM66100DCK` | SOT-23-6 | Ideal diode — PCIe buck path |
| C3 | 1µF | `Device:C` | 0805 | U7 input bypass cap |
| C4 | 1µF | `Device:C` | 0805 | U8 input bypass cap |

### Removed (from v1)

| Ref | Value | Why |
|-----|-------|-----|
| J3 | USB_C_Receptacle | No USB-C power in v2 |
| D5 | SS14 | Schottky was for USB-C input protection |
| R11 | 5.1kΩ | USB-C CC1 pull-down |
| R12 | 5.1kΩ | USB-C CC2 pull-down |

### Modified

| Ref | Change | Why |
|-----|--------|-----|
| J4 | 4-pin → 10-pin (2×5), VCC now connected to `+5V_USB_SB` | Full 9-pin USB header + standby power input |
| F1 | Now after OR-ing output (was after Schottky) | Protects combined 5V rail |

### Net Names

| Net | Source | Description |
|-----|--------|-------------|
| `+12V` | J8 PCIe pins | Raw 12V from PCIe slot |
| `+12V_PROTECTED` | Q5 drain | 12V after reverse polarity protection |
| `+5V_BUCK` | U6 VOUT | 5V from buck converter |
| `+5V_USB_SB` | J4 pins 1,2 | 5V standby from USB header |
| `+5V_OR` | U7+U8 VOUT (tied) | OR-ed 5V before polyfuse |
| `+5V` | F1 output | Main 5V rail to Pi and all loads |

---

## BOM Cost Estimate (v2 additions only)

| Part | ~Cost | Notes |
|------|-------|-------|
| 2× LM66100DCK | $1.50 | SOT-23-6, widely available |
| AO3401A | $0.30 | SOT-23 P-MOSFET |
| MP1584EN module | $1.50 | Pre-built, Amazon/AliExpress |
| 2× 1µF ceramic | $0.10 | 0805 |
| 100kΩ resistor | $0.02 | |
| PCIe edge connector | $0.50 | Or just gold fingers on PCB edge |
| **Total additions** | **~$4** | On top of v1 BOM (~$10) |
