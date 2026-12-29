# AA577 adaptive refresh on Giulia and Giuliac

Build the display module and display overlay together. The standard 60, 90
and 120 Hz modes support panel self-refresh. Android continues scheduling
frames at the selected mode. The separate Oplus adaptive timing used by
OSync keeps its own policy.

OnePlus Parts controls the primary panel through `/sys/kernel/oplus_display/ltpo_mode`.
The driver starts at 0 (full timing). Mode 1 uses the brightness table below.
Mode 2 requests a 1 Hz idle floor at any nonzero brightness, which may cause
low-light flicker. Active limits still apply. The encoder reads the mode on the
next frame or idle entry. Disabling LTPO also clears the brightness override.

The optional panel property `oplus,adfr-sa-brightness-thresholds` contains
three ascending backlight levels at which the minimum becomes 30, 10 and
1 Hz. Without this property the driver waits for userspace votes. A DRM
SA vote or a write to `min_fps` takes precedence until the next panel enable
or timing reset.

The thresholds use the AA577 screenBrightnessMap at 20, 50 and 90 nits.
Recalculate with `ceil(1 + 4093 * value)` if calibration changes.

| Backlight | Active minimum | Idle minimum |
| --- | --- | --- |
| 1–673 | Current timing | Current timing |
| 674–1009 | Current timing | 30 Hz |
| 1010–1324 | Current timing | 10 Hz |
| 1325–4094 | Current timing | 1 Hz |

With LTPO enabled, the primary encoder uses its existing 192 ms early
wakeup timeout for normal frames and touch. Input work restores the active
floor once clocks are on. Kickoff also restores it for non-touch updates.
Doze keeps its own short timeout.

## Always-on display

The brightness table applies to normal display operation. With LTPO enabled,
the primary AA577 also requests its dedicated ultra-low-power AOD command
on doze entry. This works without a vendor AOD layer vote. Fingerprint
activity blocks automatic entry. Explicit ultra-low-power AOD writes take
precedence until reboot. The existing AOD exit sequence restores normal
operation before leaving doze.

Check the driver trace `oplus_ofp_ultra_low_power_aod_state` at doze entry,
fingerprint unlock and wake. Verify cadence independently with both overlays
off. Open `/dev/aa577_te` before doze and keep the descriptor open through
wake. Each 256-byte read returns the latest 32 rising-edge timestamps in
monotonic nanoseconds, newest first. Look for multiple consecutive intervals
near one second during steady doze. A command acknowledgement alone cannot
confirm 1 Hz.

The monitor uses a non-interactive display overlay. Each changed number
submits a no-vote transaction so SurfaceFlinger can stay idle. A new buffer
can still briefly refresh the panel. The reader filters these bursts and
keeps the same window and descriptor through keyguard and doze. There is
no wake lock. Sampling pauses while the CPU is suspended.

## Device checks

1. Confirm the active panel is AA577. Disable the refresh rate overlay and
   automatic brightness during the test. Use a static screen without a clock
   or other periodic updates. Repeat at each available display timing.
2. Check the current backlight and requested minimum from a privileged shell.
   Avoid writing the minimum while testing automatic selection.

   ```sh
   cat /sys/class/backlight/panel0-backlight/brightness
   cat /sys/kernel/oplus_display/min_fps
   ```

3. With both switches off, confirm the minimum follows the selected timing.
   Enable LTPO alone. Check both sides of each threshold and let the panel idle for several
   seconds. When ADFR tracing is enabled, compare the requested floor
   (`oplus_adfr_sa_min_fps`) with the command (`oplus_adfr_min_fps_cmd`)
   at entry and exit (`oplus_adfr_idle_mode`). Use panel TE measurements
   to confirm scan cadence. The Android mode, requested minimum and driver
   command alone cannot establish the physical refresh rate.
4. Enable Ignore brightness limits and repeat at low brightness. Verify the
   idle minimum is 1 Hz. Reboot and check that the mode is restored. Turn
   LTPO off, verify both switches are off and repeat after another reboot.
5. Scroll after idle, switch timings, toggle PWM modes, enter and leave AOD,
   and unlock with the fingerprint sensor. Check for low-light flicker,
   missed first frames, brightness jumps and DSI errors. Compare idle power
   and time to first frame against the same brightness and mode on stock.
