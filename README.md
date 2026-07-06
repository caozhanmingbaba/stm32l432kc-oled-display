# STM32L432KC OLED Display

Mbed project for displaying the current date and time on a 128×64 I2C OLED with a Nucleo-L432KC board.

## Hardware

- Nucleo-L432KC
- 128×64 I2C OLED
- Jumper wires

| OLED | Nucleo-L432KC |
| --- | --- |
| GND | GND |
| VCC | 3V3 |
| SCL | D5 |
| SDA | D4 |

## Files

- `main.cpp` — date/time display loop
- `OLED.cpp`, `OLED.h` — OLED driver
- `OLED_Data.cpp`, `OLED_Data.h` — fonts and image data
- `Project report_CE2_SongZexu_2960231S.pdf` — project report

## Run

1. Import the repository into Mbed Studio.
2. Select `NUCLEO_L432KC` as the target.
3. Build and flash the project.

## Author

Zexu Song (Ted)
