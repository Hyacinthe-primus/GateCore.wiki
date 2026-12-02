# CLI Guide

`gatecore-cli` 2.1.0 is the host tool for firmware 1.3.0. Most commands also work
with older firmware; the places where 1.2 is required are noted below. Install
it first, see [Installation](Installation). The examples use `COM5` on Windows,
`/dev/ttyUSB0` on Linux and `/dev/cu.usbserial-0001` on macOS.

## Running it

With a subcommand, `gatecore-cli` connects, runs the command and exits. With no
subcommand, it opens an interactive shell over one connection:

```bash
gatecore-cli                          # interactive shell
gatecore-cli status                   # one-shot
gatecore-cli --port COM5 list         # explicit port
gatecore-cli list-ports               # show what the OS reports
```

Global options can appear before or after the subcommand:

| Option | Meaning |
|---|---|
| `--port <PORT>` | Serial port. Default: auto-detect. Also `RFID_PORT`. |
| `--baud <N>` | Serial speed, default 2000000. Also `RFID_BAUD`. |
| `-v`, `--verbose` | Print protocol lines. The outgoing Wi-Fi password is masked. |
| `--no-color` | Plain output. `NO_COLOR` and non-TTY output also disable colour. |
| `-V`, `--version` | Print the CLI version. |

`--baud` is not checked against the firmware. The default matches
`SERIAL_BAUD` in `Config.h`; if you change one side, change the other too or
the link will fail at runtime.

Exit codes: `0` success, `1` command failure, `2` usage error, `130` when a
command is interrupted or a prompt is cancelled. `scan` and `tag-renew` treat
Ctrl+C as a normal finish and exit `0`.

Offline commands (`convert`, `list-ports`, `import --dry-run`) never open a
port. `sync --dry-run` still needs the device, because the diff is built from
the device's manifest.

## Commands

```bash
# Users
gatecore-cli list                                   # alias: ls
gatecore-cli add --uid 04AABBCCDD --name "John Smith" --valid-days 30
gatecore-cli add --uid 5AF73581 --name "Hyace"      # admin badge (no --valid-days)
gatecore-cli add                                    # prompts for UID and name
gatecore-cli remove --uid 04AABBCCDD                # alias: rm
gatecore-cli remove --force                         # delete ALL users (backup first)
gatecore-cli remove --force --no-backup
gatecore-cli remove --except 04AABBCCDD,5AF73581    # keep only these UIDs
gatecore-cli rename --uid 04AABBCCDD --name "J. Smith"
gatecore-cli find --uid 04AABBCCDD                  # device-side binary search
gatecore-cli find --name smith                      # device-side substring search

# Bulk
gatecore-cli export users.json                      # .json, .csv or .bin by extension
gatecore-cli import users.csv                       # JSON, CSV or .bin
gatecore-cli import users.json --dry-run            # validate offline
gatecore-cli import users.json --clear              # backup, wipe, then import
gatecore-cli sync users.json                        # make the device match the file
gatecore-cli sync users.bin --dry-run               # show the diff
gatecore-cli sync users.json --stats                # timing breakdown
gatecore-cli convert users.json users.bin           # offline conversion

# Badges
gatecore-cli scan                                   # print the next card UID
gatecore-cli scan --infinite                        # keep scanning until Ctrl+C
gatecore-cli scan --timeout 60
gatecore-cli tag-renew 30 --quota 10                # renew 10 tags with 30 days
gatecore-cli tag-renew 0.01 --quota none            # renew until Ctrl+C

# Device, network, time
gatecore-cli status                                 # database, flash, versions, checksum, mode
gatecore-cli maintenance enable                     # suspend RFID polling and access control
gatecore-cli maintenance disable                    # reinitialize the PN532 and resume
gatecore-cli maintenance status                     # NORMAL or MAINTENANCE
gatecore-cli netstatus                              # Wi-Fi state, SSID, IP, signal
gatecore-cli configure -w "MyWiFi"                  # password prompt
gatecore-cli ntp-time                               # device clock and drift warning
gatecore-cli ntp-sync
gatecore-cli timezone --offset 3600                 # UTC+1
gatecore-cli timezone --offset 3600 --dst 3600      # UTC+1 plus DST
gatecore-cli timezone --offset -18000               # UTC-5
```

