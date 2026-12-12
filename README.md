# Embedded Debug Tool

A Qt desktop app and matching NXP Kinetis K02 firmware for building timed GPIO test sequences on a PC and running them on the microcontroller.

## About

When bringing up a board you often need the same small stimulus over and over: drive a pin high for 100 ms, wait for another pin to rise, then pulse a third one. This project turns that into data instead of one-off firmware. In the desktop app you build a list of actions and how they follow each other. The app encodes the list, sends it over UART in a CRC-protected frame, and the firmware executes it against a 10 µs timer tick. A sequence can also be stored in the MCU's flash and run automatically at power-up, without the PC.

The repository has two parts:

- `qt_app/`: the host application (C++17, Qt Widgets, Qt SerialPort, CMake)
- `firmware/`: the target application for the `MK02F12810` (Cortex-M4), based on the NXP MCUXpresso SDK

## Features

- Action editor with five action kinds: start, delay, pin write, pin read and pin trigger
- Actions are linked by "run after me" lists, so a sequence can branch and several actions can run in parallel
- Execute a sequence immediately, or write it to flash with or without the "run at boot" flag
- Clear flash and software-reset the MCU from the app
- Serial monitor window with hex view and separate TX/RX filters
- Framed UART protocol with CRC16 on both sides
- A streaming SPI slave session ("cSPI") with a refill handshake, configured from its own window

## How it works

```mermaid
flowchart LR
    subgraph Host["qt_app (PC)"]
        UI["Action list<br/>add / edit / delete"] --> ENC["actionEncoder<br/>binary payload"]
        ENC --> PKT["buildPacket<br/>SOF + ID + LEN + CRC16"]
        MON["Serial monitor"]
    end
    PKT -- "UART0, 115200 baud" --> RX
    subgraph Target["firmware (MK02F12810)"]
        RX["proto_rx_poll<br/>frame parser"] --> DISP{"message ID"}
        DISP -- "0x10" --> PARSE["parse_actions"] --> EXEC["execute<br/>PIT tick = 10 µs"] --> GPIO["GPIO ports A to E"]
        DISP -- "0x90 / 0x91 / 0xCC" --> FLASH["user flash<br/>0x10000, 64 KB"]
        DISP -- "0x50 to 0x5B" --> SPI["SPI0 slave session"]
        DISP -- "0xFF" --> RST["system reset"]
        FLASH -- "at boot, if bootable and CRC ok" --> PARSE
    end
    Target -- "text log" --> MON
```

### Frame format

Every message, in both directions, uses the same frame. Multi-byte fields are big-endian.

| Offset | Size | Field | Value |
|---|---|---|---|
| 0 | 2 | Start of frame | `0xAA 0x55` |
| 2 | 1 | Message ID | see below |
| 3 | 2 | Payload length | 0 to 512 |
| 5 | n | Payload | |
| 5 + n | 2 | CRC16 | CCITT, polynomial `0x1021`, initial value `0xFFFF`, computed over message ID, length and payload |

A reset request has no payload and looks like this on the wire:

```
AA 55 FF 00 00 03 FF
```

| ID | Message | Direction | Meaning |
|---|---|---|---|
| `0x10` | `EXECUTE_ACTIONS` | host → MCU | Run the action list in the payload now |
| `0x90` | `WRITE_FLASH` | host → MCU | Store the action list in flash |
| `0x91` | `WRITE_FLASH_BOOT` | host → MCU | Store it and run it at every boot |
| `0xCC` | `CLEAR_FLASH` | host → MCU | Erase the user flash region |
| `0xFF` | `RESET` | host → MCU | Software reset |
| `0x50` | `CSPI_BEGIN` | host → MCU | Configure and start an SPI slave session |
| `0x52` | `CSPI_DATA` | host → MCU | Chunk of bytes for the SPI transmit buffer |
| `0x59` | `CSPI_REQ` | MCU → host | Transmit buffer is running low, send more |
| `0x54` | `CSPI_END` | host → MCU | No more data, finish the session |
| `0x5B` | `CSPI_TERMINATE` | host → MCU | Abort the session |

The firmware answers with plain text lines such as `Executing...`, `Execution completed` or `Flash programmed`, which the serial monitor shows.

### Actions

An action list is a flat sequence of records. Each record starts with a type byte and an ID, and ends with the IDs of the actions to start when it finishes.

