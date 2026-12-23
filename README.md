# reef-monitor

A low-cost alarm system for my home reef tank (~160 L), built with an ESP32, ESPHome and Bark (iPhone notifications).
It only sends alarms. It does not control any equipment.

## Why I am building it
I’m a boarding student, so I’m only home on weekend. When I’m away, accidents may happen: in Week 11 (Nov 2026), the auto top-off was left unplugged while I was gone, and the live rock was exposed before anyone noticed. In Week 14 (Nov 2026), water spilled onto a power strip and cut power to the whole house. In reality, there are countless cases of tank crashes caused by things like heater malfunctions. I want to build a system that helps me keep an eye on the tank when I’m not home and avoid this kind of things. My family doesn’t really understand reef tanks, so I need to build sensors that monitor critical factors like water level, temperature, and salinity and alert me when something goes wrong—so I can prevent a tank crash or any loss. There are very few reef-tank alarm systems online for sell, and they’re often expensive. If this works, I’d also like to share the method so others can benefit.

Tank log: https://github.com/levinzuostu-sketch/reef-propagation-log

## Status
- 2026-12-23: parts arrived, bench checks started. No sensors running yet.

## Files
- `baseline.md` - tank facts and measurements taken before any sensor was installed
- `alarm-rules.md` - when each alarm should fire
- `log.md` - work log, including failures
- `bom.md` - what I bought and what it cost

## Known limits
- Nothing here has been validated yet.
