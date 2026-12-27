# AURIX TC375: Time-Controlled CAN Messaging with DMA

Embedded firmware for the **Infineon AURIX™ TC375** (TriCore) running **FreeRTOS**. It sends a counter over **CAN** on a fixed schedule, receives it back, and shows the value on the 4-digit 7-segment display of the THD AdapterLite board. The display is refreshed entirely in hardware by **DMA**, without the CPU.

The code follows a strict four-layer architecture (Tasks → Interfaces → OS → HAL), and the hardware drivers are written at register level.

---

## Features

| Feature | How it works |
|---|---|
| **Time-controlled CAN TX** | GPT12 timer **T6** fires an interrupt every 1 s. Every *N*-th tick (N = 1 or 2), the ISR increments a counter and requests transmission of CAN0 Node 0, TX buffer 0 (ID `0x000`, DLC 8). |
| **CAN RX** | CAN0 Node 1 receives into dedicated RX buffer 0 (standard filter, ID `0x000`) at **500 kbit/s**, sample point 87.5 %. |
| **Display via DMA** | GPT12 **T2** triggers **DMA channel 0**, which streams 4 × 16-bit words from `DisplayOutputFIFO` to the `ASCLIN2` TX register (used in SPI mode), continuously multiplexing the 4 digits. |
| **Switch control** | **S1** → send every 1 s, **S2** → send every 2 s (edge-detected). |
| **Status feedback** | The display shows the last received counter (`0000`–`9999`), or `9999` when no frame arrived. **LED1** flashes for 0.5 s on each successful RX (FreeRTOS software timer). |
| **Debug visibility** | Many `volatile dbg_*` variables mirror DMA, CAN and GPT12 registers so they can be watched live in the debugger. |

## Data flow

```
 S1 / S2 ──► task_Display ──► sets send divider (1 s / 2 s)
                                   │
 GPT12 T6 (1 s) ──► ISR_T6_expired ┤
                                   ├─► T3 counter ++
                                   ├─► counter → CAN0 TX buffer 0 (Message RAM 0xF0200408)
                                   ├─► CAN0 Node 0 transmit request (TXBAR)
                                   └─► vTaskNotifyGiveFromISR(task_Display)
                                                   │
 CAN bus ──► CAN0 Node 1 RX buffer 0 ◄─────────────┘ task_Display reads it
                                                   │
                    Func_SetDisplay / Func_Convert2Display ──► DisplayOutputFIFO[4]
                                                   │
 GPT12 T2 ──► DMA Ch0 ──► ASCLIN2 TXDATA ──► 7-segment display (no CPU involved)
```

## Hardware

- **MCU:** Infineon AURIX™ TC375 (TC37A derivative), e.g. on the *AURIX TC375 Lite Kit*
- **Board:** THD AdapterLite (4-digit 7-segment display, LED1, switches S1/S2)
- **CAN:** Node 0 (TX) and Node 1 (RX) must be connected on the same CAN bus, with transceivers and termination

### Pin assignment

| Signal | Pin | Notes |
|---|---|---|
| Display (ASCLIN2 SPI) | P02.0, P02.3, P02.4 | clock / data / select to the display shift registers |
| Switch S1 | P02.1 | active low |
| Switch S2 | P10.7 | active low |
| LED1 | P10.2 | active low (`clear` = on) |
| CAN transceiver enable | P20.6 | driven low to enable |
| CAN0 Node 0 TX / RX | P20.8 / P20.7 | transmitter |
| CAN0 Node 1 TX / RX | P15.2 / P15.3 | receiver |

## Project structure

```
Level_01_Tasks/          Application: FreeRTOS tasks (task_Display, heartbeat, switches)
Level_02_Interfaces/     Board services: display, LED, switches, ISRs, interrupt vector table
Level_03_OS/FreeRTOS/    FreeRTOS kernel + TriCore TC3 port (TASKING & GCC)
Level_04_HAL/            Register-level drivers: ASCLIN2, CAN (MCAN), CCU, DMA, GPT12, IR, Ports, SCU
Level_Configurations/    FreeRTOSConfig.h, iLLD/startup config, trap logger
Level_Libraries/         Infineon iLLD, SFR headers, startup software (SSW)
References/              Earlier practice stages (05: display by OS, 06: display by interrupt)
docs/                    Additional documentation
Lcf_*.lsl                Linker scripts (TASKING / GCC)
```

A layer only calls the layer directly below it. For details, see [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md).

## Building and flashing

1. Install **AURIX™ Development Studio** with the **TASKING TriCore** toolchain (Windows).
2. *File → Import → Existing Projects into Workspace* and select this folder.
3. Build the **TriCore Debug (TASKING)** configuration.
4. Flash and debug with the included launch file `AURIX_Practice_07_Display-by-DMA TriCore Debug (TASKING).launch`, or with winIDEA (workspace in `winIDEA/`).

Build output (`TriCore Debug (TASKING)/`, `TriCore Release (TASKING)/`) is not tracked in git.

## Usage

1. Power the board and connect both CAN nodes to the bus.
2. After reset, the display shows `0000` and frames are sent every 1 s by default.
3. Press **S1** for a 1-second send interval, or **S2** for a 2-second interval.
4. Each received frame updates the display and flashes LED1. If nothing is received, the display shows `9999`.

## Known limitations

- **DMA channel 1** (T3 → CAN TX buffer) is configured, but its destination address drifted during testing. The T6 ISR therefore currently copies the T3 value into the CAN message RAM with a direct CPU write. The DMA debug code (`dbg_addr_*`) is kept for further investigation.
- CAN RX is polled after each TX notification. `ISR_CAN1_RX.c` is an unused placeholder.
- Only `task_Display` is created. `task_HeartBeat_LED1` and `task_Switches` are present but not started; switch handling lives in `task_Display`.
- The CPU and safety watchdogs are disabled in `Cpu0_Main.c`.

## Credits

- Course framework and layered template: Harald Zweck, Technische Hochschule Deggendorf (THD)
- Infineon iLLD and startup code: © Infineon Technologies AG (Boost Software License 1.0)
- FreeRTOS kernel: © Amazon.com, Inc. (MIT License), see `Level_03_OS/FreeRTOS/license.txt`
