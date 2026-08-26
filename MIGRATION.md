# Advantage360 SmartSet → Advantage360 Professional migration

## Source backup

- Source files included in this repository: `smartset-source/`
- A complete raw keyboard-drive backup is stored locally and intentionally excluded from GitHub.
- Active SmartSet profile: **1**
- SmartSet firmware: **1.0.71** on both halves
- Country/layout: **US**
- Profiles 2–9 contain no remaps or macros.
- `LAYOUT~1` is a duplicate short-name directory; its layout checksums match `layouts`.

## Profile 1 conversion

### Base layer

| Physical key | SmartSet action | ZMK conversion |
|---|---|---|
| Up | Down | `&kp DOWN` |
| Down | Up | `&kp UP` |
| Left Ctrl | Left GUI/Windows | `&kp LGUI` |
| Right Windows | Right Alt | `&kp RALT` |
| Home | Left Ctrl | `&kp LCTRL` |
| End | Hold Keypad layer | `&mo 1` |
| Page Down | Ctrl+Alt+GUI+Shift (Hyper) | `&kp LS(LA(LC(LGUI)))` |

### Keypad layer

- Physical 7 → normal `7`
- Physical 8 → keypad `*`
- Physical 0 → `=`
- U I O → normal digits 7 8 9
- J K L → normal digits 4 5 6
- M , . → normal digits 1 2 3
- `/` → normal slash
- Left Ctrl → Left GUI/Windows
- Right Windows → Right Alt
- E R → `( )`
- D F → `{ }`
- C V → `[ ]`

The SmartSet macro speed/repeat tokens are unnecessary in ZMK because each symbol is represented directly by a ZMK keycode.

## Files prepared

- Migrated keymap: `config/adv360.keymap`
- Original active SmartSet layout: `smartset-source/layout1.txt`
- SmartSet settings snapshot: `smartset-source/settings.txt`
- Local firmware build: **passed for both keyboard halves**

## Remaining before flashing

1. Verify how the user accesses the keypad layer. The current SmartSet profile maps End to a momentary keypad shift; the draft preserves that behavior.
2. Test the four-modifier Hyper key on the target OS.
3. Flash only after the Advantage360 Professional is available, then test both halves and every migrated key.
