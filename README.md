# FingerPrintVoting-System

> **Prototype / Educational Demo Disclaimer**
>
> FingerPrintVoting-System is a **Prototype / Educational Demo** — **not** a production, audited, or certified election system. In the web console, biometric scanning is fully **simulated** using deterministic SHA-256 ridge seeds rather than live fingerprint hardware, and the optional Python suite targets hobbyist optical sensors (falling back to a software simulator when detached). Any referenced false acceptance rate (e.g., R307 `< 0.001%`) comes from unverified vendor datasheet specifications rather than documented prototype benchmarks. **Do not use this software for real-world, municipal, governmental, or legally binding elections.**
>
> **Synthetic Data Only:** All pre-seeded records in the repository and SQLite demo database (`NID-2026-01`–`03`, fictional candidates, and 512-byte SHA-256-derived ridge seeds) are synthetic mock data. No real voter records or real biometric scans are included or required.

Simulated biometric electronic voting **prototype** built for **PC and Raspberry Pi** using **Python, PyFingerprint, Tkinter, and SQLite**, paired with a synchronized **SQLite-backed Web Demo Console**.

---

## Hardware Architecture (Optional Raspberry Pi + R307 / AS608 Sensor)

![Raspberry Pi 4 wired via USB-to-TTL serial adapter to an optical R307 fingerprint sensor module](docs/images/raspberry-pi-r307-hardware.jpg)

The Python engine (`python_voting_system/`) optionally connects to hobbyist **R307**, **AS608**, **ZFM-20**, or **R305** optical/capacitive fingerprint modules over USB-TTL (`/dev/ttyUSB0`, `COM*`) or Raspberry Pi UART (`/dev/ttyAMA0`, `/dev/serial0`) at `57600 bps`, and automatically falls back to a deterministic 512-byte template simulator when physical hardware is not attached.

| Sensor Pin | Raspberry Pi / USB-TTL Target | Purpose |
| :--- | :--- | :--- |
| `VCC (Red)` | `5V / 3.3V (Pin 2 or Pin 1)` | Powers optical prism LED & DSP |
| `GND (Black)` | `Ground (Pin 6)` | Common reference ground |
| `TX (Green)` | `USB-TTL RXD / GPIO15 (Pin 10)` | Sensor serial transmit (`57600 bps`) |
| `RX (White)` | `USB-TTL TXD / GPIO14 (Pin 8)` | Sensor serial receive (`57600 bps`) |

---

## Visual Walkthrough & Screen Details

### 1. Overview & Control — Readiness Pipeline & Threshold Calibration

![Overview and Control screen showing Election Readiness Pipeline, Candidate Ballot Slate, and Simulated Match Threshold Calibration](docs/images/01-overview-control.png)

- **Election Readiness Pipeline**: Tracks all four demo stages (`01 Candidate Slate` → `02 Biometric Voter Roll` → `03 Polling Operations` → `04 Audit & Tally`) with direct navigation shortcuts.
- **Candidate Ballot Slate**: Registers demo candidate names, affiliations, and ballot codes (`CRA`, `DIC`, `ICS`) while the console is in `Setup Mode`.
- **Match Threshold Calibration**: Provides configurable threshold presets (**Strict Level 5 / Threshold 85**, **High Level 4 / Threshold 75**, **Balanced Level 3 / Threshold 65**) alongside fine-grained threshold tuning and a two-step database reset guard. Presets govern simulated matching scores in the web demo and do not guarantee real-world biometric accuracy.

### 2. Biometric Enrollment — Dual-Pass Template Check & Duplicate Guard

![Biometric Enrollment screen showing optical sensor canvas, two-pass capture inputs, and searchable Enrolled Biometric Voter Roll](docs/images/02-biometric-enrollment.png)

- **Dual-Pass Verification**: Captures Pass 1, runs a **1:N duplicate check** against every enrolled simulated template to block duplicate seeds across different IDs, captures Pass 2, and checks **1:1 consistency** (`compareCharacteristics()` in hardware mode) before storing the template.
- **Enrolled Biometric Voter Roll**: Displays ID, full name, simulated flash slot (`#0`, `#1`, `#2`), consistency score (`/200`), SHA-256 salted template hash preview, and live search + status filtering (`All` / `Eligible` / `Voted`).

