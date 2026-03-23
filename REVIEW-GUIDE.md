# KiCad Design Review Guide

Both v1 (HAT) and v2 (PCIe card) have AI-generated KiCad files that won't load yet — they need manual cleanup in the KiCad 9 GUI. The READMEs and documentation are solid. This guide walks through fixing the KiCad files and reviewing the designs.

## Projects on alan-framework

```
~/code/pikvm-zimacube-hat/    # v1 Pi HAT
~/code/pikvm-zimacube-pcie/   # v2 PCIe card
```

---

## Phase 1: Fix KiCad Files (30 min each)

The AI-generated schematics have the right structure but lib_symbols may be incomplete or malformed. Fastest approach: rebuild in KiCad GUI using the AI files as reference.

### Option A: Fix Existing Files

1. Open KiCad 9 → Open Project → `pikvm-zimacube-hat.kicad_pro`
2. If schematic fails to load, check the error in terminal: `kicad-cli sch export netlist pikvm-zimacube-hat.kicad_sch 2>&1`
3. Common issues:
   - **Missing lib_symbols**: Open the .kicad_sch in a text editor, check that every `(symbol (lib_id "XXX")` has a matching definition in the `(lib_symbols ...)` block
   - **Wrong symbol names**: AI may have used `PC817` but KiCad library uses `PC817C` or `Optocoupler:PC817`
   - **Missing UUIDs**: Every element needs a unique UUID
   - **Malformed coordinates**: Check for non-numeric values in `(at X Y)` fields

### Option B: Rebuild from Scratch (Recommended if frustrated)

Use the README.md as the spec and build from scratch in KiCad:

1. **New Project** → name it, save
2. **Schematic** → Add symbols from KiCad libraries:
   - `Isolator:PC817` × 4 (optocouplers)
   - `Device:R` × 8 (resistors: 4× 220Ω, 2× 4.7kΩ, 2× 1kΩ)  
   - `Connector_Generic:Conn_02x20_Odd_Even` (GPIO header J1)
   - `Connector_Generic:Conn_02x05_Odd_Even` (ATX header J2)
   - `Connector:USB_C_Receptacle_USB2.0` (J3, v1 only)
   - `Connector_Generic:Conn_01x04` (J4 USB data, J6 I2C)
   - `Connector_Generic:Conn_01x03` (J7 UART)
   - `Connector:JST_XH_B2B-XH-A` (J5 fan)
   - `Device:LED` × 3 (status LEDs)
   - `Transistor_FET:2N7002` (fan MOSFET)
   - `Diode:1N4148` (flyback)
   - `Device:Polyfuse` (F1)
   - `Diode:SS14` or `Diode:1N5819` (Schottky, v1)
   - `Device:C` × 2 (100µF, 100nF)
3. **Wire it** per the circuit descriptions in README.md
4. **Annotate** → **ERC** → fix errors
5. **PCB** → Import netlist → Place components → Route

---

## Phase 2: Review the Schematic (Both Versions)

### ATX Control Circuit — Check These:

```
Power Button (GPIO24):
  GPIO24 pin 18 → 220Ω → U1 (PC817) pin 1 (anode)
  U1 pin 2 (cathode) → GND
  U1 pin 4 (collector) → ATX header PWR_BTN+
  U1 pin 3 (emitter) → ATX header PWR_BTN-
  
  ✅ Does it match?
  ✅ Is the optocoupler orientation correct (LED side vs phototransistor)?
  ✅ 220Ω value correct for ~15mA LED current at 3.3V?
```

```
Reset Button (GPIO25):
  Same circuit as power button but on GPIO25 pin 22
  → ATX RST+/-
  
  ✅ Same topology?
```

```
Power LED Sense (GPIO21):
  ATX PWR_LED+ → 220Ω → U3 (PC817) pin 1
  ATX PWR_LED- → U3 pin 2
  U3 pin 4 → 4.7kΩ pull-up to 3.3V
  U3 pin 4 → GPIO21 pin 40
  U3 pin 3 → GND
  
  ✅ Pull-up to 3.3V (not 5V)?
  ✅ GPIO reads LOW when ATX LED is on (optocoupler conducts, pulls pin down)?
```

```
HDD LED Sense (GPIO22):
  Same as power LED sense, on GPIO22 pin 15
  → ATX HDD_LED+/-
  
  ✅ Same topology?
```

### USB Power/Data Split (v1) — Check These:

```
  J3 (USB-C) VBUS → F1 (3A polyfuse) → D5 (Schottky) → 5V rail
  5V rail → C1 (100µF) → GND
  5V rail → C2 (100nF) → GND
  5V rail → GPIO header pins 2, 4 (5V)
  
  ✅ Polyfuse before Schottky (not reversed)?
  ✅ Schottky anode toward USB-C, cathode toward 5V rail?
  ✅ Both caps present?
```

```
  USB D+/D- from Pi USB-C port → U5 (USBLC6-2SC6 TVS) → J4 header
  J4 does NOT carry VCC — data lines and GND only!
  
  ✅ VCC NOT connected on J4?
  ✅ TVS diode on data lines?
```

### PCIe Power (v2 only) — Check These:

```
  PCIe 12V → F1 (3A polyfuse) → Q1 (P-MOSFET reverse protection) → U6 (MP1584EN) → 5V
  5V → pogo pins (TP34, TP7)
  
  ✅ Buck converter input is 12V, output is 5V?
  ✅ Feedback resistor divider sets correct output voltage?
  ✅ Input cap (22µF ceramic) near buck converter?
  ✅ Output cap (100µF + 100nF)?
  ✅ Inductor value matches MP1584EN datasheet (typically 33µH)?
```

