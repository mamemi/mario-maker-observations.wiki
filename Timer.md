### Basics

* Stored as seconds * 65536.
* Every frame, decreased by **1092**, or to 0 if it was less than 1092.
 * 65536 / 60 = 1092.26̅, so this counts ~0.0244% slower than it should, granting an extra .26̅ units every frame.  For this to add up to a full frame's worth of extra time, you need 1092 / .26̅ = 4095 frames, or 68.25 seconds.
* To compensate for this, when displaying clear time, the game divides by **65520** (60 * 1092), instead of 65536.

### Calculating clear time
This is all done in 32-bit float precision.

* First, the game calculates (total time - remaining time) / 65520.

* Then, the game subtracts from 0 to 0.016666668 (nearest 32-bit float to 1/60) from the resulting time, in multiples of about 0.000833.
 * It divides the last frame into 20 equal intervals (subframes) and calculates when Mario would have first touched the goal, assuming linear motion.
 * This calculation seems slightly off.
 * Pseudocode:
 ```python
 pos = mario_prev_pos
 step = (mario_pos - mario_prev_pos) / 20.
 i = 0
 while i < 20:
     pos += step
     if (pos touching goal):
         break
     i += 1
 time -= 0.016666668 * (1. - i / 20.)
 ```

Finally, the time is rounded **down** to 3 decimal points to be displayed.

### Example (10 second level)

initial timer value: 10 * 65536 = 655360

| frame | timer value | clear time calculation | max adjusted clear time | min. adjusted clear time |
| -- | -- | -- | -- | -- |
| 1 | 655360 - 1 * 1092 = **654268** | (1 * 1092) / 65520 = 0.0166.. | **0.016** | that - 0.0166.. = **0.000** |
| 16 | 655360 - 16 * 1092 = **637888** | (16 * 1092) / 65520 = 0.2666.. | **0.026** | 0.2666.. - 0.0166.. = **0.250** |
| 599 | 655360 - 600 * 1092 = **1252** | (599 * 1092) / 65520 = 9.9833.. | **9.983** | 9.9833. - 0.0166.. = **9.966** |
| 600 | 655360 - 600 * 1092 = **160** | (600 * 1092) / 65520 = 10 | **10.000** | 10.000 - 0.0166.. = **9.983** |
| 601 | 0 | 655360 / 65520 = 10.0024.. | **10.002** | 10.0024.. - 0.0166.. = **9.985** |
