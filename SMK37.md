# CoralFlower on the M-VAVE SMK-37 Pro / Elite & Cuvave MKE-P37

> Ported to the M-Vave SMK-37 by andrii.tsyhanok (ra5ta).

This port brings **CoralFlower** (chord & bass synthesiser, sequencer, and procedural plant visualiser) to the 37-key **M-VAVE SMK-37 Pro**, **M-VAVE SMK-37 Elite**, and **Cuvave MKE-P37** (all built on the JieLi AC7911B dual-core RISC-V DSP + 240×135 ST7789 LCD).

---

## Models & Update Packages

All three hardware models share the exact same board wiring and flash map, differing only in their M-UPGRADE device identity string so the stock installer and web installer match the unit:

| Hardware Model | Package File | M-UPGRADE Identity (`parm`) | Build Command |
| :--- | :--- | :--- | :--- |
| **M-VAVE SMK-37 Pro** | `coralflower-smk37.fwsc` | `SMK-37 Pro_930` | `./build.sh smk37` (or `pro`) |
| **M-VAVE SMK-37 Elite** | `coralflower-smk37-elite.fwsc` | `SMK-37 Elite_930` | `./build.sh smk37 elite` |
| **Cuvave MKE-P37** | `coralflower-smk37-mke.fwsc` | `MKE-P37_930` | `./build.sh smk37 mke` |

Build all three at once with:

```sh
./build.sh smk37 all
```

---

## Control Mapping

### 1. 37-Key Velocity Keyboard (`SMK_KEY_C2..C5`)
- **Middle 27 keys (`F3..G5`, `SMK_KEY_F3 + 0..26`)**: Mapped 1:1 to the FM-1's 27-key layout (chord type keys & scale root keys in both **Top** and **Side** layouts), with factory velocity curves driving `cfp_cfg.vel`.
- **Outer 10 keys (`C2..E2` on the left, `G#4..C5` on the right)**: Extend scale root notes downward (`-3..-1` scale steps) and upward (`+16..+22` scale steps) via `CFE_ROOT` (`48 + 0..9`).

### 2. 16 Velocity-Sensitive RGB Pads (4×4 Grid, Reading Order)
- Mapped to the 16 white-key scale/root slots (`pad_to_fm1_key[16]`) with velocity sensitivity.
- Pad RGB LEDs (`PB3` WS2812 chain) reflect the current screen palette accent colour (`cf_pal[C_ACC(0)]`), brightening on held notes and dimming when idle.

### 3. 8 Endless Encoders (`K1..K8`)
- **Left 4 encoders (`K1..K4`)**: Match the FM-1's 4 physical encoders:
  - `K1`: Master Volume (overlay popup)
  - `K2`: Select / Navigate items on the current screen
  - `K3`: Turn / adjust the selected parameter
  - `K4`: Preset browser / secondary screen turn
- **Right 4 encoders (`K5..K8`)**: Direct control of the 4 on-screen parameters (`CFE_KNOB 0..3`).

### 4. 4 Faders (`F1..F4`) with Soft Takeover & 2 Banks
Press **FADER BANK** to toggle between Fader Bank A and Fader Bank B (shown as an overlay toast with soft-takeover pickup):
- **Bank A — Part Levels**:
  - `F1`: Chords Level (`cf.part_lvl[0]`)
  - `F2`: Bass Level (`cf.part_lvl[1]`)
  - `F3`: Layer Level (`cf.part_lvl[2]`)
  - `F4`: Drums Level (`cf.part_lvl[3]`)
- **Bank B — Filter & FX Mix**:
  - `F1`: Filter Cutoff (`cf.fx.filt_cut`, `20..99`)
  - `F2`: Chorus Mix (`cf.fx.chor_mix`, `0..99`)
  - `F3`: Delay Mix (`cf.fx.dly_mix`, `0..99`)
  - `F4`: Reverb Mix (`cf.fx.rev_mix`, `0..99`)

### 5. Pitch Bend & Modulation Wheels
- **Pitch Wheel (`ADC ch6 PC4`)**: Self-calibrating centre & range; bends active synth voices (`±2` semitones) and transmits MIDI Pitch Bend (`0..16383`).
- **Mod Wheel (`ADC ch9 PC5`)**: Self-calibrating bottom deadzone; adds vibrato (`cr_smk_modw`) and transmits `CC1`.

### 6. 18 Panel Buttons
- **14 FM-1 Function Buttons**: Mapped to the SMK-37 panel buttons (`PRESET`, `CHORD`, `ARP`, `VOICE`, `BASS`, `MIX`, `FX`, `SEQ`, `TAP`, `LOCK`, `OCT -`, `OCT +`, `PLAY`, `REC`) with 1-bit status LEDs (`fm1_led[0..18]`).
- **4 Extra SMK-37 Buttons**:
  - `KNOB BANK` (`btn 0`): Opens/closes **GLOBAL** settings (or returns to **HOME** from Global).
  - `FADER BANK` (`btn 1`): Cycles Fader Bank A (`F1-4 PART LVL`) ↔ Bank B (`F1-4 FX MIX`) and resets soft-takeover catches.
  - `<` (`btn 2`): Select previous item (`K2 -1`).
  - `>` (`btn 3`): Select next item (`K2 +1`).

---

## Flash Layout & Safe Storage

The SMK-37 1 MB SPI NOR flash layout preserves the factory bootloader, calibration/MAC (`0xC0000..0xC1FFF`), and key_mac (`0xF4000..0xFFFFF`):

| Address Range | Size | Purpose |
| :--- | :--- | :--- |
| `0x000000..0x003FFF` | 16 KB | JieLi header & boot0 (**never erased**) |
| `0x004000..0x09CFFF` | 612 KB | CoralFlower application (`sdfile.bin`) |
| `0x09D000..0x0AEFFF` | 72 KB | User patch storage (`ST_BASE`, A/B sectors + slots `0..15`) |
| `0x0AF000..0x0AFFFF` | 4 KB | Firmware owner tag sector (`"SMK37DATACORALFL"`) |
| `0x0B0000..0x0BAFFF` | 44 KB | Reserved VM tail |
| `0x0BB000..0x0BFFFF` | 20 KB | Staged update loader (`FM1_LDR_FLASH`, `LDR_MAX = 20480`) |
| `0x0C0000..0x0C1FFF` | 8 KB | `BTIF` / `USRTRIM` factory calibration (**never erased**) |
| `0x0C2000..0x0DDFFF` | 112 KB | Extended user storage (`USRFLASH`, slots `16..43`) |
| `0x0F4000..0x0FFFFF` | 48 KB | Factory `key_mac` & tail (**never erased**) |

On first boot after switching from stock firmware or another custom firmware (e.g., Felucca, Jangada, SLOOP), CoralFlower checks the owner sector at `0x0AF000`. If it does not match `"SMK37DATACORALFL"`, the user storage regions (`0x9D000..0xBAFFF` and `0xC2000..0xDDFFF`) are cleanly formatted and tagged.
