# Model Rocket Flight Simulator

A 1D vertical flight simulator in Python using an Estes C6 thrust curve
and changing propellant mass, compared against OpenRocket.

## Results (99.1 g liftoff mass, no wind)
| Method | Apogee |
|---|---|
| Python | 207.7 m |
| OpenRocket | 210 m |

Difference: 1.1%. The drag coefficient (0.93) was taken from OpenRocket,
so this compares the flight calculations, not drag prediction.

![Apogee vs. mass](apogee_vs_mass.png)
![OpenRocket drag coefficient](drag_coefficient.png)

## Assumptions
- Vertical flight only
- Constant drag coefficient and air density
- Propellant burns at a constant rate
- Parachute descent not modeled

## Possible sources of difference (not yet tested)
- Air density decreasing with altitude
- Drag coefficient varying with speed
- Differences in motor data and mass modeling
