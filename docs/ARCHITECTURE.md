# Architecture

This document describes the software layers, the peripherals used, and the runtime behaviour of the firmware.

## 1. Layer model

```
┌──────────────────────────────────────────────────────────────┐
│ Level_01_Tasks        FreeRTOS tasks (application logic)     │
├──────────────────────────────────────────────────────────────┤
│ Level_02_Interfaces   Board services + ISRs (L02_Return_Type)│
├──────────────────────────────────────────────────────────────┤
│ Level_03_OS           FreeRTOS kernel, TC3 port              │
├──────────────────────────────────────────────────────────────┤
│ Level_04_HAL          Register-level drivers (HAL_Return_Type)│
├──────────────────────────────────────────────────────────────┤
│ Level_Libraries       Infineon iLLD, SFR headers, SSW startup│
└──────────────────────────────────────────────────────────────┘
```

- Every service returns a status code: `L02_E_OK` / `L02_E_NOT_OK` on Level 02 and `HAL_E_OK` / `HAL_E_NOT_OK` on Level 04.
- Level 02 hides board wiring. For example, `Func_Adapter_LED1_on()` maps to `Func_clear_Port_10_Pin_2()` because LED1 is active low.
- The HAL writes SFRs directly through the iLLD register headers (`IfxDma_reg.h`, `IfxGpt12_reg.h`, ...). The CAN driver additionally uses the iLLD `IfxCan_Can` driver for module, node, and filter setup.

## 2. Startup sequence

`Cpu0_Main.c → core0_main()`:

1. `Func_Init_IVT()`: install the CPU0 interrupt vector table
2. Enable interrupts, disable the CPU and safety watchdogs
3. Synchronise with CPU1/CPU2 (`IfxCpu_emitEvent` / `IfxCpu_waitEvent`)
4. `Tasks_Init()` (in `Task_Objects.c`):
   - create `task_Display` (priority 1)
   - preset the send divider to 1 s, initialise and start GPT12 T6 with its interrupt
   - initialise LED1
   - `vTaskStartScheduler()`. This call never returns.

CPU1 and CPU2 only run their idle loops.

## 3. Tasks

| Task | File | Created | Purpose |
|---|---|---|---|
| `task_Display` | `Level_01_Tasks/CPU_0/Task_Display.c` | yes | Initialises the display, LED, switches, CAN and DMA. Waits for a task notification from the T6 ISR (10 ms timeout), reads CAN RX and updates the display and LED. Polls S1/S2 for edges. |
| `task_HeartBeat_LED1` | `Task_HeartBeat_LED1.c` | no | LED1 blinks 1 s on / 2 s off (heartbeat, from earlier practices) |
| `task_Switches` | `Task_Switches.c` | no | Switch polling; its logic was moved into `task_Display` |

FreeRTOS configuration (`Level_Configurations/FreeRTOSConfig.h`): CPU clock 300 MHz, tick 1 kHz, software timers enabled (used for the non-blocking 0.5 s LED flash).

## 4. Interrupts

| ISR | Source | Target | File |
|---|---|---|---|
| `ISR_T6_expired` | GPT12 T6 underflow | CPU0 | `Level_02_Interfaces/AdapterLite/ISR_GPT120_T6.c` |
| `ISR_DMA_Ch1_Completed` | DMA channel 1 | CPU0 | `ISR_DMA_Ch1.c` (clears flags only) |
| – | GPT12 T2 | **DMA Ch0** (`TOS_DMA`) | `TC375_SRN_GPT12_T6_functions.c` |

**`ISR_T6_expired`** (every 1 s):
1. Clear the service request flags.
2. Increment `g_send_tick`. When it reaches `g_send_divider` (1 or 2):
   - read T3, add 1, write it back (T3 is a software-advanced 16-bit counter)
   - write T3 into CAN0 TX buffer 0 data byte 0 (`0xF0200408`)
   - `Func_CAN_send_counter_via_dma()` sets `TXBAR` bit 0 and starts transmission
   - `vTaskNotifyGiveFromISR(handle_task_Display)`
3. `portYIELD_FROM_ISR`.

## 5. Peripherals

