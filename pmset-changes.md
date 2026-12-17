# pmset changes for battery drain (2026-12-17)

## Why
Mac lost ~3.6%/h while asleep (87% -> 72% from 2:53 AM to 7:06 AM). Healthy is well under 1%/h.
Dark wakes were only 0.3% of that time, and no process was holding the Mac awake.
Battery: 747 cycles, 81% max capacity (3605 / 4563 mAh).

## Commands to run (mark each when done)

- [x] `sudo pmset -b powernap 0`
  - Stops Power Nap background wakes on battery.
- [x] `sudo pmset -b tcpkeepalive 0`
  - Stops network wakes while asleep on battery.
  - Downside: Find My, iMessage and FaceTime notifications won't arrive until the lid opens.
- [x] `sudo pmset -a hibernatemode 25`
  - Writes RAM to disk and powers it off during sleep (all power modes).
  - Downside: wake takes a few seconds longer.
  - Use `-b` instead of `-a` to make it battery-only.

## Verify
```
pmset -g custom
```
Expect on Battery Power: `powernap 0`, `tcpkeepalive 0`, `hibernatemode 25`.

## Undo (restore previous values)
```
sudo pmset -b powernap 1
sudo pmset -b tcpkeepalive 1
sudo pmset -a hibernatemode 3
```

## Previous values (before changes)
| Setting | Battery | AC |
|---|---|---|
| powernap | 1 | 1 |
| tcpkeepalive | 1 | 1 |
| hibernatemode | 3 | 3 |

## Re-test
Note battery % before closing the lid for a few hours, then compare.
Baseline before changes: ~3.6%/h asleep.

Date applied: 2026-12-17 (verified with pmset -g custom)
Result after: (pending - test the night of 2026-12-17 to 2026-12-18: charge, unplug, sleep)
