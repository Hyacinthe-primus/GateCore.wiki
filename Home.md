# GateCore

A standalone access controller for an ESP32-S3 and PN532 reader. The firmware
reads badges over SPI, keeps up to 70,000 users in a PSRAM-backed binary
database on LittleFS, and checks expiry against an NTP-synced clock. A 16x2
LCD and a passive buzzer handle local feedback; the board does not need a
computer to grant or deny access.

The host tool is `gatecore-cli`, a single Rust binary for Windows, Linux and
macOS. It supports one-shot commands and an interactive shell, with raw binary
imports for large databases.

Current versions: gatecore-firmware **1.2.0**, `gatecore-cli` **2.0.1**. The
design notes and release fix list are in
[`CHOICES_AND_MODIFICATIONS.md`](https://github.com/Hyacinthe-primus/RFID_Access_Control/blob/main/CHOICES_AND_MODIFICATIONS.md).

If you are setting the project up for the first time, start with
[Installation](Installation) and then the [CLI Guide](CLI-Guide). The
[README](https://github.com/Hyacinthe-primus/RFID_Access_Control#readme) has the
short version.

## Pages

- [Installation](Installation): CLI and firmware toolchains, drivers, and
  serial permissions.
- [Hardware and Wiring](Hardware-and-Wiring): parts, PN532 switches, pinout,
  and power notes.
- [Firmware Setup](Firmware-Setup): Arduino IDE options, `arduino-cli`, and the
  upload helpers.
- [CLI Guide](CLI-Guide): commands, shell, file formats, import/export/sync,
  renewal, Wi-Fi, and timezone settings.
- [Serial Protocol Specification](Serial-Protocol-Specification): the JSON
  control protocol and raw transfer formats.
- [Troubleshooting](Troubleshooting): common hardware, firmware, CLI, and
  operating-system problems.
- [Project Structure](Project-Structure): file layout and module boundaries.
- [Development](Development): local checks, CI, and releasing.
- [Changelog](CHANGELOG).

## Historical note

The Python CLI shipped with v1.0.1 and earlier and was removed in v2.0.0. The
[Python CLI Guide](Python-CLI-Guide) is kept for people working with those old
releases. For current usage, use the [CLI Guide](CLI-Guide).
