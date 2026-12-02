# Hardware and Wiring

## Parts

| Part | Notes |
|---|---|
| ESP32-S3 development board | Tested with a QFN56 v0.2 board, 8 MB octal PSRAM, 16 MB flash, 40 MHz crystal |
| PN532 NFC/RFID module V3 | Must be switched to SPI mode |
| ST7789 TFT, 320x240, with XPT2046 touch | Landscape orientation; SPI display and touch |
| Passive buzzer | Connected to GPIO 6 |
| Onboard RGB LED | WS2812 on the ESP32-S3 dev board; `RGB_LED_PIN` can override the default |
| USB data cable | Some USB cables are charge-only |
| Breadboard and jumper wires | |
| 2.4 GHz Wi-Fi network | Needed for NTP; admin badges still work without it |

The firmware is built with the ESP32 Arduino core 3.x. It also needs
`Adafruit PN532`, `LovyanGFX` and `ArduinoJson` 7.x. Installation steps for all
three systems are on [Installation](Installation).

The current wiring diagram is `Wiring.png` at the repository root. The pin
tables below list the same connections.

## PN532 mode

| SW1 | SW2 | Mode |
|---|---|---|
| OFF | ON | SPI (use this) |
| OFF | OFF | HSU (UART) |
| ON | OFF | I2C |
| ON | ON | Reserved |

Set **SW1 = OFF** and **SW2 = ON**. Some clones print the switch table in a
different order; follow the silkscreen on your board if it differs. If the
reader does not respond, check the switches and the SPI wiring before changing
the firmware. The boot log prints `[boot] rfid_.begin() OK` even when the PN532
check failed, so do not use that line as proof that the reader initialized.

## PN532 over SPI

The PN532 now has its own SPI bus so it does not share pins with the TFT.

| ESP32-S3 | PN532 | Signal |
|---|---|---|
| GPIO 4 | SCK | SPI clock |
| GPIO 5 | MISO | Master in |
| GPIO 15 | MOSI | Master out |
| GPIO 16 | SS / NSS | Chip select |
| 3V3 | VCC | Power; do not use 5 V |
| GND | GND | Ground |

## ST7789 TFT and XPT2046 touch

The display and touch controller share the SPI3 bus.

| ESP32-S3 | TFT module | Signal |
|---|---|---|
| GPIO 12 | SCLK | SPI clock |
| GPIO 11 | MOSI / SDI | SPI data to display |
| GPIO 13 | MISO / SDO | Touch data from XPT2046 |
| GPIO 10 | CS | Display chip select |
| GPIO 9 | DC / RS | Data/command |
| GPIO 8 | RST | Display reset |
| GPIO 7 | BL / LED | Backlight PWM |
| GPIO 14 | T_CS | Touch chip select |
| 3V3 | VCC | Power |
| GND | GND | Ground |

The touch IRQ pin is not connected. The firmware polls the touch controller.

## Buzzer

| ESP32-S3 | Buzzer | Signal |
|---|---|---|
| GPIO 6 | Signal / + | PWM tone |
| GND | - | Ground |

The buzzer must be passive. The granted tone is an ascending C-major arpeggio
(C5, E5, G5, C6); denied is a descending A-minor sequence (A4, F4, D4, A3).
Each note lasts 375 ms.

## RGB status LED

The firmware uses the dev board's onboard WS2812 when `RGB_BUILTIN` is defined,
which is GPIO 48 on the generic ESP32-S3 variant. Override `RGB_LED_PIN` in
`Config.h` if your board uses another pin.

| State | LED |
|---|---|
| Boot | Blue blink |
| Idle | Dim violet |
| Access granted | Green |
| Access denied | Red |
| Database busy | Peach blink |
| Scan mode | Cyan blink |
| Renewal mode | Magenta blink |
| Lockout | Fast red blink |
| Wi-Fi connecting | Blue blink |
| Wi-Fi result | Green (connected) or red (failed) |

The LED does not block card polling or display updates.

Tie all grounds together and power the TFT from 3.3 V. Do not connect the old
LCD backpack.
