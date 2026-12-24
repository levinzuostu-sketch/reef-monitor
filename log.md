# Work log

## 2026-12-24
The heater display turned out to be wrong, and the first temperature probe works.

- Drew a line on the top-off reservoir to measure evaporation.
- Put the thermostat plug and the backup air pump on the tank. The plug turns on at 26 C and cuts off at 27.5 C.
- The plug and the heater did not agree: 24.1 C and 26.5 C. A kitchen thermometer read about 24 C, so the heater display is the wrong one. I turned the heater up and will check tomorrow if the water gets back to normal.
- The ESP32 also connects to the Wi-Fi at the tank.
- Wired the first probe to the ESP32 on a breadboard with a 4.7K resistor. One install failed, and I found a wire had come loose on the breadboard. After I fixed it, it worked. It reads every 10 seconds, and it went from 23.6 to 26.7 C when I held the tip.

## 2026-12-23
First day of building. I tested the new parts and got the first ESP32 online.

- Tested the thermostat plug with a lamp, and the backup air pump by cutting its power. Both worked.
- Tested Bark alerts on my iPhone in silent mode with Do Not Disturb on. It still rang.
- Installed a new auto top-off.
- Made this repository.
- Installed ESPHome (2026.11.2) and flashed the first ESP32 over USB. The first build took about 10 minutes. It joined my home Wi-Fi at 20:58 with a signal of -61 dB.
- The ESP32 page opens on my Mac and my phone. It also runs from a phone charger without the Mac.
- Added the Wi-Fi at the tank as a second network. Not tested there yet.
- Wireless update worked (build 21:13:39, signal about -50 dB), after I let ESPHome use the local network in the Mac settings.
- I'm adding a low-level float switch in the sump, because the auto top-off has failed twice.
