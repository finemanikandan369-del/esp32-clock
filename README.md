# ESP32 Worker Table Clock

A pixel-art table clock for ESP32 and a 1.8" ST7735 TFT. When the minute changes, four tiny workers pick up a ladder, remove the old digit segments and fit new ones. Then they go back to rest under a tree.

![All screens](all_screens_9x16.gif)

## Features
- Four animated workers change the time
- Weather-based scenes: sunny, hot, cloudy, rain, snow and night
- Temperature and humidity from Open-Meteo (no API key)
- Scrolling news headlines from an RSS feed
- Alarm with stop and 5-minute snooze, saved across power cuts
- Wi-Fi signal icon, with a red cross when disconnected
- Screen tour that shows all scenes
- Runs from a default time when there is no Wi-Fi

## Hardware
- ESP32 DevKit
- 1.8" ST7735 TFT, 128x160
- 2 push buttons
- Active buzzer

## Wiring

| Part | Part pin | ESP32 |
|---|---|---|
| TFT | VCC, LED | 3V3 |
| TFT | GND | GND |
| TFT | CS | GPIO 5 |
| TFT | DC / A0 | GPIO 2 |
| TFT | RESET | GPIO 4 |
| TFT | SDA / MOSI | GPIO 23 |
| TFT | SCK | GPIO 18 |
| SW1 | other leg to GND | GPIO 14 |
| SW2 | other leg to GND | GPIO 27 |
| Buzzer | + (- to GND) | GPIO 26 |

Add a series resistor on the LED pin if your TFT module has none. Use a transistor if the buzzer draws more than about 20 mA.

![Wiring](clock_wiring.png)

## Setup
1. Install the ESP32 board package in Arduino IDE.
2. Install the **Adafruit GFX** and **Adafruit ST7735** libraries.
3. Keep `table_clock.ino` and `sprites.h` in a folder named `table_clock`.
4. Set `WIFI_SSID`, `WIFI_PASS`, `LATITUDE` and `LONGITUDE`.
5. Select your board and upload.

The time zone is set to IST (UTC+5:30).

## Controls

| Button | Action |
|---|---|
| SW1 short press | Show temperature, humidity, alarm and IP address |
| SW2 hold 2 s | Set alarm (SW1 changes, SW2 next / save) |
| Both hold 2 s | Screen tour |
| While ringing | SW1 stops, SW2 snoozes |

## Notes
- Do not commit your real Wi-Fi name or password.
- Without Wi-Fi the clock starts from the upload time and returns to it after a reset. You can type `10:45` in the Serial Monitor (115200 baud) to set it.
- The news connection does not verify the server certificate.
- News headlines are shown in English characters only.
