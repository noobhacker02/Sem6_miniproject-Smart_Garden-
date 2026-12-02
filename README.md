# Smart Garden

An IoT mini project for a plant environment monitoring system. Third-year Computer Engineering (TE COMP) mini project built around an ESP8266 and the Blynk mobile app.

> **Abstract:** This smart garden project is a plant environment monitoring system that monitors soil moisture level, air temperature, humidity, and water level. Then, depending on the conditions, the system allows users to deliver what is needed remotely through a mobile app.

## What the code in this repo does

`Main.cpp` is an Arduino-style sketch for an ESP8266 board (NodeMCU-style pin names `D3`, `D5`) using the Blynk library. It covers the water and pump part of the project:

- Connects to Wi-Fi and to Blynk with `Blynk.begin(auth, ssid, pass)` and calls `Blynk.run()` in the loop.
- Reads a digital input on `D5` (water sensor) and prints the value on the serial monitor at 9600 baud.
- When `D5` goes HIGH, it drives `D3` LOW (pump/relay on), prints "Pump Started, Water Flowing" and sends the same message as a Blynk notification once.
- While `D5` stays HIGH it only prints "Pump Stopped, Water Not Flowing" to the serial monitor.
- When `D5` is LOW it sets `D3` HIGH (pump/relay off) and resets the state.

The sensing of soil moisture, air temperature and humidity described in the abstract is not implemented in this sketch.

## Tech stack

- C++ (Arduino framework) on ESP8266
- Libraries: `ESP8266WiFi`, `BlynkSimpleEsp8266` (legacy Blynk, which uses `Blynk.notify`)
- Blynk mobile app

## Project structure

| File | Purpose |
|---|---|
| `Main.cpp` | ESP8266 sketch: Wi-Fi + Blynk connection, water input on `D5`, pump output on `D3` |

## Setup

1. Install the Arduino IDE with ESP8266 board support, and the Blynk library.
2. Create a Blynk project and get its auth token.
3. Open `Main.cpp` in the Arduino IDE (paste it into a sketch). Replace the three placeholder lines with your own values, using straight double quotes (the file currently has typographic quotes, which will not compile):
   ```cpp
   char auth[] = "YOUR_BLYNK_AUTH_TOKEN";
   char ssid[] = "YOUR_WIFI_SSID";
   char pass[] = "YOUR_WIFI_PASSWORD";
   ```
   Do not commit real credentials. The same applies to the string literals inside the `Serial.println` and `Blynk.notify` calls, which also use typographic quotes.
4. Wire the water sensor to `D5` and the pump relay to `D3`, select your ESP8266 board and port, and upload.
5. Open the serial monitor at 9600 baud to watch the output.

## Project members

1. SHAIKH MOHAMMAD TALHA MOHAMMAD SALIM [ Team Leader ]
2. NAGAWELLY ROHIT RATANKUMAR
3. MOMIN AVESH ANSARSAB
4. SAYYED ADNAN MOBIN

## Project guide

1. PROF. MOHD ASHFAQUE SHAIKH [ Primary Guide ]

## Subject details

- Class: TE (COMP) Div A - 2022-2023
- Subject: Mini Project Lab: 2B (mP2B)
- Project type: Mini Project

## References

1. IoT Design: resources and information on designing IoT solutions, including articles, tutorials and product reviews. It covers sensors, connectivity, security and cloud services.
2. IoT For All: news, articles, podcasts and webinars on IoT topics such as smart homes, industrial IoT, healthcare and agriculture.
3. IoT World Today: news, analysis and insights on the IoT industry, including trends, technologies and case studies across automotive, manufacturing, energy and retail.
