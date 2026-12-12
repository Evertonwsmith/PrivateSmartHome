# PrivateSmartHome
Custom MQTT Broker running in local Docker container

Initial design will be proof of concept for a standalone system I intend to create, allowing users to host their own MQTT broker instead of relying on separate cloud services and multiple apps.


# High Overview

Docker Host
 - Eclipse Mosquitto (MQTTS 8883) + Auth
 - Custom Python Engine (Rules and Power/Bandwidth)
 - Web Dashboard (NGinx/UI)
 - Device Bridges (Hue, Wyze..)
 - Logging

Devices
 - Custom (ESP32/Sensors)
 - Commercial Devices (Bulbs/Plugs)
 - Storage (Phones/HDD)


# Overview Description (AI generated)
Mosquitto Broker & Security Layer: Routes all MQTT topics while enforcing allow_anonymous false, per-client credentials/certificates, encrypted transport (TLS/MQTTS on port 8883 and WebSockets over TLS on port 9001), and topic ACLs so devices only access their own namespaces.

Custom Python Automation & Estimation Engine: Subscribes to device state/status topics (and LWT/heartbeat liveness) in real time. Alongside automation rules, it maintains a device state catalog to compute estimated current power draw (W), estimated internet vs. LAN bandwidth impact, and rolling energy/data totals from active states and profiles.

Custom Web Dashboard: Served via Docker/Nginx and connected via WebSockets/API so you can monitor device states, trigger controls, and inspect live estimated power and internet bandwidth usage from a browser.

Bridges & Connected Devices:

  Custom Hardware (ESP32, ESP8266, Arduino, Raspberry Pi): Publishes sensor readings/telemetry and subscribes to command topics (.../set) for relays, pumps, buzzers, or displays.

  Commercial Devices via Bridges: Services like hue2mqtt and docker-wyze-bridge translate commercial APIs/streams into MQTT topics and local feeds.

  Spare Phone(s): Can serve as an offline/local storage or camera/recorder node via USB-OTG serial, Bluetooth, or local Wi-Fi/hotspot—ideally with pass-through charging if left running continuously.
