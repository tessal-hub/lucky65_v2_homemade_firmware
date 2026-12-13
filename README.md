# Weikav Lucky65 V2 — Community Fixed Firmware (67-LED, Tri-Mode, VIA)

🇬🇧 English | [🇻🇳 Tiếng Việt](README.vi.md)

Unofficial QMK firmware for the **Weikav Lucky65 V2** (**67-LED ANSI** PCB, non-split space), built on the QMK WB32 tree with the stock wireless library `lib_bts.a` (`v2.8.2`).

**Why this exists:** the vendor's newer firmware no longer receives bug fixes, so this project patches the known problems itself. It keeps all 3 connection modes (USB / Bluetooth 1–3 / 2.4GHz), VIA v3 support, and flashes over USB-C via WB32 DFU (no SWD programmer needed).

> [!WARNING]
> **Bluetooth is not well tested.** Most Bluetooth features (pairing, reconnect, switching, sleep/wake, battery display) have had only limited testing. USB and 2.4GHz were tested more. Expect rough edges and please report issues.

> [!CAUTION]
> This firmware is for the **67-LED** board (one LED under Space). On the 69-LED split-space board the status LEDs will be shifted by 2 keys. Flashing is at your own risk.

## Hardware

| Item | Value |
| :--- | :--- |
| MCU | Westberry `WB32FQ95` (Cortex-M3), 256 KB Flash, 36 KB SRAM |
| Bootloader | WB32 DFU (`342D:DFA0`) |
| Runtime USB ID | `342D:E407` (`Lucky65V2`) |
| Connectivity | USB-C, Bluetooth ×3 (Q/W/E), 2.4GHz dongle (R) |
| Configurator | VIA v3 (`lucky65V2.json`) |

## Fixes in v3

- **Chattering / double-click & input latency:** `asym_eager_defer_pk` debounce (8 ms), tuned tapping settings.
- **2.4GHz lag & RGB stutter:** wireless thread at high priority, 50 µs cycle, stack 128 → 512 bytes.
- **Hard freezes:** infinite `while (bts_is_busy())` loops replaced by timeout waits.
- **Sleep/wake:** fixed NVIC bit-shift bug, encoder EXTI no longer overrides matrix wake, direct matrix check before sleep.
- **LED mapping & mode indicators:** corrected 67-LED map; USB (`T`) now blinks; 2-blink confirm when re-selecting the current mode.
- **`keymap.c`:** charging state machine split from RGB drawing, stuck `chrg_flag` fixed, stuck keys on `Shift+Esc` / `Num_To_F1` fixed, Win-lock synced across USB/wireless.

## Files

| File | Purpose |
| :--- | :--- |
| `lucky65v2_67led_v3_via.bin` | Firmware for WB32 DFU flashing |
| `lucky65v2_67led_v3_via.hex` | Intel HEX (backup) |
| `lucky65v2_67led_v3.patch` | `git diff` against [`gskycraig/QMK_Lucky65`](https://github.com/gskycraig/QMK_Lucky65) |

## Flashing

**Enter DFU:** switch to USB mode, unplug the cable, hold `Esc`, plug in USB-C, hold ~2 s. The device appears as `342D:DFA0`. (Otherwise use the physical reset button on the PCB.)

**Windows (QMK Toolbox):** install drivers (Tools → Install Drivers, or Zadig → WinUSB for `342D:DFA0`), open the `.bin`, click Flash.

**CLI (Windows / Linux):**
```bash
wb32-dfu-updater_cli -t -s 0x08000000 -D lucky65v2_67led_v3_via.bin
```

**Linux setup:** install [`wb32-dfu-updater`](https://github.com/WestberryTech/wb32-dfu-updater) (AUR: `wb32-dfu-updater-git`) and add udev rules:
```bash
sudo tee /etc/udev/rules.d/50-lucky65v2.rules <<'EOF2'
SUBSYSTEMS=="usb", ATTRS{idVendor}=="342d", ATTRS{idProduct}=="dfa0", MODE="0666", TAG+="uaccess"
SUBSYSTEMS=="usb", ATTRS{idVendor}=="342d", ATTRS{idProduct}=="e407", MODE="0666", TAG+="uaccess"
KERNEL=="hidraw*", ATTRS{idVendor}=="342d", ATTRS{idProduct}=="e407", MODE="0666", TAG+="uaccess"
EOF2
sudo udevadm control --reload-rules && sudo udevadm trigger
```

After the first flash, hold **`Fn + Esc` for 5 s** to clear old EEPROM.

## VIA

Use a Chromium browser → [usevia.app](https://usevia.app) → Settings → enable *Show Design tab* → Design → load `lucky65V2.json` → Configure → Authorize device.

## Shortcuts

| Keys | Action | LED |
| :--- | :--- | :--- |
| `Fn + Q / W / E` | Bluetooth 1 / 2 / 3 (tap: reconnect, hold 3 s: pair) | Q cyan / W yellow / E pink |
| `Fn + R` | 2.4GHz (tap / hold 3 s to pair) | R blue |
| `Fn + T` | USB wired | T white |
| `Fn + Tab` (3 s) | Windows ↔ macOS | Tab blinks 1× / 3× |
| `Fn + Esc` (5 s) | Factory reset (EEPROM) | All red ×3 |
| `Fn + Space` (hold) | Battery level | Number row `1..0` |
| `Fn + LWin` | Lock Win key | LWin white |
| `Fn + LCtrl` | Number row ↔ F1–F12 | |
| `Fn + Backspace` | RGB on/off | |
| `Fn + \` / `Enter` | Next effect / color preset | |
| `Fn + ↑↓ / ←→` | Brightness / speed | |

Blink codes: 500 ms = reconnecting, 200 ms = pairing, solid 2 s = connected, double blink = already in this mode. LCtrl LED: blue = charging, red blink = battery ≤ 30%.

## Build from source

```bash
sudo apt install -y git make gcc-arm-none-eabi binutils-arm-none-eabi libnewlib-arm-none-eabi python3-pip
pip3 install --user qmk
git clone https://github.com/gskycraig/QMK_Lucky65.git && cd QMK_Lucky65
git apply /path/to/lucky65v2_67led_v3.patch
qmk clean
make -j$(nproc) lucky65v2_:via || true
qmk compile -kb lucky65v2_ -km via -j $(nproc)
```

## Troubleshooting

- **DFU not detected (Windows):** install WinUSB via Zadig, use a direct port and a data-capable cable.
- **`Permission denied` (Linux):** re-apply the udev rules and replug.
- **2.4GHz won't pair:** hold `Fn + R` 3 s until R blinks fast, then replug the dongle within 10 s.
- **Wrong keymap / odd LEDs after update:** `Fn + Esc` for 5 s.
