# Changelog

## v3
- Debounce: `asym_eager_defer_pk` (8 ms), tuned tapping settings (anti double-click, lower latency).
- 2.4GHz lag / RGB stutter: wireless thread high priority, 50 µs cycle, stack 512 bytes.
- Replaced infinite `bts_is_busy()` waits with timeouts (no more hard freezes).
- Fixed sleep/wake (NVIC shift bug, encoder EXTI, matrix check).
- Corrected 67-LED map and mode indicator LEDs (USB `T` blink, 2-blink confirm).
- Fixed `keymap.c`: charging state, stuck keys, layer switching, Win-lock sync.
- Known: Bluetooth features not thoroughly tested.
