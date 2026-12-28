# ESP32 Wi-Fi Manager

**BCA188 · Lab 9 · Rhea Leen P. Castor**

I configured an ESP32 to switch between two 2.4 GHz networks without editing or uploading the sketch again. A phone opens the setup portal, and a three-second press of the BOOT button clears the saved network.

[Sketch](wifi_manager/wifi_manager.ino) · [First connection, 13 s](documentation/first-network-demo.mp4) · [Reset and reopen portal, 22 s](documentation/reset-settings-demo.mp4) · [Photo and test records](documentation/)

## What I tested

| Check | Observed result |
| --- | --- |
| [First connection](documentation/network-hidden.png) | The board joined the first network at −69 dBm. |
| [Reset](documentation/settings-reset.png) | Serial Monitor printed `SETTINGS ERASED`. The board restarted and reopened the portal. |
| [Second connection](documentation/network-pldt.png) | The same sketch joined the second network at −64 dBm. |

Both networks assigned the same local IP address. I checked the network name in Serial Monitor to confirm the switch. The signal readings describe these two connections only.

## Reproduce the test

1. Connect an ESP32 over USB. In Arduino IDE, install ESP32 board support and WiFiManager by tzapu, version 2.0.17.
2. Upload the sketch and open Serial Monitor at 115200 baud. On the phone, join the setup network shown in the serial output.
3. Open `192.168.4.1` and select the first network. WiFiManager saves the settings in flash. The board restarts if setup takes longer than 180 seconds.
4. Hold BOOT (GPIO0) for three seconds and release. After the board restarts, open the portal and select the second network.
5. Compare the two network names in Serial Monitor.

![ESP32 connected by USB for the Wi-Fi setup test](documentation/esp32-usb-setup.jpg)
