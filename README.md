# IoT-Based Smart Surveillance System

## Project Overview
An IoT-based surveillance project using the ESP32-CAM module and Telegram Bot integration. The system allows users to remotely capture photographs and control the camera flash through Telegram commands.

## Technologies Used
- ESP32-CAM (AI Thinker)
- Arduino IDE
- Embedded C++
- Wi-Fi
- Telegram Bot API

## Features
- Camera initialization using ESP32-CAM.
- Wi-Fi connectivity.
- Remote photo capture using the Telegram `/photo` command.
- Flash LED control using the `/flash` command.
- Sends captured images directly to Telegram.
- Restricts bot interactions to an authorized chat ID.

## Hardware Components
- ESP32-CAM module
- USB-to-TTL programmer
- Power supply
- Wi-Fi connection

## Telegram Commands

| Command | Function |
|---|---|
| `/start` | Displays available commands |
| `/photo` | Captures and sends a photograph |
| `/flash` | Toggles the flash LED |

## Libraries Used
- WiFi
- WiFiClientSecure
- esp_camera
- UniversalTelegramBot
- ArduinoJson

## How It Works
1. The ESP32-CAM initializes its camera.
2. It connects to the configured Wi-Fi network.
3. The Telegram bot checks for incoming commands.
4. When `/photo` is received, the camera captures an image and sends it to Telegram.
5. When `/flash` is received, the flash LED changes its state.

## Security Note
Wi-Fi credentials, Telegram bot tokens and chat IDs should be kept private. Never upload actual credentials to a public repository.

## Author
Ramya Dharshini S
