# KiCad CI/CD Pipeline Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Automate ERC/DRC checks on every push and generate all manufacturing/documentation artifacts as GitHub Release assets on version tags.

**Architecture:** Two GitHub Actions workflows using `kicad-cli` (KiCad 10) installed from the official KiCad PPA on Ubuntu. The check workflow runs ERC+DRC on every push. The release workflow generates gerbers, drill files, BOM, CPL, schematic PDF, board renders (SVG), and interactive HTML BOM, then publishes them as GitHub Release assets.

**Tech Stack:** GitHub Actions, KiCad 10 (`kicad-cli`), InteractiveHtmlBom (pip), `gh` CLI for releases

---

## File Structure

```
.gitignore                          # NEW - exclude generated/temp files
.github/workflows/check.yml        # NEW - ERC/DRC on every push
.github/workflows/release.yml      # NEW - full output + GitHub Release on v* tags
```

**Files to remove from git tracking (not from disk):**
- `gerbers/` (11 files)
- `pikvm-zimacube-pcie-gerbers-jlc.zip`
- `pikvm-zimacube-pcie-bom-jlc.csv`
- `pikvm-zimacube-pcie-cpl-jlc.csv`
- `drc-report.json`
- `erc-report.json`
- `pikvm-zimacube-pcie-drc.json`
- `pikvm-zimacube-pcie-erc.json`
- `pikvm-zimacube-pcie-erc.rpt`
- `pikvm-zimacube-pcie-backups/` (22 backup zips)

---

### Task 1: Create .gitignore

**Files:**
- Create: `.gitignore`

- [ ] **Step 1: Create .gitignore file**

```gitignore
# KiCad generated/temp files
*.kicad_prl
*.kicad_sch.bak
*.kicad_pcb.bak
*.kicad_pcb.corrupted
*.ses
*.dsn

# Generated manufacturing files (CI produces these)
gerbers/
*.zip
*-bom-jlc.csv
*-cpl-jlc.csv

# DRC/ERC reports (CI produces these)
drc-report.json
erc-report.json
*-drc.json
*-erc.json
*-erc.rpt

# Backups
*-backups/

# OS/editor
.DS_Store
*~
\#*\#
.#*

# Local history
.history/
```

- [ ] **Step 2: Remove generated files from git tracking**

```bash
git rm -r --cached gerbers/
git rm --cached pikvm-zimacube-pcie-gerbers-jlc.zip
git rm --cached pikvm-zimacube-pcie-bom-jlc.csv
git rm --cached pikvm-zimacube-pcie-cpl-jlc.csv
git rm --cached drc-report.json erc-report.json
git rm --cached pikvm-zimacube-pcie-drc.json pikvm-zimacube-pcie-erc.json pikvm-zimacube-pcie-erc.rpt
git rm -r --cached pikvm-zimacube-pcie-backups/
git rm --cached pikvm-zimacube-pcie.kicad_prl
git rm --cached pikvm-zimacube-pcie.kicad_sch.bak pikvm-zimacube-pcie.kicad_pcb.bak
git rm --cached pikvm-zimacube-pcie.kicad_pcb.corrupted
git rm --cached pikvm-zimacube-pcie.ses pikvm-zimacube-pcie.dsn
git rm -r --cached .history/
```

Note: use `--cached` to remove from git only, keeping files on disk.

- [ ] **Step 3: Commit**

```bash
git add .gitignore
git commit -m "chore: add .gitignore, remove generated files from tracking"
```

---

### Task 2: Create ERC/DRC check workflow

**Files:**
- Create: `.github/workflows/check.yml`

- [ ] **Step 1: Create workflow directory**

```bash
mkdir -p .github/workflows
```

- [ ] **Step 2: Create check.yml**

```yaml
name: KiCad Check

on:
  push:
  pull_request:

jobs:
  erc:
    name: Electrical Rules Check
    runs-on: ubuntu-24.04
    steps:
      - uses: actions/checkout@v4

      - name: Install KiCad 10
        run: |
          sudo add-apt-repository -y ppa:kicad/kicad-10.0-releases
          sudo apt-get update
          sudo apt-get install -y --no-install-recommends kicad

      - name: Run ERC
        run: |
          kicad-cli sch erc \
            --exit-code-violations \
            --severity-error \
            --format json \
            --output erc-report.json \
            pikvm-zimacube-pcie.kicad_sch

      - name: Upload ERC report
        if: always()
        uses: actions/upload-artifact@v4
        with:
          name: erc-report
          path: erc-report.json

  drc:
    name: Design Rules Check
    runs-on: ubuntu-24.04
    steps:
      - uses: actions/checkout@v4

      - name: Install KiCad 10
        run: |
          sudo add-apt-repository -y ppa:kicad/kicad-10.0-releases
          sudo apt-get update
          sudo apt-get install -y --no-install-recommends kicad

      - name: Run DRC
        run: |
          kicad-cli pcb drc \
            --exit-code-violations \
            --severity-error \
            --format json \
            --output drc-report.json \
            pikvm-zimacube-pcie.kicad_pcb

      - name: Upload DRC report
        if: always()
        uses: actions/upload-artifact@v4
        with:
          name: drc-report
          path: drc-report.json
```