### 3. Voting Booth — Simulated 1:N Authentication & Demo Ballot Casting

![Voting Booth screen showing verified green optical fingerprint canvas, Match Confidence bar, and Prototype Ballot Paper](docs/images/03-voting-booth.png)

- **Threshold-Gated Verification**: Executes a 1:N template search across enrolled records, enforces the active confidence threshold (`>= 85` at Level 5), and verifies `has_voted = 0` inside an atomic SQLite `BEGIN IMMEDIATE` transaction.
- **Unlinked Demo Ballot Storage**: Once verified, the voter selects one candidate from the **Prototype Ballot Paper** and receives a chained **SHA-256 receipt hash** (`ballots` records do **not** store `voter_id` to demonstrate decoupled tallying; this is a conceptual prototype, not cryptographically verifiable end-to-end voting).

### 4. Results & Audit — Live Demo Tally, Hash-Chain Check & Audit Ledger

![Results and Audit screen showing live candidate tally bars, verified SHA-256 ballot chain, and Biometric Audit Ledger](docs/images/04-results-audit.png)

- **Live Demo Results**: Real-time vote counts, share percentages, turnout tracking, leading-candidate indicator, and one-click **Demo CSV Export** (`/api/export/csv`).
- **Ballot Chain Integrity**: Recomputes every demo ballot `receipt_hash` from the genesis hash (`0000...`) and confirms 1:1 parity between `ballots` count, `candidates.vote_count` sum, and `voters.has_voted = 1` count.
- **Prototype Audit Ledger**: Filterable and searchable event log recording simulated enrollments, duplicate rejections, blocked double-vote attempts, and demo ballots.

### 5. Python / Pi Suite — Optional Hardware Reference & Source Explorer

![Python and Pi Suite screen showing Raspberry Pi hardware station photo, GPIO pinout table, launch commands, and Python source explorer](docs/images/05-python-pi-suite.png)

- Includes the reference wiring table, copyable installation/launch commands, and an interactive source explorer to inspect, copy, or download every Python module (`main.py`, `biometric_sensor.py`, `database.py`, `gui_app.py`, `config.py`, `test_voting_system.py`, `requirements.txt`).

---

## Project Structure

```text
├── main.py                                # Python entry point (Tkinter GUI + CLI fallback)
├── python_voting_system/
│   ├── __init__.py
│   ├── config.py                          # Accuracy presets, serial defaults & baud rates
│   ├── biometric_sensor.py                # PyFingerprint R307/AS608 driver + 512B simulator
│   ├── database.py                        # SQLite WAL atomic transactions & SHA-256 ballot chain
│   ├── gui_app.py                         # Full 5-tab Tkinter desktop & Pi touchscreen UI
│   ├── test_voting_system.py              # Python unittest suite
│   └── requirements.txt                   # pyfingerprint, pyserial, Pillow
├── server.ts                              # Express + Vite server with SQLite REST API
├── server/
│   ├── biometricEngine.ts                 # Node SQLite biometric & cryptographic ballot engine
│   └── biometricEngine.test.ts            # Node test suite
├── src/                                   # React + Tailwind v4 web console
└── docs/images/                           # Documentation screenshots & hardware reference
```

---

## Quick Start

### Option A: Python Desktop / Raspberry Pi (PyFingerprint + Tkinter + SQLite)

```bash
pip install -r python_voting_system/requirements.txt

# On Raspberry Pi OS / Debian / Ubuntu if Tkinter is not pre-installed:
sudo apt install python3-tk

# Run Python unit & integration tests:
python3 -m unittest discover -s python_voting_system -p "test_*.py" -v

# Launch the Tkinter GUI (automatically falls back to --cli on headless terminals):
python3 main.py --gui
```

### Option B: Web Election Console (Node.js + SQLite + React)

```bash
npm install
npx --yes tsx --test server/biometricEngine.test.ts
npm run dev
```

Open `http://localhost:3000` in your browser.