`gatecore-cli <command> --help` lists the flags for that command.

## Interactive shell

Run `gatecore-cli` with no subcommand. It finds the board, connects, and then
accepts the same commands and command flags as one-shot mode. Global options
are set when the shell starts, not on individual lines.

```
$ gatecore-cli
gatecore(COM5)> list
gatecore(COM5)> add --uid 04AABBCCDD --name "John Smith" --valid-days 30
gatecore(COM5)> find --uid 04AABBCCDD
gatecore(COM5)> disconnect
gatecore(disconnected)> connect COM7
gatecore(COM7)> exit
```

- `ls` and `rm` are aliases for `list` and `remove`.
- Shell commands: `help` (or `?`), `history`, `version`, `clear`,
  `connect <port>`, `disconnect`, `reconnect`, and `exit`/`quit`.
- `version` prints the CLI, firmware and protocol versions. `help` groups the
  commands; `<command> --help` shows flags.
- TAB completes commands, flags and file paths.
- History is written to `~/.gatecore_cli_history` when the shell exits cleanly.
- The shell asks for confirmation on `remove --force`, `remove --except` and
  `import --clear`. It does not prompt for `sync` or a single `remove --uid`.
  One-shot commands never prompt, so scripts should use `--dry-run` where
  available.
- Ctrl+C clears the current prompt line. During a command it asks the command
  to stop; a second Ctrl+C force-quits.
- After a link failure, the shell tries to reconnect once. If that fails, it
  stays running but disconnected.

## Users and expiration

A user record has these fields:

```json
{
  "uid": "04A1B2C3",
  "name": "Alice Martin",
  "registered": "2026-01-15",
  "valid_days": 365
}
```

- `uid`: 4 to 10 bytes, written as 8 to 20 hex digits. `:`, `-` and spaces are
  accepted as separators and removed. Output is upper case.
- `name`: at most 48 UTF-8 bytes, not characters. Control characters and blank
  names are rejected.
- `registered`: `YYYY-MM-DD`. `add` uses the computer's local date.
- `valid_days`: days from `registered`. Decimals are accepted; `0.01` is about
  14 minutes. `nan`, negative values and dates outside 1970-01-01 through
  2149-06-05 are rejected by the CLI.

The firmware checks expiry at local midnight on `registered + valid_days`.
Fractional days move the boundary within the day. Without NTP sync, normal
badges fail closed with "No Time Sync".

The device timezone should match the machine that stamps the dates. If they
differ, the absolute expiry time shifts by the difference. Set it with
`gatecore-cli timezone`.

### Admin badges

Leave out `--valid-days` to create an admin badge. Admin badges never expire
and work without NTP.

On the wire, firmware 1.2 sends admin records as `"registered": ""` and
`"valid_days": -1.0`. The CLI treats those sentinels as `admin` and prints `-`
in tables. In JSON, omit `valid_days` or set it to `null` for an admin badge.
In CSV, leave the cell empty. In the binary record, `reg_days` is `0xFFFF` and
`valid_days` is `-1.0`.

## File formats

`import`, `export`, `sync` and `convert` use one loader and writer. The format
comes from the extension: `.json` is JSON, `.bin` is binary, and anything else
is CSV.

**JSON** is a top-level array of objects with the fields above. A missing or
null `valid_days` means an admin badge. A missing or null `registered` with
`valid_days` still present is an undated expiring entry: `import` and `convert`
stamp it with today's date, and `sync` may keep the device date as described
below.

**CSV** uses this header:

```csv
uid,name,registered,valid_days
04A1B2C3,Alice Martin,2026-01-15,365
12345678,Admin Garage,,
```

Text files are read as UTF-8 (a UTF-8 BOM is fine). If that fails, they are
read as Windows-1252 and a warning is printed. Excel on Windows often writes
CSV in that encoding.

