# 🎮 Reaction Time Game on FPGA Z7-20

A **reaction time measurement game** on **Zynq-7000 (Z7-20)** using a **custom SPI-driven PMOD OLED** and a **4×4 keypad**.  
When a random number appears on the OLED, press the matching keypad key as fast as you can—your **reaction time (ms)** is measured and displayed.

---

## 🚀 Features

- **Platform**: Zynq-7000 Z7-20 (PS @ 100 MHz)
- **Tool**: Vivado/SDK 19.1
- **Display**: PMOD OLED (128×32) via **custom SPI controller**
- **Input**: 4×4 keypad with interrupt handling
- **Game Logic**:
  - Random number (1–9) generation on PS
  - Timer start on number display, stop on key press
  - Reaction speed measured in milliseconds
  - OLED output for both reaction time and error messages

---

## 🛠️ Repository Layout
```
ReactionSpeedTester/
├── ip_repo/
├── ReactionSpeedTester.src/
├── sdk_src/
│ └── main.c
├── docs/
└── README.md
```

---

## ⏱️ Game Flow

1. **Idle**: OLED shows `"Press <A> to Start."` and waits for `<A>` key.  
2. **Show**: A random digit between 1 and 9 is displayed on the OLED.  
3. **Start Timer**: Timer is enabled immediately after the digit is shown.  
4. **User Input**:  
   - If the pressed key matches the random number → Timer stops and reaction time is captured.  
   - If the pressed key does not match → OLED displays **"Wrong Number!!"**.  
5. **Display**:  
   - On correct input → OLED shows `"TIME: xxx ms"`.  
   - On wrong input → OLED shows `"Wrong Number!!"`.  
6. **Restart**: User presses `<A>` again to return to **Idle** and start the next round.  

---

## 🧩 System Block Diagram

![System Block Diagram](docs/block_diagram.png)

---

## ⚙️ System Operation

The system is implemented as a **hardware-software co-design** on Zynq:

- **Processing System (PS)**  
  - Generates a random number (1–9).  
  - Sends this number to the **OLED controller IP** through AXI-Lite.  
  - Starts the **timer IP** when the number is displayed.  
  - Handles **interrupts** from the keypad IP when a key is pressed.  
  - Reads the final timer value and compares the key input with the random number.  
  - Displays the reaction time or `"Wrong Number!!"` message on the OLED.  

- **Programmable Logic (PL)**  
  - **OLED Controller IP**: Custom SPI driver that converts ASCII codes into pixel data and transmits them to the PMOD OLED.  
  - **Keypad IP**: Continuously scans the keypad and raises an interrupt to the PS when a key is pressed. The pressed key value is stored in a register accessible via AXI.  
  - **Timer IP**: Free-running counter that starts when enabled by the PS and stops when a key press occurs. The timer value is read back by the PS to calculate reaction time.  

- **Data Flow Summary**  
  1. PS → Random Number → OLED Controller (via AXI) → Displayed on OLED.  
  2. PL (Keypad IP) detects key press → Raises interrupt → PS ISR triggered.  
  3. PS reads timer value from Timer IP, clears it, and compares key input.  
  4. PS → OLED Controller → Displays `"TIME: xxx ms"` or `"Wrong Number!!"`.  
  5. System resets to Idle when `<A>` is pressed again.  

This cooperative structure demonstrates the efficiency of **splitting time-critical tasks (key scanning, timing, SPI control) into hardware**, while the **game logic and decision-making remain in software**.

---

## 🖼️ OLED SPI Notes

- **Initialization**: Contrast, orientation, addressing mode setup  
- **Font Rendering**: ASCII → ROM lookup → 2D pixel → SPI transfer (8-bit chunks)  
- **Control Signals**: CS/DC toggling for command vs data mode  
- **Timing**: SCLK/CS/DC waveforms aligned to OLED spec

---

## 🧪 Verification

- **Simulation**: Verified SPI transactions and timer ticks in Vivado xsim  
- **On-board**: UART logs, OLED display rendering, keypad debounce tested

---

## 🎥 Demo

- Inline MP4 (may not autoplay on GitHub):  
  <video src="docs/demo.mp4" controls width="640"></video>

- Or as a direct file link: [📹 docs/demo.mp4](docs/demo.mp4)

---

## 📖 References

- Digilent — **[Pmod OLED Reference Manual](https://digilent.com/reference/pmod/pmodoled/reference-manual)**
