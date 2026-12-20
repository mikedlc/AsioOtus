# Asio Otus interlock checks

The [HAL interlocks](../sim.axis/ethercat-test.hal) stop LinuxCNC motion and
request spindle deceleration (control word 4). They are not a safety-rated
stop circuit. A broken RS485 link cannot deliver the stop command.

## Before powered operation

- Check the [H150 manual](./H150%20User%20Manual%20V2.3.pdf), printed page
  136 (PDF page 150). P50.04 defaults to 0.0 s (timeout detection disabled).
  Verify a nonzero timeout, the P50.05 error masking for the connected port,
  the actual stop response and restart inhibition on the installed drive.
  The HAL changes do not program the H150. Verify independent stopping
  protection, including for one-way link failures where commands still arrive.
- With motion and spindle power safely inhibited and Z mechanically supported,
  check the following on a test setup. Use simulated fault inputs rather than
  inducing faults on a moving machine. Confirm the independent physical E-stop
  and Z brake behavior before relying on powered tests.

## Expected results

1. At startup, `machine-permit` is false. With the external stop released and
   communication healthy, reset E-stop, then enable the machine separately.
2. Check each of `x-drive-fault`, `y-drive-fault`, `z-drive-fault` and
   `estop-ext` separately. Each should drop `machine-permit`, disable all three
   joint amplifier enables and select control word 4. A drive fault indication
   may disappear on disable; the stop must remain latched.
3. Monitor `vfd-comm-error`, `timedelay.0.elapsed` and `vfd-comm-trip`.
   Any nonzero RPM, power, control or speed error counter starts one shared
   timer, even with the spindle idle. All counters clearing before 1 s resets
   it. Continuous error for 1 s must produce the same latched stop as above.
   This is **after** MB2HAL detects failure (500 ms response timeout), not a
   bound on physical stopping time. Frozen MB2HAL with zero counters is not
   detected; the counters are not a heartbeat.
4. Verify recovery alone never resumes motion or spindle operation. Clear the
   cause, verify the drive is safe, reset E-stop and enable separately.
5. During controlled commissioning check each joint's following error in
   HALScope. The [INI](../sim.axis/ethercat-test.ini) sets a fixed 0.1 inch
   threshold at all speeds; this is not a stopping-distance guarantee.
