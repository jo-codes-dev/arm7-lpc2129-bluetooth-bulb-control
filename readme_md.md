# ARM7 LPC21xx Bluetooth & Manual Bulb Control

An embedded C project for the **NXP LPC2129 (ARM7TDMI)** microcontroller that implements a dual-mode lighting control system for two rooms (2 bulbs per room). Users can seamlessly toggle between **Bluetooth Mode** (controlled wirelessly via UART serial commands) and **Manual Mode** (controlled via physical hardware switches) using a dedicated mode switch.

---

## Features

- **Dual Operating Modes:** Switch instantly between wireless Bluetooth control and physical manual switch control using a single push button (`mode_sw`).
- **Multi-Room Control:** Independently manage **Room 1** (Bulb 1 & Bulb 2) and **Room 2** (Bulb 1 & Bulb 2).
- **Interactive UART Menu:** Displays clear status messages and menu prompts over Bluetooth (e.g., HC-05 / HC-06 module) at **9600 baud**.
- **Switch Debouncing:** Built-in timer-based millisecond delay (`delay_ms`) for reliable mode-switch detection.
- **Modular Codebase:** Clean separation of main logic, hardware drivers, room control routines, and pin definitions.

---

## Hardware Requirements

- **Microcontroller:** NXP LPC2129 / LPC21xx (ARM7TDMI core)
- **Bluetooth Module:** HC-05 or HC-06 (connected to UART0)
- **Switches:** 5 Push Buttons / Toggle Switches (1 for Mode, 4 for Room Bulbs)
- **Output:** 4 LEDs (or Relay Modules with bulbs)
- **Development Board & Programmer:** LPC2129 dev board, USB-to-TTL / Flash Magic

---

## Pin Configuration (`Port 0`)

| Component | Pin | Direction | Description |
| :--- | :--- | :--- | :--- |
| **UART0 TX / RX** | `P0.0` / `P0.1` | Output / Input | Connected to Bluetooth module (`RX`/`TX`) |
| **Mode Switch** | `P0.12` | Input | Toggles between Bluetooth and Manual Mode (Active Low) |
| **Room 1 Switch 1** | `P0.13` | Input | Manual control for Room 1 Bulb 1 (Active Low) |
| **Room 1 Switch 2** | `P0.14` | Input | Manual control for Room 1 Bulb 2 (Active Low) |
| **Room 2 Switch 1** | `P0.15` | Input | Manual control for Room 2 Bulb 1 (Active Low) |
| **Room 2 Switch 2** | `P0.16` | Input | Manual control for Room 2 Bulb 2 (Active Low) |
| **Room 1 Bulb 1** | `P0.17` | Output | LED / Relay for Room 1 Bulb 1 |
| **Room 1 Bulb 2** | `P0.18` | Output | LED / Relay for Room 1 Bulb 2 |
| **Room 2 Bulb 1** | `P0.19` | Output | LED / Relay for Room 2 Bulb 1 |
| **Room 2 Bulb 2** | `P0.20` | Output | LED / Relay for Room 2 Bulb 2 |

---

## Project Structure

```text
arm7-lpc21xx-bluetooth-bulb-control/
├── main_bt.c          # Entry point; initializes GPIO/UART and loops between modes
├── drivers_bt.c       # Timer0 delay and UART0 initialization/TX/RX drivers
├── room_driver_bt.c   # Bluetooth menu, Room 1 & 2 control, and Manual mode logic
├── header_bt.h        # Pin mappings, typedefs, and function declarations
├── Startup.s          # ARM7 startup assembly file for LPC21xx
└── README.md          # Project documentation
```

*(Note: `main.c` is identical to `main_bt.c` and can be removed if not needed by your Keil project target.)*

---

## How to Use

### 1. Build & Flash
1. Open the project in **Keil uVision** (configured for `LPC2129`, 12 MHz crystal).
2. Ensure `Startup.s`, `main_bt.c`, `drivers_bt.c`, `room_driver_bt.c`, and `header_bt.h` are included in your Source Group.
3. Build the target (`F7`) to generate the `.hex` file (enable *Create HEX File* under **Options for Target → Output** if not already checked).
4. Flash the `.hex` file to the LPC2129 board using **Flash Magic** or your preferred ISP tool.

### 2. Bluetooth Mode (Default at Startup)
Pair your smartphone with the HC-05/HC-06 module and open any Serial Bluetooth Terminal app (**9600 baud, 8N1**).

**Main Menu:**
- Send `1` → Select **Room 1**
- Send `2` → Select **Room 2**
- Send `3` → Exit to Manual Mode

**Room Sub-Menu (Room 1 & Room 2):**
- Send `1` → Turn **ON** Bulb 1
- Send `2` → Turn **OFF** Bulb 1
- Send `3` → Turn **ON** Bulb 2
- Send `4` → Turn **OFF** Bulb 2
- Send `5` → Go back to Main Menu

### 3. Manual Mode
- Press the **Mode Switch (`P0.12`)** at any time to switch between Bluetooth Mode and Manual Mode.
- In Manual Mode, use switches `P0.13`–`P0.16` to directly turn the corresponding bulbs ON (active low) or OFF.