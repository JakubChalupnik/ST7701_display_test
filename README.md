# ST7701S 2.86" 376×960 Display Test (ESP32-S3 + ESPHome)

Minimal ESPHome bring-up configuration for a **2.86" bar-type IPS TFT LCD (`376 × 960`)** driven by a **Sitronix ST7701S** controller over **16-bit Parallel RGB565 + 9-bit 3-wire SPI**, tested on an **ESP32-S3-N16R8** with **ESPHome 2026.12.2** (`esp-idf`).

## Hardware Tested

- **Display Module:** `VER: tft ht2.86 2.0` / flex `RGB NB3.18-168` (`ER-TFT2.86-1` compatible)
  - **Resolution:** `376 × 960` IPS TFT
  - **Controller:** Sitronix `ST7701S` (no internal GRAM; continuous RGB refresh required)
  - **Interface:** 16-bit Parallel RGB565 (`R0–R4`, `G0–G5`, `B0–B4`, `CLK`, `DEN`, `HS`, `VS`) + 9-bit 3-wire SPI init (`CS`, `SCL`, `SDA`) on a 2×15 2.54 mm header
  - **Onboard Power/Backlight:** `U2` (`662K` / XC6206 3.3 V LDO) + `U3` boost LED backlight driver controlled via `BL` → **power `VCC` with `5V`** (feeding `3.3V` starves the `662K` LDO and causes panel flicker).
- **MCU Board:** Full-pinout **ESP32-S3-WROOM-1-N16R8** (16 MB Flash, **8 MB Octal PSRAM**).
  - **Octal PSRAM (`R8`) is strongly recommended:** A `376 × 960` RGB565 framebuffer is ~705 KB and needs `~16 MHz` PCLK (~37 Hz refresh) for a rock-solid, shimmer-free image. Lowering PCLK to `10 MHz` (typical Quad-PSRAM ceiling on `R2` boards like the LOLIN S3 Mini) introduces visible shimmer on dark areas.

## Wiring (`ESP32-S3-N16R8` → Display Header)

Avoid `GPIO35–37` (Octal PSRAM), `GPIO0/45/46` (strapping pins), and `TX/RX` (`GPIO43/44` for `USB-UART`). If your S3 board has onboard Camera (`_`) or microSD (`~`) headers, leave them unplugged.

| Display Pin | Function | ESP32-S3 GPIO |
|---|---|---|
| `R0, R1, R2, R3, R4` | Red (5-bit, LSB→MSB) | `4, 5, 6, 7, 15` |
| `G0, G1, G2, G3, G4, G5` | Green (6-bit, LSB→MSB) | `16, 17, 18, 8, 3, 9` |
| `B0, B1, B2, B3, B4` | Blue (5-bit, LSB→MSB) | `10, 11, 12, 13, 14` |
| `CLK` | Pixel Clock (PCLK) | `41` |
| `DEN` | Data Enable (DE) | `42` |
| `HS` | Horizontal Sync | `1` |
| `VS` | Vertical Sync | `21` |
| `CS` | 3-wire SPI Chip Select | `38` |
| `SCL` | 3-wire SPI Clock | `39` |
| `SDA` | 3-wire SPI Data | `40` |
| `RST` | Hardware Reset | `47` |
| `BL` | Backlight Enable | `2` |
| `VCC` (×3) | Power Input | `5V` |
| `GND` (×2) | Ground | `GND` (tie both pins) |

## Key Display Parameters

- **ESPHome Platform:** `mipi_rgb` (`model: CUSTOM`, `framework: type: esp-idf`, `psram: { mode: octal, speed: 80MHz }`)
- **SPI Init:** Software 9-bit 3-wire SPI (`dc_pin` omitted), `1 MHz`, `MODE0`, using the EastRising `ER-TFT2.86-1` ST7701S init sequence (notably `0xC0: [0x78, 0x00]`, VCOM `0x78`, and the panel-specific `0xE0–0xEF` GIP table).
- **RGB Timings:** `pclk_frequency: 16MHz`, `pclk_inverted: false` (rising edge), `HS = 20 / 20 / 20`, `VS = 3 / 20 / 12`, `color_order: RGB`, `invert_colors: false`.

## Build & Flash

Connect USB-C to the **`USB-UART`** port and run:

```bash
esphome run st7701s-test.yaml
```

On boot, the display renders a static bring-up pattern: four horizontal color bands (**Red, Green, Blue, Dark Gray**), a 2 px white border around all four `376 × 960` edges, and a white diagonal `X`.
