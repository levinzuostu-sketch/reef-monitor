# Alarm rules

Planned values. None of them has been tested yet.
Change this table first, then the code, and note the reason in `log.md`.

| Alarm | Level | Condition | Must last | Clears when |
|---|---|---|---|---|
| Temp rising | warning | above 27.5 C | 10 min | below for 5 min |
| Temp HIGH | critical | above 28.5 C | 3 min | below for 5 min |
| Temp falling | warning | below 25.0 C | 10 min | above for 5 min |
| Temp LOW | critical | below 24.0 C | 3 min | above for 5 min |
| Probe fault | warning | no reading, or probes differ by more than 0.7 C | 10 min | back to normal |
| Sump HIGH | critical | float lifted or wire broken | 30 s | normal for 60 s |
| Leak | critical | sensor wet | 10 s | dry |
| Power off | critical | no mains or wire broken | 60 s | back for 30 s |
| Monitor offline | critical | no heartbeat for 15 min | - | heartbeat returns |

## Under consideration
- Sump LOW (top-off failed), because of the Week 11 event. Not decided yet.
