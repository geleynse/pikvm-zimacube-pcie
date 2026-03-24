# v2 PCIe — Schematic Changes from v1 Base

The current v2 schematic is a copy of v1 (commit `9168fc3`). It passes ERC because v1 was clean. These changes convert it from a USB-C-powered HAT to a PCIe-powered card.

**Time estimate:** 30-45 minutes in KiCad schematic editor.

---

## Summary of Changes

| Action | Components | Why |
|--------|-----------|-----|
| **Remove** | J3 (USB-C), D5 (Schottky SS14), R11/R12 (CC pull-downs) | No USB-C power input on v2 — power comes from PCIe 12V |
| **Add** | PCIe edge connector, MP1584EN buck, AO3401A P-MOSFET, inductor, 100kΩ gate pull-down | 12V→5V power supply from PCIe slot |
| **Add** | 9-pin USB motherboard header (J4 replacement) | OTG data to ZimaCube's internal USB 2.0 header |
| **Add** | USB_DP / USB_DN net labels | Route OTG data from Pi USB-C port to 9-pin header |
| **Modify** | Title block | Update to "v2 PCIe Card" |

---

## Step-by-Step

### Step 0: Update Title Block

1. **File → Page Settings**
2. Title: `ZimaCube PiKVM PCIe Card v2`
3. Rev: `v2`
4. Comment 2: `PCIe x1 — 150x64mm 2-layer`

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
3. Place it in the upper-left where J3 used to be
4. Reference: **J8** (or next available)
5. Value: `PCIe_x1`

**PCIe power pins we care about:**
- +12V: pins A2, A3, B1, B2 (multiple for current sharing)
- +3.3V: pins A10, A11, B8 (for pull-up resistors)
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
                         U6 VOUT ──→ F1 pin 1 (polyfuse input)
                         U6 GND  ──→ GND

F1 pin 2 ──→ +5V rail (existing from v1)
```

**Note:** F1 is now AFTER the buck converter (protects the 5V output side). The path is:
```
PCIe 12V → Q5 (rev-pol) → U6 (buck 12V→5V) → F1 (polyfuse) → +5V rail → Pi
```

C1 (100µF) and C2 (100nF) stay on the +5V rail as-is.

---

### Step 5: Replace J4 with 9-Pin USB Motherboard Header

The v1 J4 was a generic OTG data header. Replace it:

1. Delete existing **J4** if it doesn't match
2. Add symbol: **Conn_02x05_Odd_Even** (2×5 pin header)
   - Reference: **J4**
   - Value: `USB_9Pin_Header`
3. Place in the USB section

**Standard USB 2.0 9-pin motherboard header pinout:**
```
Pin 1: VCC  (DO NOT CONNECT — leave as no-connect!)
Pin 2: VCC  (DO NOT CONNECT — leave as no-connect!)
Pin 3: D-   (Port 1)
Pin 4: D-   (Port 2, unused)
Pin 5: D+   (Port 1)
Pin 6: D+   (Port 2, unused)
Pin 7: GND
Pin 8: GND
Pin 9: Key  (blocked pin, no connect)
Pin 10: (no pin / shrouded key)
```

**⚠️ CRITICAL: Do NOT connect pins 1 and 2 (VCC).** The Pi is powered from PCIe 12V via buck converter. Connecting USB VCC would backfeed 5V between the buck output and ZimaCube's USB 5V rail.

**Wiring:**
```
J4 Pin 3 (D-)  ──→ U5 (USBLC6 TVS) ──→ Net label "USB_DN"
J4 Pin 5 (D+)  ──→ U5 (USBLC6 TVS) ──→ Net label "USB_DP"
J4 Pin 7 (GND) ──→ GND
J4 Pin 8 (GND) ──→ GND
J4 Pin 1 (VCC) ──→ No Connect symbol (X)
J4 Pin 2 (VCC) ──→ No Connect symbol (X)
J4 Pin 4, 6    ──→ No Connect symbol (X)  (unused port 2)
J4 Pin 9 (Key) ──→ No Connect symbol (X)
```

The USB_DP/USB_DN labels connect to the Pi's USB data lines (through the OTG cable from Pi USB-C port).

---

### Step 6: Run ERC

1. **Inspect → Electrical Rules Check**
2. Fix any errors (should be minimal if you followed the steps)
3. Common issues:
   - Unconnected pins → add no-connect X symbols
   - Power pin not driven → make sure +12V has a PWR_FLAG
   - Multiple power sources → verify only one path to +5V

---

### Step 7: Commit

```bash
cd ~/code/pikvm-zimacube-pcie
git add -A
git commit -m "feat: v2 schematic — PCIe power, buck converter, 9-pin USB, remove USB-C"
```

---

## Component Summary (v2 additions)

| Ref | Value | KiCad Library Symbol | Package | Notes |
|-----|-------|---------------------|---------|-------|
| J8 | PCIe_x1 | `Connector:Bus_PCI_Express_x1` | PCIe edge connector | 12V + 3.3V + GND (no-connect all data pins) |
| Q5 | AO3401A | `Transistor_FET:AO3401A` | SOT-23 | P-MOSFET reverse polarity protection |
| R13 | 100kΩ | `Device:R` | 0805 or THT | Gate pull-down for Q5 |
| U6 | MP1584EN | `Connector_Generic:Conn_01x03` (stand-in) | Module (pre-built) | 12V→5V buck, 3A. Module solders to 3 header pins. |

## Components Removed from v1

| Ref | Value | Why |
|-----|-------|-----|
| J3 | USB_C_Receptacle | No USB-C power in v2 |
| D5 | SS14 | Schottky was for USB-C input protection |
| R11 | 5.1kΩ | USB-C CC1 pull-down |
| R12 | 5.1kΩ | USB-C CC2 pull-down |
