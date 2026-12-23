# reef-monitor

A low-cost alarm system for my home reef tank (~160 L), built with an ESP32, ESPHome and Bark (iPhone notifications).
It only sends alarms. It does not control any equipment.

## Why I am building it
I’m a boarding student, so I’m only home on weekends. Accidents can happen while I’m away: in Week 11 (Nov 2026), the auto top-off was left unplugged while I was gone, and the live rock was exposed before anyone noticed. They can also happen while I’m there: in Week 14 (Nov 2026), I spilled water on a power strip and cut the power to the whole house. In Week 18 (Dec 2026), the auto top-off broke. Other hobbyists have lost their tanks to things like heater malfunctions. I want to build a system that helps me keep an eye on the tank when I’m not home and avoid this kind of thing.

My family doesn’t really understand reef tanks, so I need sensors that monitor critical factors like water level and temperature and alert me when something goes wrong, so I can prevent a tank crash or other losses. I’d like to add salinity later. I found very few reef tank alarm systems for sale online, and they were often expensive. If this works, I’d also like to share the method so others can benefit.

Tank log: https://github.com/levinzuostu-sketch/reef-propagation-log

## Status
- 2026-12-23: parts arrived, bench checks started. The first ESP32 is flashed and on Wi-Fi. No sensors are connected yet.

## Files
- `baseline.md` - tank facts and measurements taken before any sensor was installed
- `alarm-rules.md` - when each alarm should fire
- `log.md` - work log, including failures
- `bom.md` - what I bought and what it cost
- `wiring/` - photos of the tank setup and, later, the wiring
- `esphome/` - configuration files, without passwords

## How AI was used
AI (Claude) assisted with planning and English drafting. The hands-on work, measurements and data are my own.

## Known limits
- Nothing here has been validated yet.