| Type | Kind | Fields after the ID | Behaviour in the firmware |
|---|---|---|---|
| `0x01` | Start | | Entry point. Finishes immediately and starts its followers |
| `0x02` | Delay | duration (ms, µs) | Finishes when the time has passed |
| `0x04` | Pin write | port, pin, initial, target, final level, duration | Drives the pin to the target level, holds it for the duration, then applies the final level |
| `0x05` | Pin trigger | port, pin, initial, target level, timeout | Waits until the pin reads the target level. A timeout aborts the whole run |
| `0x03` | Pin read | port, pin, initial, target, final level, duration | Encoded by the app and parsed by the firmware, but not executed yet (see limitations) |

Ports are numbered 0 to 4 for A to E, pins 0 to 31. Levels are `0x00` low, `0x01` high and `0xFF` "don't care". Durations are sent as a 32-bit millisecond value plus a 16-bit microsecond value and converted to 10 µs ticks on the MCU.

For example, "start, then drive PTD4 high for 100 ms and return it low" is this 18-byte payload:

```
01 00 01 01                                  start, id 0, then run action 1
04 01 03 04 FF 01 00 00 00 00 64 00 00 00    pin write, id 1, port D, pin 4, target high, final low, 100 ms
```

The executor is a polling loop: actions move from idle to pending to running to done, and a finished action marks its followers as pending. A list has to fit into one 512-byte payload, and follower IDs must be below 64.

### Flash

Write Flash stores the complete frame at offset 0 of a 64 KB user region at `0x00010000`. At boot the firmware reads it back, checks the start bytes and the CRC, and runs the actions if the stored message ID is `WRITE_FLASH_BOOT`. The app's **Flash Boot** checkbox selects between the two IDs.

## Hardware

| Function | Pins |
|---|---|
| Host link, UART0 at 115200 8N1 | PTD6 (RX), PTD7 (TX) |
| SPI0 slave for cSPI | PTC4 (PCS0), PTC5 (SCK), PTC6 (SOUT), PTC7 (SIN) |
| Action targets | Any GPIO on ports A to E, selected per action |

## Build

### Desktop app

Requirements: CMake 3.16 or newer, a C++17 compiler, and Qt 6 or Qt 5 with the Widgets and SerialPort modules.

```bash
git clone https://github.com/Tuncayarda/Embedded_Debug_Tool.git
cd Embedded_Debug_Tool/qt_app
cmake -S . -B build-local
cmake --build build-local
```

The executable is named `Debug_ToolV2`. Select the serial port in the main window and press **Connect**.

### Firmware

The firmware is an MCUXpresso SDK application for the `MK02F12810`. `firmware/Debug_Tool.mex` holds the pin, clock and peripheral configuration, and the application code is in `firmware/source/`. The IDE project files are not in the repository, so create an MCUXpresso project for this MCU and import the folders.

## Project structure

```
qt_app/
  mainwindow.*        action list, connect, execute, flash, reset
  actionwindow.*      dialog for adding and editing an action
  cspiwindow.*        SPI slave session settings and data import
  serialmonitor.*     log window
  actionEncoder.h     message IDs, payload encoder, CRC, packet builder
  handlers/           one file per button handler
  utils/              parsing, list rendering, logging helpers
firmware/source/
  Debug_Tool.c        main loop and message dispatch
  uart/               UART driver, frame parser, packet builder, CRC16
  action/             payload parser and action structures
  execute/            sequence executor and pin setup
  flash/              user flash read, erase, program, boot check
  pit/                10 µs periodic timer
  spi/                SPI0 slave setup
  gpio/               GPIO helpers
```

## Known limitations

- **Pin read actions do not run.** The executor has no case for them, so a sequence that contains one stops with `Execution Error!!`.
- **No I2C.** `qt_app/ci2cwindow.ui` is an unused form: it is not part of the CMake target and there is no I2C code on either side.
- **No acknowledgement frames.** The MCU reports results as text only, so the app cannot tell programmatically whether a sequence passed.
- **Input pull configuration** in `gpio_set_input` always writes to port D's pin control register, whatever port the action names.
- **One sequence in flash.** Writing a new one erases the previous one.
- **Build output is committed.** `qt_app/build/`, `firmware/Debug/` and `firmware/Release/` contain generated files and can be ignored.
