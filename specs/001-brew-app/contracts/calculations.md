# Contract: calculations

**Code**: `shared/…/core/measure`, `core/alert` and `core/recipe` | **Research**: R7, R8, R9 |
**Principles**: VII and X of the [constitution](../../../.specify/memory/constitution.md)

Pure functions: no screen, sound, Bluetooth, database or real clock. Every number marked "starting
point" is one named constant, tuned in the proofs with real water.

## Samples

- A sample is a weight in milligrams, the decimals the scale sent, and the moment it arrived.
- The screen always shows the newest sample exactly as it arrived, even a suspicious one.
- Decisions (flow, alert, end of pour, tare) use only **accepted** samples.

## Bumps

- A sample is **suspicious** when it differs from the last accepted one by more than a pour can
  explain: more than 50 g/s over the time between them (starting point).
- A suspicious sample waits. If the samples of the next 0.3 s come back within 2 g of where the
  weight was heading, it was a bump and is dropped.
- If they stay within 2 g of it for 0.3 s, it was real (a vessel placed or removed). It is accepted,
  the flow starts again from nothing, and no flow is computed across the jump.
- While a sample waits, no alert fires and no step ends.

## Flow

- The flow is the slope of the least-squares line through the accepted samples of the last 1.0 s
  (starting point), in grams per second.
- With fewer than 3 samples, or samples covering less than 0.3 s, the flow is **unknown**.
- For the alert, an unknown or negative flow counts as 0. The graph keeps the real value.

## Stability

- The weight is **stable** when every accepted sample of the last 1.0 s is within 0.2 g of the others
  (starting point).
- "Stable since" is the moment of the first sample of that run, not the moment the rule noticed.

## Early alert (FR-015)

```text
alert point = target − after stop − flow × (reaction time + scale delay + sound delay)
```

- `after stop` comes from the method. `reaction time` and `sound delay` come from the settings; the
  sound delay is the one for the output in use. `scale delay` comes from the scale's profile.
- The alert point is recomputed at every accepted sample.
- The alert fires when an accepted sample reaches the alert point, once per target. It does not fire
  again if the weight goes back.
- If the weight is already at or past the target when the rule first runs, the alert fires at once,
  and the result carries by how much the target was passed.

Cases from the spec, all required as tests:

- Target 160 g, 6 g/s, reaction 1 s, delays 0.2 s → 152.8 g.
- The same, with the flow falling to 3 g/s → 156.4 g.
- Espresso: target 36 g, 1.5 g/s, reaction 1 s, delays 0.2 s, after stop 3 g → 31.2 g.
- Reaction time raised → the alert point comes earlier.

## Spoken target

- Time to the alert = (alert point − weight) ÷ flow.
- The target is spoken when that time first falls to the clip's length plus 0.6 s (starting point).
- If by then the time left is shorter than the clip's length plus 0.15 s, the target is skipped and
  only "stop" is said (story 3, scenario 2).

## Sensor beeps (FR-021)

- `distance` = alert point − weight, in grams.
- Beeps start when the distance falls to the **start distance**: 30 g or half the step's amount,
  whichever is smaller (starting point).
- The gap between beeps shrinks in a straight line from 700 ms at the start distance to 90 ms at
  zero. Each beep lasts 60 ms (starting points).
- At a distance of zero or less, the tone is continuous until the weight is stable, or for 3 s.
- If the distance grows again, the gap grows again. The beeps go silent only if the distance passes
  1.2 times the start distance.
- The gap never grows while the distance shrinks.

## Pace (FR-044)

- Only for a step with a pour duration. Wanted flow = the step's amount ÷ its duration.
- While pouring, if the flow stays more than 25% above the wanted flow for 2 s without a break, the
  result is "slower"; more than 25% below, "faster" (starting points).
- At most one pace result per pour.

Case from the spec: 50 g in 10 s wants 5 g/s; 7 g/s for 2 s → "slower", once.

## Equal pours (FR-036)

- `remaining` = the recipe's total − the amounts of the steps before.
- Each of the N pours gets `remaining ÷ N`, in whole milligrams. The last one gets what is left.

Cases from the spec:

- 300 g, pre-infusion of 50 g, N = 5 → five steps of 50 g; targets 100, 150, 200, 250 and 300 g.
- The same, N = 3 → targets shown as 133.3 g, 216.7 g and 300 g.

## Targets (FR-042)

- A step's target is the sum of the amounts since the last tare. With 50 g and five pours of 50 g:
  50, 100, 150, 200, 250 and 300 g.
- A target does not move because an earlier pour passed its own.

## Vessels (FR-050 to FR-052)

- Drink = reading − the vessel's empty weight. Case: 572.5 g − 312.0 g = 260.5 g.
- If the present zero already includes the vessel, nothing is subtracted (see the tare ledger in
  [brew-engine.md](brew-engine.md)).
- A vessel is suggested when a stable reading is within 1 g of exactly one vessel's empty weight.
  With two or more that close, none is suggested.
- An empty weight of zero, negative or above the scale's capacity is refused, with the reason.

## Numbers for the eye and for the ear

- On screen: the decimals the scale sent, the decimal mark of the language ("36.4 g", "36,4 g") and
  the minus sign when negative.
- Spoken by the app on its own during a brew: the target and the spoken numbers in whole grams, the
  flow in halves of a gram per second.
- Spoken on request or when saved, as decided in R25 of [research.md](../research.md). This covers
  "Listen", the final weight, a vessel's empty weight and the drink's weight:
  - The weight is first rounded to one decimal. If the result is below 100 g, it is said with that
    decimal: 18.34 g is "eighteen point three grams", and 36.4 g is "thirty-six point four grams".
  - When that decimal is zero, the whole number is said: 18.0 g is "eighteen grams".
  - Otherwise the exact weight is rounded to whole grams: 260.5 g is "two hundred and sixty-one
    grams", and 99.95 g is "one hundred grams".
  - A negative weight follows the same rule on its size, after the word for minus. One that rounds
    to zero is said as zero, without minus.
- Rounding goes to the nearest value, and a half goes away from zero.
- Rounding happens only here. Every calculation above uses the exact value.

## Summary in words (FR-055)

- Final weight and time; average flow = final weight ÷ time; the highest flow and when it happened.

## Required tests

- Every case listed above, with its numbers.
- Flow: steady, accelerating, pulsed and interrupted pours; one packet in three lost; 5 and 20
  samples per second. The steady cases stay within 0.2 g/s of the real flow.
- Bumps: a jump that returns changes nothing; a vessel placed is accepted without a flow.
- Alert timing: for every kind of pour and every driver's packet rate, the alert comes within 0.2 s
  of the computed moment (SC-007).
- Both decimal marks; negative weights; scales of 0.1 g and of 0.01 g.
- Spoken weights, each with the phrase expected: 18.34, 18.0, 36.4, 99.94, 99.95, 100.4, 260.5, −0.3
  and −0.04 g.
