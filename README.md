# Liwa Irrigation Check

Tatweer Hackathon Edition 2 · Environment track · Check-in 2

## First piece of work

The prototype guides a date-palm irrigation crew through a flow check on one line. It turns timed cup measurements at six numbered outlets into litres per hour, highlights readings outside a supervisor-set range, and compares repeat readings after inspection or repair.

Open [index.html](index.html) using GitHub's **Download raw file** action, then open the downloaded file in a browser. It runs without installation, a sign-in or an internet connection. Select a synthetic scenario to explore. Select **Manual readings** to start with an empty line. The app exports readings as CSV for review.

## Project plan

Liwa Irrigation Check will help crews at one date-palm farm in Liwa locate uneven water flow and verify repairs. We will label six comparable outlets on one irrigation line and measure discharge with a graduated cup and a timer. The prototype converts readings to litres per hour, flags readings outside a reference range selected by the farm supervisor, and compares repeat readings after inspection or repair. The first version runs locally on a phone and exports a CSV. Before Milestone 3, we will ask two real people to use it independently, ideally a farm worker and a supervisor. We will record a short use demonstration and collect written feedback on whether each tester found the flagged outlet, understood the result and could record a repeat reading.

## Simulation model

The model uses synthetic inputs to exercise the decisions the prototype makes. The values below use a 120-second collection period, a nominal reference of 4.00 L/h and an illustrative ±20% tolerance. This gives an inclusive range of 3.20–4.80 L/h. In the field, a supervisor selects the reference for like-for-like outlets and confirms comparable operating conditions.

- Flow in L/h equals collected millilitres multiplied by 3.6 and divided by elapsed seconds.
- The app flags the reading with the largest absolute difference from the reference as a first inspection point. A group of low readings gives the crew a reason to inspect a shared section and check pressure and outlet types.
- Blank readings are unmeasured. Observed zero discharge is entered as zero.

| Synthetic case | First readings | Repeat and interpretation |
| --- | --- | --- |
| All near reference | 3.84–4.05 L/h across six outlets. Zero flags. | Baseline case. |
| One low outlet | A-04 collects 62 mL in 120 seconds, or 1.86 L/h. Five other readings are within range. | A-04 repeat is 126 mL, or 3.78 L/h. The simulated correction restores 1.92 L/h of delivery at that point and returns it to the example range. |
| Three downstream outlets low | A-04, A-05 and A-06 read 2.76, 2.61 and 2.40 L/h. | The pattern supports inspecting the shared section. The readings alone cannot establish the cause. |
| One high outlet | A-03 reads 6.15 L/h, 2.15 L/h above the nominal reference. | A-03 repeat is 4.02 L/h. The modeled first-to-repeat difference is 2.13 L/h at that outlet. |

### Sensitivity and limits

The single low and single high cases still flag at an illustrative tolerance of ±30%. A borderline reading of 3.30 L/h flags at ±10% and falls within range at ±20%. This makes the reference and tolerance visible inputs for the field crew.

The model measures sampled discharge, with no hydraulic network or crop-water-demand model. Patterns do not establish whether a fault is caused by pressure, a blockage, damage or an outlet of a different type. These synthetic results establish prototype behavior. Farm-level water savings and irrigation uniformity require further measurements.

## Milestone 3 test plan

Ask two people to try the prototype themselves and record their role or connection to the problem. Give each person the same tasks and let them work through the screens before giving hints.

1. Enter an outlet reading and explain how to read its flow.
2. Identify the first outlet to inspect and explain why.
3. Record a repeat reading, decide whether it returned to the example range, and export the readings.

Capture a short recording of the working tool in use and obtain a written comment from each tester. Record which task they completed, the time taken and any wording or interaction that caused confusion. Identify any test using synthetic data as a simulation. The two real-user sessions are pending.

## Method reference

The sampling workflow draws on [University of California Agriculture and Natural Resources guidance on evaluating drip emitters](https://ucanr.edu/site/maintenance-microirrigation-systems/emitter-evaluations).
