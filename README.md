# DIY Plant Irrigation System

![Stage: Concept design](https://img.shields.io/badge/Stage-Concept_design-E07800)
![Control: Microcontroller](https://img.shields.io/badge/Control-Microcontroller-00979D)
![CAD: SOLIDWORKS](https://img.shields.io/badge/CAD-SOLIDWORKS-DA291C)
![Application: Plant irrigation](https://img.shields.io/badge/Application-Plant_irrigation-348447)

**Concept design · 28 December 2026**

The goal is to water potted plants automatically while the owner is away. The first engineering question is how reliably the system can deliver a chosen volume as the reservoir empties. The second is whether water stops flowing when commanded, including after a power interruption.

The project has selected a microcontroller. Hardware selection, firmware, cost estimates and performance testing are still open.

## Design decision 001 — Use a microcontroller

A fully mechanical system and a programmable system were considered. The programmable approach lets us adjust watering intervals and dose duration independently, then reuse the same controller if testing shows a need for flow feedback.

| Consideration | Passive gravity feed | Microcontroller with a pump |
| --- | --- | --- |
| Water delivery | Available head depends on reservoir placement and fill level | Pump selection depends on lift, tubing losses and required flow |
| Adjustment | Change the restriction or mechanical timing mechanism | Change the schedule and calibrated run time in firmware |
| Cost drivers | Stand, fittings, metering device and any mechanical shutoff | Controller, pump, driver, power supply, protection and enclosure |
| Failure concerns | Clogs, leaks and continued drainage | Leaks plus unintended starts, stalled pump and electrical overheating |

The passive option avoids electrical ignition sources if it uses no powered components. The controller adds flexibility at the cost of electrical design and verification work. Neither acquisition cost nor unattended safety has been established.

**Revisit this choice** if a passive design meets the same dose, placement and shutoff requirements at materially lower cost.

## Proposed first prototype

Start with one reservoir, one pump and one outlet discharging into a measuring cup. A timer on the microcontroller commands a pump driver. Measure the water delivered before connecting plants or adding more outlets.

Before selecting parts, record the plant count, dose per plant (mL), watering interval (h), days away, maximum lift (m), allowable dose error (%) and budget (CAD). Measure lift from the lowest usable water surface to the outlet.

### Sizing and calibration

- **Reservoir.** For equal doses, usable volume in litres = plant count × dose in mL × scheduled events per plant ÷ 1,000. Count events from the actual schedule. Allow separately for unusable water below the pickup and a reserve.
- **Gravity alternative.** For an open reservoir and free outlet, available static pressure is Δp = ρgΔh. Here Δh is the water surface elevation minus the outlet elevation. A 0.50 m drop gives about 4.9 kPa before losses. Lowering the intake alone does not increase the available head.
- **Pump timing.** Measure average flow Q = collected volume ÷ elapsed time. Estimate run time t = target volume ÷ Q. For example, 120 mL in 30 s gives 4 mL/s, so a 100 mL dose would take about 25 s. These numbers illustrate the method only.

### First experiment — Does one timer setting work?

1. Fix the tubing and outlet at the intended installation height. Prime the line and calibrate at half fill.
2. Keep the same run time for five trials each at full, half and minimum usable fill. Restore the test level between trials.
3. Collect each dose through the end of dripping. Record any continued flow after shutdown separately. Repeat a first start with an unprimed line.
4. Calculate signed error = 100 × (measured − target) ÷ target. Compare the largest absolute error with the tolerance set before testing.

| Fill level | Trial | Lift (m) | Run time (s) | Target (mL) | Collected (mL) | Error (%) | Flow after stop |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Half | 1 | — | — | — | — | — | — |

If timing meets the dose tolerance across all conditions, keep it. If it fails, investigate priming, siphoning and changing lift first. A flow sensor could then measure accumulated volume and stop the pump at the target dose. Consider PID only if the application also requires a stable instantaneous flow rate.

## Unattended operation — open verification items

Keep initial trials supervised and contained. These are proposed checks. None has passed yet.

| Failure | Evidence needed before unattended use |
| --- | --- |
| Reset or power loss during watering | Pump defaults off and the interrupted event does not trigger a duplicate dose on restart |
| Siphoning after shutdown | With the reservoir full and outlet at its lowest intended position, sustained drainage stops even with power removed |
| Empty reservoir or blocked line | Document pump operating limits and verify the fault response within those limits |
| Driver stuck on | Identify an independent means to limit discharge if software cannot stop the pump |
| Overheating or leakage | Review pump current, driver and supply ratings, electrical protection, enclosure and spill paths before powered trials |

## Competitive benchmark and cost comparison

Compare one passive drip device, one programmable pump kit and one sensor-controlled kit against the same plant count and days away. Record the model, source link and date for each. Mark unknown details explicitly. A digital display alone does not identify the internal controller.

| Candidate | Installed CAD | Dose or time settings | Lift and outlets | Power and fault handling | Evidence |
| --- | --- | --- | --- | --- | --- |
| Passive drip | TBD | — | — | — | — |
| Timer pump kit | TBD | — | — | — | — |
| Sensor-controlled kit | TBD | — | — | — | — |
| DIY prototype | TBD | — | — | — | — |

For each design, total quantity × unit price across all required parts, including tubing, reservoir, mounting and power accessories. Record shipping and tax separately. Show both the cost to reproduce the build and the cash needed after reusing parts already on hand.

**Next milestone** — Define the watering requirements, price the alternatives and run the single-outlet calibration experiment.
