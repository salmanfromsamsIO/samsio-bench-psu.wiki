# SamsIO Bench PSU Control

A cross-platform desktop control panel for OWON SPE-series programmable DC power supplies over USB serial (SCPI, 115200 8N1). Developed and verified on an OWON SPE6102 (firmware V5.5.0). The SPE6103 and other SPE-family models are expected to work via the generic profile.

*Not affiliated with or endorsed by OWON.*

---

## Quick Start

1. Install Python 3.9+ and dependencies:
2. Connect the supply via USB (CH340 serial port)
3. Run:

Or on Windows, double-click `samsio_bench_psu.bat`.

---

## Features

- Live voltage/current/output polling (~1 update/second)
- Setpoints with ceiling enforcement (follows OVP/OCP limits)
- Low-voltage mode (16 V / 6 A cap for ECU/embedded work)
- OVP/OCP protection read/set via SCPI
- PC-side memory profiles M1–M5 (panel memory not SCPI-addressable)
- Output on/off with post-on short-circuit detection
- Branded GUI header (optional Pillow dependency)
- Timestamped connection log

---

## Usage

### Connecting

1. Plug the supply into USB (enumerates as CH340, `VID:PID 1A86:7523`)
2. Select the port from the dropdown (click **Refresh** after replugging if needed)
3. Optionally select the PSU model (default: Auto-detect from `*IDN?`)
4. Click **Connect** — the tool verifies the port identity before proceeding

A non-OWON CH340 device is rejected by name, so you can never accidentally command the wrong device.

### Setting Values

1. Enter voltage and current limit in the Setpoints frame
2. Click **Apply setpoints** — this never energises the output
3. Click **OUTPUT ON** to energise the terminals

Setpoint changes and output state are deliberately separate actions. Changing V/I never turns the output on.

### Low-Voltage Mode

The checkbox caps setpoints to 16 V / 6 A for safe work on automotive ECUs and embedded boards. Disable it when you need the full range.

### Protection Limits (OVP/OCP)

- Read from the supply on connect
- Set via SCPI — OVP must exceed the voltage setpoint or the output will fold back
- Setpoint ceilings automatically follow the active OVP/OCP values

### Memory Profiles (M1–M5)

Stored locally as `samsio_psu_profiles.json` (the panel's M1–M5 memory is not SCPI-addressable on current firmware).

- **Save to slot:** captures current setpoints + protection values
- **Recall slot:** restores saved values and applies them to the supply

### Short-Circuit Warning

After OUTPUT ON, if current is pinned at the limit (~98% of setpoint), a warning is raised indicating a probable short or reversed polarity.

---

## Technical Notes (SCPI)

All measured on OWON SPE6102, firmware V5.5.0.

### Communication

- Baud: 115200, 8N1
- Commands terminated with `\n`
- Replies end with `\r\n`
- Reads must use `read_until(b"\n")` semantics, not fixed byte counts

### Timing

1. **Reply pacing (~0.4 s):** The supply aligns every SCPI reply to its internal measurement cycle. A full status read costs ~3 s.
2. **Set commands never reply** (`VOLT 13.000`, `CURR 3.000`, etc.). Waiting for a reply costs a full read-timeout (~0.8 s). This tool sends them fire-and-forget.
3. **Output ramp (~1.5 s):** After `OUTP ON`, the measured output ramps over ~1.5 s. The instrument's own measurement refreshes every ~0.3 s — two identical consecutive samples do NOT mean settled.

### Verified SCPI Commands

| Query | Set | Notes |
|-------|-----|-------|
| `*IDN?` | — | Returns `OWON,SPE6102,...` |
| `VOLT?` | `VOLT <value>` | Setpoint voltage |
| `CURR?` | `CURR <value>` | Setpoint current |
| `OUTP?` | `OUTP ON/OFF` | Output state |
| `MEAS:ALL?` | — | Returns `meas_v,meas_i,...` |
| `MEAS:VOLT?` | — | Measured voltage |
| `MEAS:CURR?` | — | Measured current |
| `MEAS:POW?` | — | Measured power |
| `VOLT:LIM?` | `VOLT:LIM <value>` | OVP threshold |
| `CURR:LIM?` | `CURR:LIM <value>` | OCP threshold |

### Dead Commands (Do Not Use)

- `SYST:STAT?` — returns `ERR` on V5.5.0
- `*SAV` / `*RCL` — silently ignored (no bus error)

### Current Derating

The current setpoint derates along a constant-power curve (~210 W for SPE6102):

| Voltage | Max Current |
|---------|------------|
| ≤21 V | 10 A |
| 30 V | ~7 A |
| 60 V | ~3.5 A |

---

## Supported Hardware

| Model | Tested | Notes |
|-------|--------|-------|
| OWON SPE6102 | ✅ Verified | Firmware V5.5.0, 60 V / 10 A, 210 W |
| OWON SPE6103 | Expected to work | Same SPE family, per community documentation |
| OWON (generic) | Fallback | Safe generic envelope (60 V / 10 A / 210 W) |

### Testing Other Models

If you have an OWON model not listed here, contributions are welcome:

1. Connect to the tool
2. Note the `*IDN?` response shown in the status line
3. Open an issue with: model name, firmware version, what worked/didn't
4. If the tool falls back to "OWON (generic)", the model name from `*IDN?` can be added to the model database

---

## Contributing

- **Hardware testing** — verified results on other OWON models (SPE6103, P-series) are the most valuable contributions right now
- **Bug reports** — include `psu_gui_err.log` (auto-generated next to the script) and your PSU model/firmware version
- **Pull requests** — keep the tool single-file and dependency-light. That's a feature.

### Development Setup

```bash
git clone https://github.com/salmanfromsamsIO/samsio-bench-psu.git
cd samsio-bench-psu
python -m venv .venv
.venv\Scripts\pip install -r requirements.txt    # Windows
python samsio_bench_psu.py