### 5.1 GPT12

| Timer | Role |
|---|---|
| T2 | Display refresh clock; its service request triggers DMA Ch0 (`DISPLAY_REFRESH_RATE = 0x12`, > 40 kHz) |
| T3 | 16-bit message counter (timer mode, not running, advanced by the T6 ISR) |
| T6 | 1 s time base (`T6I = 7`, `BPS2 = 2`, reload via `CAPREL = 0xBEFB`) |

### 5.2 DMA

**Channel 0: display refresh**
- Source: `DisplayOutputFIFO[4]` (16-bit, circular source buffer of 4 entries, `CBLS = 3`)
- Destination: `ASCLIN2_TXDATA` (fixed)
- 4 moves per transfer (`BLKM = 2`), 16-bit (`CHDW = 1`), continuous mode, hardware request from GPT12 T2

**Channel 1: counter → CAN**
- Source: `GPT120_T3`, destination: CAN0 message RAM TX buffer 0 DB0 (`0xF0200408`)
- Software triggered (`SHCT = 1`, `CHCSR.SCH`), 32-bit single move
- See *Known limitations* in the README: the ISR currently performs this copy with a CPU write.

### 5.3 ASCLIN2 (display)

Used as an SPI-like synchronous interface towards the AdapterLite's display shift registers. Each FIFO word is `(segment_code << 8) | position_code`. The position codes for the four digits are `0xF1, 0xF2, 0xF4, 0xF8`.

The display pipeline in `IF_Display.c`:

```
Func_SetDisplay(char, pos)  → DisplayInputBuffer[4]     (DisplayPrompt enum)
Func_EncodeDisplayInput     → DisplayInputEncoded[4]    (7-segment code, active low, e.g. '0' = 0xC0)
Func_BuildDisplayOutput     → DisplayOutputBuffer[4]    (segment + position)
Func_Build_ASCLIN_FIFO_Format → DisplayOutputFIFO[4]    (16-bit words read by DMA Ch0)
```

`Func_Convert2Display()` runs the last three steps. After that, DMA Ch0 picks up the new content automatically.

### 5.4 CAN (MCAN, module CAN0)

| | Node 0 (TX) | Node 1 (RX) |
|---|---|---|
| Pins TX / RX | P20.8 / P20.7 | P15.2 / P15.3 |
| Mode | 1 dedicated TX buffer, 8-byte data | dedicated RX buffers, 8-byte data |
| Message RAM | TX buffers at `0x400` | filters at `0x100`, RX buffers at `0x200` |
| Bit rate | 500 kbit/s, sample point 87.5 % | same |
| ID | standard `0x000`, DLC 8 | filter: classic, ID `0x000` → RX buffer 0 |

The transceiver is enabled through P20.6 (low). Loopback is disabled, so a real bus connection between both nodes is needed. Register-level MCAN init notes are in `Level_04_HAL/TC375_CAN/TC375_MCAN_docu.md`.

## 6. Debugging

Watch these variables in the debugger (winIDEA or AURIX Development Studio):

| Variable | Meaning |
|---|---|
| `dbg_t6_isr_hits` | number of T6 ISR entries |
| `dbg_t3_val`, `dbg_tx_db0_u16` | counter value before sending / value in the TX buffer |
| `dbg_can_tx_req`, `dbg_can_tx_ok` | TX requests / completed transmissions |
| `dbg_can_rx_ok`, `dbg_can_rx_to` | successful receptions / polls without new data |
| `dbg_can0_psr`, `dbg_can1_psr`, `dbg_can0_ecr`, `dbg_can1_ecr` | protocol status and error counters |
| `dbg_rxCnt` | last received counter shown on the display |
| `dbg_addr_*`, `dbg_DMA_CH1_*` | DMA channel 1 address-drift investigation |

## 7. Project history

This project builds on earlier practice stages kept in `References/`:

- **Practice 05, display by OS:** the display is refreshed by a FreeRTOS task
- **Practice 06, display by interrupt:** the display is refreshed from a timer ISR
- **Practice 07 (this project), display by DMA:** the display is refreshed by DMA, plus time-controlled CAN TX/RX
