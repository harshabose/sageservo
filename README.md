# sageservo: elevator servo linkage calculator

**Live tool:** https://harshabose.github.io/sageservo/

A single-page calculator for laying out an elevator pushrod linkage: where the servo goes, how long the link is, and whether the servo has enough travel and torque for the hinge moment. Drag the sliders or type values; the drawing and results update live, and settings are saved in the browser.

## Inputs

- Horn geometry: horn base aft of the hinge and pin depth below the chord line
- Servo arm length, link length or servo shaft position, link rod diameter
- Maximum elevator travel and the hinge moment at maximum travel
- Servo continuous and peak torque, servo travel limits each way, spline tooth count

## Outputs

- Servo shaft position relative to the hinge, and link length
- Servo arm travel needed each way, checked against the servo's limits, with the spline tooth offset to index the arm if one side overruns
- Worst servo torque over the elevator sweep, as a share of continuous and peak rating
- The largest hinge moment the servo can hold, and the margin against the design value
- Worst link force and the Euler buckling load of the rod
- PNG export of the pose at plus and minus maximum travel, with all settings and results

## Method

- Servo torque from virtual work: T_servo = H × (servo lever ÷ horn lever), each lever being the perpendicular distance from its pivot to the link line. Link force F = H ÷ horn lever.
- The fixed link length is solved numerically at each elevator angle, so lever arms and arm angles are exact for the geometry, with no small-angle assumptions.
- Link buckling: Euler, pinned ends, E = 100 GPa (solid carbon rod).

## Assumptions and limits

- Planar model: exact only when the servo shaft is parallel to the hinge axis.
- Hinge moment varies linearly with elevator angle, from zero at neutral. Enter a worst-case design value with margin.
- No friction or gearbox losses.
- Servo defaults are only starting values; use your servo's datasheet.
- Positive elevator angle is trailing edge down.

## Run locally

It is one HTML file with no build step: open `index.html` in a browser.

<!-- FILL IN (Harsha): the aircraft it was used for and the servo you chose, if you want to say it. -->
