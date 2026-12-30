# Industrial Automation Notes

Practical field notes on variable frequency drives (VFDs), solar pump inverters, PLC/HMI systems and constant-pressure water supply. Generic guidance only — always check the equipment manual and local electrical codes before commissioning.

## VFD commissioning checklist

- Record the motor nameplate data: rated voltage, current, frequency, speed and power.
- Confirm rotation direction at low frequency before coupling the load.
- Set acceleration and deceleration times to suit the load inertia; avoid trips on ramp-down.
- Configure overload / electronic thermal protection to the motor rated current.
- Verify RS485 Modbus-RTU wiring (A/B polarity, termination, baud rate, parity, slave address) with a test read.

## Solar pump inverter notes

- Check the DC input voltage range against the PV array open-circuit and operating voltage.
- MPPT tracking works best when the array is sized so the pump runs near its rated point in good sun.
- Enable dry-run protection to stop the pump when the well or tank runs dry.
- A float switch in the storage tank can provide a simple full-tank stop signal.

## Constant-pressure water supply

- Choose a pressure sensor whose range covers the target pressure with headroom (commonly 4–20 mA output).
- PID tuning basics: start with modest proportional gain, add integral time to remove steady-state error, and watch for oscillation.
- Use sleep/wake thresholds so the pump stops at low demand and restarts when pressure drops.
