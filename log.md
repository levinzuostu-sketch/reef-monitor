# Work log

Newest entry at the top. Write down failures too. `[__]` = still to fill in.

## 2026-12-24
**Goal:** install the thermostat plug and the backup air pump on the tank.

**What I did:** [__]

**What happened (numbers):** see "Temperatures before any sensor" in baseline.md. Display [__] C, sump [__] C, plug [__] C, room [__] C. 30 minutes after installing: [__] C.

**Problems:** [__]

**Next:** [__]

## 2026-12-23
**Goal:** check all the new parts before anything goes on the tank, and set up this repository.

**What I did:**
- Checked the breaker box: the test button cuts the power to the tank.
- Tested the thermostat plug with a lamp, not the heater.
- Tested the backup air pump by cutting its power.
- Tested Bark alerts on my iPhone in silent mode with Do Not Disturb on.
- Installed a new auto top-off. The old one broke on 2026-12-21 and I topped up by hand until today. Checked the new one after installing it and found no problem.
- Drew a line on the top-off reservoir to measure evaporation. It was too early: the new top-off was still settling, so I will redraw it.
- Created this repository.
- Installed ESPHome (2026.11.2) and flashed the first ESP32 over USB.

**What happened (numbers):**
- After power came back, the return pump, wavemaker and heater all restarted by themselves.
- The thermostat plug turned the lamp back on by itself after I unplugged it and plugged it in again. This matters because the heater must restart after a power cut.
- The air pump started almost at once. Its stated run time is 90 h, which I have not tested.
- Bark rang loudly even in silent mode.
- ESP32: the first build and flash took about 10 minutes. It connected to my home Wi-Fi at 20:58 with a signal of -61 dB.
- ESP32 web page opens in the browser: [yes / no]
- Runs from a phone charger without the Mac: [yes / no]
- Wireless update: [yes / no]

**Problems:**
- ESP32 setup: my exact board is not in the ESPHome list, so I used "Generic ESP32 Board". ESPHome also warned that my Mac had only 12.3 GB of free disk space. The build still finished.
- The power strip and adapters next to the tank are crowded and the cables hang down to the floor. I will sort this out before adding the thermostat plug.
- The auto top-off has now failed me twice: left unplugged in week 11, broken in week 18. My first plan treated this as a low risk.
- The sump level is off after two days of topping up by hand, so I will mark the normal and pump-off levels in a few days.
- I forgot to bring the thermostat plug, so it is not on the tank yet.
- I did not write down the Bark delays or the plug readings during the tests. Next time I will write numbers down as I go.

**Decision:** add a low-level float switch in the sump, because the top-off has failed twice. Plan: buy two float switches instead of one.

**Next:** tidy the power strip, install the plug and the air pump on the tank, then compare the display tank and sump temperatures.