**BIN** is the device file format: a 7-byte header (`RUD1`, version, record
size) followed by 74-byte records with a CRC32 each. See
[Serial Protocol Specification](Serial-Protocol-Specification).

Bad rows are reported and skipped during `import` and `sync`. `convert` is
stricter: an invalid row or duplicate UID in a JSON/CSV source aborts the whole
conversion. A `.bin` source may contain corrupt records; they are skipped with
a warning.

## Import and export

```bash
gatecore-cli import users.json
gatecore-cli import users.bin
gatecore-cli import users.json --dry-run
gatecore-cli import users.json --clear
gatecore-cli import users.json --clear --no-backup
gatecore-cli import users.json --json-transport
```

`import` is additive. It loads the file, encodes it in the binary record
format on the host, and sends one raw import. The device does not parse JSON on
that path. A `.bin` file's 7-byte header is stripped before transfer; corrupt
records and trailing partial bytes are dropped, so the file is not sent
verbatim.

Before sending, the CLI compares the file's canonical `db_crc32` with the
device's. If they match, there are no duplicate UIDs, and `--clear` is not set,
the transfer is skipped. `--clear` wipes the database first, so the final data
is written in two saves: one for the clear and one at `import_end`.

Capacity is checked before `--clear` wipes anything. A file that would exceed
**70,000 users** is refused. Duplicate UIDs are reported; the device keeps the
first occurrence.

`--json-transport` uses the older `batch_add` path, about 100 users per round
trip. It is slower and exists for old firmware and debugging.

```bash
gatecore-cli export backup.bin
gatecore-cli export users.csv
gatecore-cli export users.json --json-transport
```

`export` chooses JSON, CSV or binary by extension. A `.bin` export uses the
device's binary format and can be imported back. JSON/CSV exports skip corrupt
records with a warning. Files are written to `<file>.part` and renamed on
success, so an interrupted export does not leave a truncated file under the
final name.

### Backups before a wipe

`remove --force` and `import --clear` take a backup first. A failed backup
aborts the operation; `--no-backup` is the explicit opt-out. `remove --except`
does not take a backup.

- `--backup-format ask` is the default and asks whether to save JSON or `.bin`.
  Without a terminal it chooses `.bin`.
- `--backup-format json` and `--backup-format bin` skip the question.
- Backups go to `backups/pre_<reason>_<timestamp>.<ext>` under the directory
  where you ran the command. The reasons are `remove_force` and
  `import_clear`. The repository's `.gitignore` excludes both `backups/`
  locations.

## Sync

`sync` makes the device match a file exactly. It sends only the difference:

```bash
gatecore-cli sync users.json
gatecore-cli sync users.bin --dry-run
gatecore-cli sync users.json --stats
```

