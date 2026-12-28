# Lab 9 test records

I used the phone portal to configure the ESP32 and checked each connection in Serial Monitor.

## Recordings

- [First connection, 13 seconds](first-network-demo.mp4) shows the ESP32 joining the first network and receiving an IP address.
- [Settings reset, 22 seconds](reset-settings-demo.mp4) shows the ESP32 clearing saved settings, restarting and reopening the portal.

## Setup and results

| Step | Evidence | Observation |
| --- | --- | --- |
| Connect the board | [ESP32 setup](esp32-usb-setup.jpg) | The ESP32 draws power over USB. No external modules are attached. |
| Install the library | [Search](library-search.png) · [Installation](library-installed.png) | Arduino IDE shows WiFiManager 2.0.17 by tzapu. |
| Open the portal | [Serial output](portal-startup.png) · [Phone Wi-Fi list](phone-setup-network.jpg) · [Portal home](phone-portal-home.jpg) | The ESP32 starts a setup network and serves the portal at `192.168.4.1`. |
| Join the first network | [Serial output](network-hidden.png) | Signal strength measured −69 dBm. |
| Clear settings | [Reset log](settings-reset.png) | Serial Monitor shows `SETTINGS ERASED` before the board restarts. |
| Join the second network | [Phone form](phone-second-network.jpg) · [Serial output](network-pldt.png) | Signal strength measured −64 dBm. |

Both networks assigned the same local IP address. I verified the switch by comparing the network names in Serial Monitor.