### Fan Control — Check These:

```
  GPIO18 pin 12 → 2N7002 gate
  10kΩ pull-down → gate to GND
  2N7002 drain → J5 fan - pin
  2N7002 source → GND
  J5 fan + pin → 5V
  1N4148 across J5 (cathode to +, anode to -)
  
  ✅ MOSFET is N-channel, low-side switching?
  ✅ Pull-down keeps fan off at boot (before GPIO configured)?
  ✅ Flyback diode polarity correct?
```

### Status LEDs — Check These:

```
  Green (power): 5V → 1kΩ → LED → GND
  Blue (ATX power): driven from U3 collector (power LED sense)
  Yellow (HDD): driven from U4 collector (HDD LED sense)
  
  ✅ 1kΩ gives ~3mA at 5V or ~2mA at 3.3V — dim but visible?
  ✅ Blue/Yellow LEDs mirror the ATX state correctly?
```

---

## Phase 3: Review PCB Layout

### v1 HAT Checklist:
- [ ] Board outline: 65 × 56mm
- [ ] 4× M2.5 mounting holes at 58 × 49mm (Pi HAT standard)
- [ ] 2×20 female header footprint on BOTTOM layer
- [ ] Ground pour on bottom layer
- [ ] Power traces ≥ 0.8mm (5V, GND rails)
- [ ] Signal traces ≥ 0.25mm
- [ ] USB-C footprint correct (SMD)
- [ ] TVS diode footprint (SOT-23-6 for USBLC6-2SC6)
- [ ] 2N7002 footprint (SOT-23)
- [ ] All THT components have correct drill sizes
- [ ] Silkscreen: component labels, title, version, URL

### v2 PCIe Card Checklist:
- [ ] Board dimensions fit low-profile PCIe (~150 × 64mm, adjust as needed)
- [ ] PCIe edge connector fingers on bottom edge (power pins only + data to test pads)
- [ ] Edge connector gold fingers (ENIG finish) — specify when ordering from JLCPCB
- [ ] Pi 4 pogo pin footprint: correct positions for TP34, TP7, GND pads, GPIO vias
- [ ] M2.5 alignment peg holes at 58 × 49mm Pi mounting spacing
- [ ] Waveshare CSI mounting holes (2× M2.5, ~25mm apart)
- [ ] Buck converter: switching traces short and wide, away from USB/pogo area
- [ ] Ground pour on bottom layer
- [ ] 9-pin USB header: VCC pins NOT connected (data + GND only)
- [ ] Low-profile bracket mounting holes align with PCIe standard
- [ ] Silkscreen: pogo pin labels, PCIe test pad labels, Pi outline

---

## Phase 4: DRC & Manufacturing

1. **Run DRC** in both schematic and PCB editors
2. **Check JLCPCB design rules:**
   - Min trace width: 0.127mm (5mil) — we use 0.25mm, fine
   - Min clearance: 0.127mm
   - Min drill: 0.3mm
   - V2 PCIe edge connector: specify ENIG (gold) finish, beveled edge
3. **Export Gerbers**: File → Plot → Select all layers → Plot
4. **Export drill files**: Generate Drill Files
5. **Upload to JLCPCB**: zip gerbers + drill files → upload
6. **Options**: 2-layer, 1.6mm, HASL (v1) or ENIG (v2 for edge connector)

---

## Quick Reference: GPIO Pin Mapping

| Function | GPIO | Pin # | Direction |
|----------|------|-------|-----------|
| Power button | 24 | 18 | Output |
| Reset button | 25 | 22 | Output |
| Power LED sense | 21 | 40 | Input |
| HDD LED sense | 22 | 15 | Input |
| Fan PWM | 18 | 12 | Output |
| I2C SDA | 2 | 3 | Bidir |
| I2C SCL | 3 | 5 | Bidir |
| UART TX | 14 | 8 | Output |
| UART RX | 15 | 10 | Input |

## Quick Reference: Pi 4 Test Points (v2 pogo pins)

| TP | Signal | Location on Pi bottom |
|----|--------|-----------------------|
| TP34 | 5V | Near Ethernet |
| TP7 | 5V_SYS | Near PMIC |
| TP8 | 3.3V-related | Near PMIC |
| TP11 | 3.3V | Near PMIC |
| TP3-6 | GND | Various |
| PP22/PP23 | ❌ NOT USB (Ethernet LEDs on Pi 2/3, different on Pi 4) |

---

## Files to Review

### v1 HAT (`~/code/pikvm-zimacube-hat/`)
| File | Size | What to check |
|------|------|---------------|
| README.md | 25K | Safety warnings, BOM, assembly guide, schematics |
| pikvm-zimacube-hat.kicad_sch | 62K | Schematic — may need lib_symbols fixes |
| pikvm-zimacube-hat.kicad_pcb | 36K | PCB layout — verify dimensions and footprints |
| BOM.csv | 3.6K | Part numbers, quantities, values |

### v2 PCIe (`~/code/pikvm-zimacube-pcie/`)
| File | Size | What to check |
|------|------|---------------|
| README.md | ~10K+ | Safety warnings, pogo pin guide, PCIe pinout |
| pikvm-zimacube-pcie.kicad_sch | ~19K | Schematic — may need lib_symbols fixes |
| pikvm-zimacube-pcie.kicad_pcb | ~38K | PCB layout — verify PCIe connector, pogo positions |
| BOM.csv | 6.4K | Part numbers, quantities, values |
