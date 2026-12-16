# zmk-config-phenom

ZMK + [DYA Studio](https://github.com/cormoran/dya-studio) firmware configuration for the **Ergohaven Phenom (`holder-nrf`)** split ergonomic keyboard.

## Hardware Overview

- **MCU**: Dual `nice_nano//zmk` (Pro Micro nRF52840 compatible, left & right halves)
- **Split Roles**: **Right half is Central** (`phenom_right`), **Left half is Peripheral** (`phenom_left`)
- **Matrix**: 5 rows × 8 cols per half (`col2row`), with NFCT pins (`P0.09` / `P0.10`) enabled as GPIOs via `&uicr { nfct-pins-as-gpios; };`
  - `R1..R5`: `P0.08`, `P1.07`, `P1.02`, `P1.01`, `P0.31`
  - `C1..C8`: `P0.29`, `P0.02`, `P1.15`, `P1.13`, `P1.11`, `P0.10`, `P0.09`, `P0.06`
- **Modular Thumb Bay (via ZMK snippets)**:
  - **PMW3610 Trackball** (`left-trackball` / `right-trackball`): SPI1 half-duplex 3-wire SDIO (`SCK=P1.06`, `SDIO=P1.04`, `CS=P0.24`, `MOTION=P0.22`)
  - **EC11 Encoder** (`left-encoder` / `right-encoder`): `A=P0.20`, `B=P0.17`, push button wired in matrix at `R5 × C8` (`RC(4,7)` / `RC(4,15)`)

## Included DYA Studio Modules

- **Core & Connection**: `zmk-module-ble-management`, `zmk-feature-os-detection`, `zmk-feature-default-layer`, `zmk-feature-custom-settings`, `zmk-module-settings-rpc`, `zmk-feature-device-info`, `zmk-feature-watchdog`
- **Pointing & Input**: `zmk-driver-pmw3610-with-custom-studio-rpc`, `zmk-module-runtime-input-processor`, `zmk-feature-input-stream`
- **Runtime Editing**: `zmk-feature-runtime-macro` (`&rmacro`), `zmk-feature-runtime-combo`, `zmk-feature-runtime-tapdance` (`&rtd`), `zmk-behavior-runtime-sensor-rotate` (`&rsr_*`)
- **Diagnostics & Layout**: `zmk-feature-kscan-diagnostics` (with split relay), `zmk-feature-module-physical-layout`, `zmk-module-battery-history`, `zmk-feature-fast-keymap`

> **Note on omitted modules**:
> - RGB / LED animation modules are excluded because `holder-nrf` leaves the modular LED pin (`CN3/CN6` pin 14) unconnected.
> - `zmk-feature-typing-heatmap` is currently an unimplemented upstream template repo and is not included.

## Firmware Artifacts (`build.yaml`)

| Artifact | Half | Module Slot | Purpose |
| --- | --- | --- | --- |
| `phenom_right` | Right (Central) | None / Switch | Base Central firmware with ZMK Studio + DYA Studio RPC |
| `phenom_right_trackball` | Right (Central) | Right PMW3610 | Central + Right trackball |
| `phenom_right_encoder` | Right (Central) | Right EC11 | Central + Right rotary encoder |
| `phenom_right_reset` | Right (Central) | — | Resets NVS settings on boot (`CONFIG_ZMK_SETTINGS_RESET_ON_START=y`) |
| `phenom_left` | Left (Peripheral) | None / Switch | Base Peripheral firmware |
| `phenom_left_trackball` | Left (Peripheral) | Left PMW3610 | Peripheral + Left trackball (relayed to Central) |
| `phenom_left_encoder` | Left (Peripheral) | Left EC11 | Peripheral + Left rotary encoder |
| `phenom_left_reset` | Left (Peripheral) | — | Resets Peripheral NVS settings on boot |

## Default Keymap & Studio

- **Layers**: `0: Base`, `1: Windows`, `2: Mac`, `3: iOS`, `4: Linux`, `5: Lower`, `6: Raise`, `7: Mouse` (auto-mouse), `8: Scroll`, `9: Config`
- **ZMK / DYA Studio** is unlocked by default (`CONFIG_ZMK_STUDIO_LOCKING=n`), so no manual unlock key press is needed when connecting via USB or BLE. Hold **Lower** + **Raise** simultaneously to enter **Config** (Layer 9) for bootloader, reset, BT profile switching, OS default layer switching, and test slots.