- [ ] **Step 3: Commit**

```bash
git add .github/workflows/check.yml
git commit -m "ci: add ERC/DRC check workflow on push"
```

---

### Task 3: Create release workflow

**Files:**
- Create: `.github/workflows/release.yml`

- [ ] **Step 1: Create release.yml**

This workflow triggers on `v*` tags, runs ERC/DRC as gates, generates all outputs, and creates a GitHub Release with assets attached.

```yaml
name: KiCad Release

on:
  push:
    tags:
      - 'v*'

jobs:
  check:
    name: Validate Design
    runs-on: ubuntu-24.04
    steps:
      - uses: actions/checkout@v4

      - name: Install KiCad 10
        run: |
          sudo add-apt-repository -y ppa:kicad/kicad-10.0-releases
          sudo apt-get update
          sudo apt-get install -y --no-install-recommends kicad

      - name: Run ERC
        run: |
          kicad-cli sch erc \
            --exit-code-violations \
            --severity-error \
            pikvm-zimacube-pcie.kicad_sch

      - name: Run DRC
        run: |
          kicad-cli pcb drc \
            --exit-code-violations \
            --severity-error \
            pikvm-zimacube-pcie.kicad_pcb

  release:
    name: Build & Release
    needs: check
    runs-on: ubuntu-24.04
    permissions:
      contents: write
    steps:
      - uses: actions/checkout@v4

      - name: Install KiCad 10
        run: |
          sudo add-apt-repository -y ppa:kicad/kicad-10.0-releases
          sudo apt-get update
          sudo apt-get install -y --no-install-recommends kicad

      - name: Install InteractiveHtmlBom
        run: pip install InteractiveHtmlBom

      - name: Generate Gerbers
        run: |
          mkdir -p output/gerbers
          kicad-cli pcb export gerbers \
            --output output/gerbers/ \
            --layers F.Cu,B.Cu,F.Paste,B.Paste,F.Silkscreen,B.Silkscreen,F.Mask,B.Mask,Edge.Cuts \
            --use-drill-file-origin \
            pikvm-zimacube-pcie.kicad_pcb

      - name: Generate Drill Files
        run: |
          kicad-cli pcb export drill \
            --output output/gerbers/ \
            --format excellon \
            --drill-origin plot \
            --excellon-units mm \
            pikvm-zimacube-pcie.kicad_pcb

      - name: Zip Gerbers
        run: |
          cd output/gerbers
          zip -r ../pikvm-zimacube-pcie-gerbers-jlc.zip .
          cd ../..

      - name: Generate BOM
        run: |
          kicad-cli sch export bom \
            --output output/pikvm-zimacube-pcie-bom.csv \
            --fields "Reference,Value,Footprint,${QUANTITY}" \
            --labels "Designator,Comment,Footprint,Qty" \
            --group-by "Value,Footprint" \
            --sort-field "Reference" \
            --exclude-dnp \
            pikvm-zimacube-pcie.kicad_sch

      - name: Generate Position File (CPL)
        run: |
          kicad-cli pcb export pos \
            --output output/pikvm-zimacube-pcie-cpl.csv \
            --format csv \
            --units mm \
            --side both \
            --use-drill-file-origin \
            --exclude-dnp \
            pikvm-zimacube-pcie.kicad_pcb

      - name: Generate Schematic PDF
        run: |
          kicad-cli sch export pdf \
            --output output/pikvm-zimacube-pcie-schematic.pdf \
            pikvm-zimacube-pcie.kicad_sch

      - name: Generate Board Renders (SVG)
        run: |
          mkdir -p output/renders
          kicad-cli pcb export svg \
            --output output/renders/ \
            --layers F.Cu,F.Silkscreen,F.Mask,Edge.Cuts \
            --mode-single \
            --page-size-mode 2 \
            --exclude-drawing-sheet \
            pikvm-zimacube-pcie.kicad_pcb
          mv output/renders/pikvm-zimacube-pcie.svg output/pikvm-zimacube-pcie-front.svg

          kicad-cli pcb export svg \
            --output output/renders/ \
            --layers B.Cu,B.Silkscreen,B.Mask,Edge.Cuts \
            --mode-single \
            --mirror \
            --page-size-mode 2 \
            --exclude-drawing-sheet \
            pikvm-zimacube-pcie.kicad_pcb
          mv output/renders/pikvm-zimacube-pcie.svg output/pikvm-zimacube-pcie-back.svg

      - name: Generate Interactive HTML BOM
        run: |
          generate_interactive_bom \
            --dest-dir output \
            --dark-mode \
            --no-browser \
            pikvm-zimacube-pcie.kicad_pcb

      - name: Create GitHub Release
        env:
          GH_TOKEN: ${{ github.token }}
        run: |
          gh release create ${{ github.ref_name }} \
            --title "PiKVM ZimaCube PCIe ${{ github.ref_name }}" \
            --generate-notes \
            output/pikvm-zimacube-pcie-gerbers-jlc.zip \
            output/pikvm-zimacube-pcie-bom.csv \
            output/pikvm-zimacube-pcie-cpl.csv \
            output/pikvm-zimacube-pcie-schematic.pdf \
            output/pikvm-zimacube-pcie-front.svg \
            output/pikvm-zimacube-pcie-back.svg \
            output/ibom.html
```

