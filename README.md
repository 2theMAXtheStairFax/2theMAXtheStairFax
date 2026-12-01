### Hi, I'm Don (2theMAX) 👋

I build LoRa mesh radios, FPV aircraft and high-altitude weather payloads, and make YouTube videos and VRChat avatars. More at [spacefightermedia.com](https://www.spacefightermedia.com).

---

## 📡 Mesh Radio

**[Super-Mesh-Stack](https://github.com/2theMAXtheStairFax/Super-Mesh-Stack)**: a complete [MeshCore](https://meshcore.co.uk/) node for the Raspberry Pi and Heltec T114. It includes a weather bot, coverage logging, a field screen with joystick, a phone-friendly web UI, and a [browser-based configurator](https://2themaxthestairfax.github.io/Super-Mesh-Stack/).

### MeshCore firmware work

These live as branches on my [MeshCore fork](https://github.com/2theMAXtheStairFax/MeshCore).

| Project | Hardware | What it does |
|---|---|---|
| [Aerial repeater link](https://github.com/2theMAXtheStairFax/MeshCore/tree/heltec-v4-mavlink-gps) | Heltec V4 | MAVLink GPS location provider, so a repeater on an aircraft reports its position from the flight controller's GPS |
| [u-blox M10 GPS](https://github.com/2theMAXtheStairFax/MeshCore/tree/heltec-t114-p1-gps) | Heltec T114 rev2 | Wires the GPS to the P1 header and runs GPS, Galileo, BeiDou, GLONASS and QZSS at the same time on the M10 |
| [XIAO MG24 + LR2021](https://github.com/2theMAXtheStairFax/MeshCore/tree/xiao-mg24-lr2021) | Seeed Studio XIAO MG24 Sense | MeshCore port to the Silicon Labs MG24: repeater and companion firmware (BLE and USB), with a NiceRF LR2021 module on a Modular Mesh Maker carrier (sub-GHz) |

## 🎈 Weather & High Altitude

- **[Remote-SBC-Weather-Station](https://github.com/2theMAXtheStairFax/Remote-SBC-Weather-Station)**: a DIY remote weather station on a Raspberry Pi with a Pimoroni Weather HAT.
- **[Sky Cob](https://github.com/2theMAXtheStairFax/cobject)**: UWOSLAB's recoverable weather balloon payload. A SpeedyBee F405 Wing runs INAV in a 3D-printed shell, monitored over ELRS.
- **[sky-cob-configurator](https://github.com/2theMAXtheStairFax/sky-cob-configurator)**: an INAV Configurator fork for setting up Sky Cob payloads.

## ✈️ Flight & FPV

- **[inav](https://github.com/2theMAXtheStairFax/inav)**: an INAV fork that adds Betaflight's up/down zenith indicators.
- **[FlyDrones](https://github.com/2theMAXtheStairFax/FlyDrones)**: tests of INAV, Betaflight and ArduPilot connections on real aircraft.

## 🔧 Other Builds

- **[open-smart-scope](https://github.com/2theMAXtheStairFax/open-smart-scope)**: a DIY digital scope for an airsoft FN F2000. A Pi Zero 2W drives a round LCD and overlays live LIDAR range.
- **[FluidNC](https://github.com/2theMAXtheStairFax/FluidNC)**: a FluidNC fork for ESP32s with extra GPIO, built for Texas Instruments DLP EVM boards.
