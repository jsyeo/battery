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

## Result (tested night of 2026-12-17 to 2026-12-18)
Verified with `pmset -g custom` on 2026-12-18: all three settings still applied.

| Sleep | Start | End | Drain |
|---|---|---|---|
| Overnight (lid closed) | 01:55, 80% | 09:56, 80% | ~0%/h over ~8h |
| Morning (lid closed) | 10:03, 79% | 11:31, 79% | ~0%/h over ~1.5h |

Baseline was ~3.6%/h, so the fix worked. Every sleep logged `TCPKeepAlive=disabled`, and every wake was "from Hibernate".
The steep drops in the Battery chart were while awake (e.g. down to 1% at 23:28 on Dec 17), not sleep drain.

## Why wake takes ~2.3 s
| | Wake type | WakeTime |
|---|---|---|
| Before (mode 3) | Deep Idle | ~0.19 s |
| After (mode 25) | Hibernate | 2.2-2.9 s (2.32 s overnight) |

- Mode 25 powers RAM off, so wake must read the saved memory image from SSD (`/var/vm/sleepimage`, 2 GB) back into 16 GB RAM. Mode 3 kept RAM powered, so wake was near-instant.
- The ~2.1 s extra is the inherent cost of this trade-off. It is not a fault.
- To get fast wake back, revert `hibernatemode` to 3 (see Undo). Expect some drain to return.
- Untested middle option: keep mode 3 for short sleeps with a lower `standbydelaylow`/`standbydelayhigh`, so it only hibernates after a long sleep.

## Next steps: fix the long wake time (goal: keep ~0%/h drain, get wake back near 0.2 s)
Status: not started. Decide with the data below, then try one change at a time.

Known so far:
- Wake time: 0.19 s with mode 3 (Deep Idle) vs 2.2-2.9 s with mode 25 (Hibernate).
- Under mode 3 the drain was 3.6%/h. Under mode 25 it is ~0%/h.
- Old `HibernateStats` log lines (mode 3) show `standbydelaylow=0 standbydelayhigh=0`. The stock values are 0, so it is unclear if the standby delays are honored on this M2 MacBook Air. Check this first.

Steps:
1. [ ] Read `man pmset` for `standbydelaylow`, `standbydelayhigh` and `highstandbythreshold`, and note whether they apply to Apple silicon.
2. [ ] Try mode 3 plus a short standby delay, battery only:
   ```
   sudo pmset -b hibernatemode 3
   sudo pmset -b standbydelaylow 600
   sudo pmset -b standbydelayhigh 600
   sudo pmset -b highstandbythreshold 100
   pmset -g custom
   ```
   Idea: short sleeps wake fast (RAM kept), and sleeps longer than 10 min drop into hibernate, so overnight drain stays low.
3. [ ] Test over two sleeps:
   - Short (about 5 min): check `WakeTime` is about 0.2 s.
   - Long (overnight): compare battery % before and after against 0%/h, and check the log shows hibernate.
   ```
   pmset -g log | grep -E "Sleep  |Wake  |WakeTime" | tail
   ```
4. [ ] If the standby delay is ignored or drain returns, go back to mode 25:
   ```
   sudo pmset -b hibernatemode 25
   ```
   The 2.3 s wake is then the accepted cost.
5. [ ] Optional: make mode 25 battery-only with `-b`, so AC wake stays fast (AC has `hibernatemode 25` now from `-a`):
   ```
   sudo pmset -c hibernatemode 3
   ```
6. [ ] Record the results and the final settings in this file.

Rollback to the original settings is in the Undo section above.

## Test 2: mode 3 on both battery and AC (planned 2026-12-18 night)
Goal: find out if the 3.6%/h drain returns once `hibernatemode` is back to 3, with `powernap 0` and `tcpkeepalive 0` kept on battery.

Change (run this yourself, it needs a password):
```
sudo pmset -a hibernatemode 3
pmset -g custom
```
Expect `hibernatemode 3` on both Battery Power and AC Power, with `powernap 0` and `tcpkeepalive 0` on battery.

Test:
1. [ ] Charge to about 80% and note the exact battery % and the time.
2. [ ] Unplug the charger, close the lid, and leave it for at least 6-8 hours. Do not wake it in between.
3. [ ] On waking, note the battery % and time right away, before plugging in.
4. [ ] Pull the numbers from the log:
   ```
   pmset -g log | grep -E "Sleep  |Wake  |DarkWake|WakeTime" | tail -30
   ```

What to compare:
| | Mode 25 (Test 1) | Mode 3 (Test 2) |
|---|---|---|
| Drain asleep | ~0%/h | (fill in) |
| Wake time | 2.2-2.9 s | (fill in) |
| Wake type | Hibernate | (fill in) |

Decision:
- Drain near 0%/h: keep mode 3 and the fast wake. Done.
- Drain around 3%/h: mode 25 was the real fix. Go back with `sudo pmset -a hibernatemode 25`, then try the standby-delay compromise in "Next steps" (steps 2-4).
- In between (1-2%/h): your call. Check the log for dark wakes and what caused them.

Results: (pending)
