# Room Temperature & Humidity Monitor — Arduino IoT Project

An embedded systems mini-project for the **Selected Topics in AI** course at Misr International University. Designed first in **Wokwi simulation**, then implemented on **real Arduino UNO hardware**, the project reads ambient temperature and humidity from a DHT sensor and displays the values on a 16×2 I²C LCD.

The dual-track approach (simulation → hardware) demonstrates the workflow used in real embedded development: prototype the circuit and code in simulation, then deploy on physical hardware with the appropriate sensor.

## What It Does

- Reads **temperature** (°C) and **humidity** (%) every 2 seconds
- Displays readings on a 16×2 I²C LCD (one line for each)
- Prints readings to the Serial Monitor for debugging
- Detects sensor failure (`NaN` reading) and shows a "Sensor Error / Check wiring" message
- Boot sequence: shows "Room Monitor / Starting…" before entering the main loop

## Hardware vs Simulation — Why Two Versions?

| | Simulation | Hardware |
|---|---|---|
| Platform | Wokwi (in-browser) | Real Arduino UNO |
| Sensor | DHT22 (Wokwi's standard model) | DHT11 (physical sensor used) |
| Wiring | Defined in `diagram.json` | Built on a real breadboard |
| Purpose | Validate logic + wiring before buying parts | Run on real hardware |

Both versions share the same control flow — only the `DHTTYPE` macro and a couple of pin behaviors differ.

## Components (Hardware Build)

- Arduino UNO
- DHT11 temperature/humidity sensor
- 16×2 LCD with I²C backpack (address `0x27`)
- 10kΩ pull-up resistor (DHT data line)
- Breadboard + jumper wires

## Wiring (high-level)

- DHT data → Arduino pin **D2** (with 10kΩ pull-up to VCC)
- LCD I²C → SDA on **A4**, SCL on **A5**
- DHT and LCD share 5V / GND rails on the breadboard

The full wiring is encoded in `wokwi_simulation/diagram.json` and matches the physical hardware build.

## Files

```
room-temperature-humidity-monitor/
├── wokwi_simulation/
│   ├── sketch.ino           # DHT22 sim version
│   ├── diagram.json         # Wokwi wiring definition
│   └── libraries.txt        # Required Arduino libraries
├── hardware/
│   ├── room_monitor_hardware.ino   # DHT11 hardware version
│   └── libraries.txt
└── presentation/
    └── Room_Temperature_Humidity_Project.pptx
```

## Required Libraries

- `DHT sensor library` (Adafruit)
- `Adafruit Unified Sensor`
- `LiquidCrystal I2C`

## How to Run — Simulation

1. Open [Wokwi](https://wokwi.com/projects/new/arduino-uno)
2. Paste the contents of `wokwi_simulation/sketch.ino` into the editor
3. Replace `diagram.json` with the one in this repo
4. Click **Start Simulation** — the LCD will show temperature and humidity, configurable from the DHT22 component panel

## How to Run — Hardware

1. Wire the components per the wiring section above
2. Install the libraries in Arduino IDE (Sketch → Include Library → Manage Libraries)
3. Open `hardware/room_monitor_hardware.ino`
4. Select **Arduino UNO** board and the correct COM port
5. Upload — LCD will display live readings from the DHT11 sensor

## Skills Demonstrated

- Embedded C/C++ programming on Arduino
- I²C bus communication (LCD)
- Sensor interfacing (DHT11 / DHT22 single-wire protocol)
- Simulation-first hardware design workflow
- Defensive coding (sensor-failure handling)

## Project Type

Academic project — *Selected Topics in AI* course at Misr International University.

## License

MIT — academic use.