- [ ] **Step 2: Commit**

```bash
git add .github/workflows/release.yml
git commit -m "ci: add release workflow with gerbers, BOM, CPL, PDF, renders, iBOM"
```

---

### Task 4: Verify PPA name and test locally

The PPA name `ppa:kicad/kicad-10.0-releases` is assumed based on KiCad's naming convention (`ppa:kicad/kicad-8.0-releases`, `ppa:kicad/kicad-9.0-releases`). Before pushing:

- [ ] **Step 1: Verify the PPA exists**

```bash
# Check if the PPA is valid (from any machine with internet)
curl -s https://launchpad.net/~kicad/+archive/ubuntu/kicad-10.0-releases | head -20
```

If the PPA doesn't exist yet (KiCad 10 is very new), fall back to the nightly PPA:

```yaml
sudo add-apt-repository -y ppa:kicad/kicad-dev-nightly
```

Or use the KiCad AppImage approach instead:

```yaml
- name: Install KiCad 10 (AppImage)
  run: |
    wget -q https://downloads.kicad.org/kicad/linux/explore/releases/download/10.0.0/kicad-10.0.0-x86_64.AppImage
    chmod +x kicad-10.0.0-x86_64.AppImage
    ./kicad-10.0.0-x86_64.AppImage --appimage-extract
    echo "$PWD/squashfs-root/usr/bin" >> $GITHUB_PATH
```

- [ ] **Step 2: Test ERC/DRC locally**

```bash
kicad-cli sch erc --exit-code-violations --severity-error pikvm-zimacube-pcie.kicad_sch
echo "ERC exit code: $?"

kicad-cli pcb drc --exit-code-violations --severity-error pikvm-zimacube-pcie.kicad_pcb
echo "DRC exit code: $?"
```

Expected: both return exit code 0 (no errors). If there are existing violations, decide whether to fix them or remove `--exit-code-violations` initially.

- [ ] **Step 3: Update workflows if needed based on PPA/AppImage findings and commit**

```bash
git add -A .github/
git commit -m "ci: fix KiCad install method based on testing"
```

---

### Task 5: Push and verify

- [ ] **Step 1: Add GitHub remote (if not set)**

```bash
git remote add origin git@github.com:geleynse/pikvm-zimacube-pcie.git
```

- [ ] **Step 2: Push main branch**

```bash
git push -u origin main
```

- [ ] **Step 3: Verify check workflow runs on push**

```bash
gh run list --limit 1
gh run watch  # watch it complete
```

Expected: ERC and DRC jobs both pass (green).

- [ ] **Step 4: Tag and push to trigger release**

```bash
git tag v2.1.0
git push origin v2.1.0
```

- [ ] **Step 5: Verify release is created with all assets**

```bash
gh release view v2.1.0
```

Expected assets:
- `pikvm-zimacube-pcie-gerbers-jlc.zip`
- `pikvm-zimacube-pcie-bom.csv`
- `pikvm-zimacube-pcie-cpl.csv`
- `pikvm-zimacube-pcie-schematic.pdf`
- `pikvm-zimacube-pcie-front.svg`
- `pikvm-zimacube-pcie-back.svg`
- `ibom.html`