1. The CLI asks for `sync_begin` (the device's `db_crc32` and user count).
   If the file has no undated entries and the checksums match, it stops.
2. Otherwise it downloads the per-user manifest and builds three lists:
   remove (device only), add (file only), and replace (same UID, different
   record CRC32). Replacements swap the whole record.
3. It sends the remove list, then the add records, then the replace records in
   one raw transfer.
4. The device applies the changes in RAM, saves once, and returns the new
   `db_crc32`. The CLI compares it with its own and reports a mismatch instead
   of trusting a bare `ok`.

Duplicate UIDs in the file are collapsed first; the last occurrence wins. The
device has no backup step here and `sync` can delete users. Use `--dry-run`
first. An empty file is refused, and a file over 70,000 entries is rejected
before anything is sent.

**Undated entries.** A row with `valid_days` but no `registered` keeps the date
already on the device for an existing normal user. Without that rule, a daily
sync would renew every badge. Existing admin badges have no date, so an
undated entry that matches one becomes an expiring badge dated today. Use
explicit dates when that matters. `--restamp` stamps every undated entry with
today.

`--dry-run` shows the affected UIDs, up to 20 per category. `--stats` prints
timings for each stage. If the transfer stalls or the final save fails, the
board reloads the flash copy and reports the failure; re-running `sync` is safe.

## Tag renewal

```bash
gatecore-cli tag-renew 30 --quota 10       # 10 successful renewals
gatecore-cli tag-renew 0.01 --quota none   # until Ctrl+C
```

The board enters renewal mode and shows "RENEWING NFC TAG / Present Card...".
Each badge presented has `registered` set to today and `valid_days` set to the
requested value. Only badges already in the database are renewed; admin badges
are skipped.

The clock is checked per card, not when the mode starts. If NTP is not synced,
the card is refused with "NTP time not synced -- cannot date the renewal".
Firmware 1.2 includes the UID in the failure; older firmware only reports the
message. `--quota` counts successful renewals, not attempts. Ctrl+C exits
cleanly and returns the board to idle.

## Maintenance mode

```bash
gatecore-cli maintenance enable      # stop polling, show the maintenance screen
gatecore-cli maintenance status      # check the current operating mode
gatecore-cli maintenance disable     # reinitialize the PN532 and resume access control
```

Maintenance mode is stored in NVS and survives reboots. There is no automatic
timeout: the board stays in maintenance until an administrator runs
`maintenance disable`.

While the mode is active, the firmware stops polling the PN532 completely, so
cards cannot reach the authentication pipeline. Access-grant feedback is
suppressed, the buzzer is silenced, and the TFT shows:

```text
SYSTEM UNDER MAINTENANCE

The system is temporarily unavailable.
The system will be back soon.
```

Administrative CLI commands and diagnostics remain available: `status`,
`list`, `add`, `remove`, `import`, `export`, `sync`, `netstatus`, NTP and
timezone commands all work. `scan` and `tag-renew` are refused while
maintenance is active. Toggling maintenance during an active import is also
refused; finish or abort the import first.

On `maintenance disable`, the firmware reinitializes the PN532 and resumes
polling. The reader must see one poll with no card before it accepts a new UID,
so remove any badge lying on the reader before presenting one. A badge left on
the antenna cannot trigger an access decision after maintenance ends.

Maintenance commands use the USB serial console, the same administrative
boundary as the other CLI commands. RFID cards and the TFT cannot change the
mode. Older firmware returns `Unknown command type` for these commands.

## Wi-Fi, NTP and timezone

1. `gatecore-cli configure -w "MyWiFi"` stores the credentials in NVS and tries to
   connect. The password is hidden only when stdin is a terminal. The
   credentials are saved before the connection test, so a failed attempt stays
   configured and is retried at boot; run the command again to replace them.
   `-p` exists, but a password on the command line will end up in shell history.
2. The board attempts NTP at boot if Wi-Fi connects, then resyncs every six
   hours (`NTP_RESYNC_INTERVAL_MS`). A failed boot connection delays the next
   attempt, and an import can defer a resync.
3. `gatecore-cli timezone --offset 3600` sets the GMT offset (UTC+1) and stores it
   in NVS. `--dst SECONDS` adds daylight saving. When connected, the board
   resyncs NTP with the new offset and rolls back if that fails. Offline, it
   applies and stores the offset and syncs later. The CLI warns when the offset
   differs from the host's.

```bash
gatecore-cli ntp-time                    # local time, UTC and drift warning
gatecore-cli ntp-sync
gatecore-cli timezone --offset 7200
gatecore-cli timezone --offset 3600 --dst 3600
```

`ntp-time` warns when the device clock differs from the host by more than five
seconds. `ntp-sync` forces an immediate resync.

## User limit and storage

The database holds at most **70,000 users** (`MAX_USERS`). It lives in PSRAM
behind a custom allocator and is kept physically sorted by UID, so lookup is a
binary search. The file on flash is `users.bin`.

A corrupted record is skipped when the database is loaded. A pre-1.0.1
`users.json` is migrated on first boot and kept as `users.json.bak`.

| Operation | Save strategy |
|---|---|
| `rename`, tag renewal | Single-record seek and write |
| `add` | Rewrite from the insertion point onward |
| `remove`, `clear`, import, sync | Full rewrite |
| `remove --except` | Full rewrite after sorting the keep list |

Full rewrites use a temporary file and compare its CRC32 before replacing
`users.bin`. The firmware's LittleFS does not support truncating a file in
place.
