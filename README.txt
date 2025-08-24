Project: Home Automation Using NodeMCU & Blynk

Author: PURVA BHATI

🔧 Components:

NodeMCU ESP8266

4x Push Buttons

4x Relays (or LEDs as relay simulation)

Blynk App (Virtual Pins V1–V4)

Breadboard and Jumper wires

📖 Description:

This project allows users to control home appliances via both physical buttons and mobile app using the Blynk IoT platform. The relays (or LEDs) turn ON/OFF based on button press or remote Blynk switch control.

💡 Features:

Manual toggle of appliances using push buttons

Remote control using Blynk mobile app (Wi-Fi dashboard)

LED status indicators for each channel

Sync between app and physical state

🔌 Circuit Summary:

Button1 → D1 (GPIO5)

Button2 → D2 (GPIO4)

Button3 → D5 (GPIO14)

Button4 → D6 (GPIO12)

Relay1/LED1 → D7 (GPIO13)

Relay2/LED2 → D8 (GPIO15)

Relay3/LED3 → D3 (GPIO0)

Relay4/LED4 → D4 (GPIO2)

🌐 Wi-Fi & Blynk Setup:

Blynk Template ID, Auth Token, and Project setup required

WiFi SSID: Wokwi-GUEST

Virtual Pins: V1 to V4 (linked to each relay)

📷 Simulation Platform:

Wokwi IoT Simulator — Blynk logic simulated, but real app control needs physical device