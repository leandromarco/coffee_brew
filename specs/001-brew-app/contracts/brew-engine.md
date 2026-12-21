# Contract: brew engine

**Code**: `shared/…/core/brew` | **Research**: R10, R11, R15 | **Principles**: V, VII, IX and X of
the [constitution](../../../.specify/memory/constitution.md)

The engine follows one brew. It is plain Kotlin with an injected clock, so every rule here is tested
on the computer with the simulated scale.

## What goes in and what comes out

**In**

- Samples and events from the weight source ([scale-driver.md](scale-driver.md)).
- The clock.
- The copies of the recipe, the method and the vessel, and the settings.
- The person's touches: start, stop, next step, tare, listen and switch the alert mode.

**Out**

- What the screen shows: step N of M, target, progress, alert point, time and the word of the moment.
- Requests to the sound ([alerts-and-voice.md](alerts-and-voice.md)).
- Commands to the scale: tare, and start, stop and reset the time.
- The record: samples and the step log ([data-model.md](../data-model.md)).

The engine never talks to the screen, the sound or Bluetooth directly.

## Before the brew

Everything that must be said or asked happens here, never later (FR-014):

- What the scale cannot do on command, and that the app will do it itself.
- Scale in ounces: the app asks to switch to grams. Until then there is no target.
- Scale battery at 20% or less (starting point).
- Voice missing, volume at minimum, or brightness limited by battery saver.
- A vessel the recipe names, so the drink can be weighed afterwards without a question.

## Starting

- "Start" is the person's own touch. If the scale is not at zero, the engine tares with the weight
  stable and confirms the zero. If it is already at zero, as when the scale tared by itself (R26),
  the engine sends no tare.
- **A pour**: with the zero confirmed, the engine says "go" and waits for water. The screen shows
  that it tared, and no other word is said for the tare (R10).
- **Espresso**: there is no "go". If coffee falls before the zero is confirmed, the engine subtracts
  the stable weight it saw at "Start" and carries on, and the screen shows that it tared.
- The time starts at the touch for a method set to `ON_TOUCH`, and at the first rising sample for
  `ON_FIRST_WATER`. When the scale runs its own timer, the engine follows the scale's time instead
  (FR-046).

## A pour

1. **It starts** when the weight rises 1.0 g above the last stable weight, or the flow stays at
   0.5 g/s or more for 0.3 s (starting points). Its start is the first sample of the rise.
2. **While pouring**, the engine applies the early alert, the spoken target or the beeps, and the
   pace, from [calculations.md](calculations.md).
3. **At the alert point** it asks for "stop", and the screen shows **STOP**.
4. **It ends** when the weight is stable. The end is the "stable since" moment (FR-040).

## The end of a step (FR-041)

- A step ends when the weight is stable **and** is past the target or within 10% of the step's amount
  from it.
- Stable before that, it is a short stop: no end of step, no pause. The engine waits, and "Next step"
  is one touch away.
- If the person stops inside that zone before the alert fired, the step ends without "stop".
- The next target does not move, whatever weight this pour stopped at.

## After a step

- **Last step**: the brew is done. The engine gives the final weight and time to be shown and spoken
  (FR-025).
- **A pause**: it counts from the end of the pour, or from the start of the step, as the step says.
  When it is over, the engine says "go". From the start of the step, "go" is never before the pour
  ends.
- **No pause**: "go" at once.
- **Water before "go"**: accepted. The pause ends and the step follows.

## A vessel change (FR-043)

1. The step ends and the engine says "switch".
2. It waits for the weight to leave its stable value by more than 5 g and become stable again.
3. It tares, or subtracts the weight if the scale cannot tare.
4. With the zero confirmed (within 0.2 g, inside 2 s), and the pause over if there is one, it says
   "go". The targets start again from zero, and the screen shows that it tared.
5. If water falls before the zero is confirmed, it says it did not tare, the screen shows "Tare", and
   the step's alerts wait.

The engine tares by itself only here. At "Start" it tares by the person's touch (principle V).

## Touches and the scale's own buttons

- "Next step" ends the present step at once.
- "Stop" ends the brew. If steps remain, the brew is saved as interrupted.
- "Tare" tares now. The present target becomes what was left of it, so the numbers still match the
  scale. With the zero confirmed, the engine asks for the word "tared".
- Taring, starting and stopping with the scale's buttons count the same as in the app (FR-006), when
  the scale reports them.
- So does a tare or a timer that the scale starts or stops by itself, in its automatic modes (R26).
  The engine follows it and never treats it as trouble.
- Two touches less than 0.4 s apart count as one.
- Switching the alert mode takes effect at the next request for sound (SC-018).

## Trouble

- **Vessel removed mid-step**: the negative weight is shown as it is. No alert and no end of step.
- **No scale**: the engine says so (`NoScale`). The time and the step carry on. Alerts that need the
  weight wait. When the scale is back and its weight is not below the last one by more than 2 g,
  the engine says so (`ScaleBack`) and the brew continues.
- **Scale back at zero after a drop**, while the last weight was above 5 g: the engine suspends the
  target alerts and says so (`ScaleZeroed`). The person chooses "Continue from 104.0 g", and the
  app adds that weight from then on, or "End". A scale that goes to zero without a drop has tared:
  see the tare ledger.
- **Target already passed**: "stop" at once, and the screen says by how much.
- **Storage full**: the brew carries on, and the screen says it will not be saved.

## Espresso (FR-045 and FR-046)

1. **Running**: the early alert uses the method's "after stop". Spoken numbers follow the settings.
2. **The time stops** at the person's touch, in the app or on the scale. With no touch, it stops when
   the flow falls below a quarter of its middle value over the previous 3 s, within 1 s, and stays
   there for 0.7 s (starting points). The stop is the first sample of that fall.
3. That rule is armed only after the alert has fired or the weight is past half the target, so a
   pause in pre-infusion does not stop the time.
4. A flow that falls slowly never stops the time.
5. **Dripping** ends when the weight has not risen by 0.1 g for 2 s, or after 15 s. That weight is the
   final one.
6. When the scale runs its own automatic timer, the engine follows the scale's time, in its start
   and in its stop (R26).

## What still falls (FR-017)

- Measured = final weight − weight when the pump stopped. With no stop detected, nothing is measured.
- After the brew, the engine reports the measured value and proposes the middle one of the method's
  last three. It is applied only if the person accepts.
- The value is the part after the pump stopped, not after the alert, because the reaction time is
  already in the alert's formula (story 2, scenario 4).

## The tare ledger (FR-051)

- The engine keeps every tare of the brew with the stable weight just before it and how it knows:
  its own command, an event from the scale, or inferred.
- **Inferred**: the weight goes from a stable value to zero in one sample, with nothing in between
  and nothing negative.
- The present zero **includes the vessel** when the weight before a tare matched the vessel within
  1 g. Then the drink's weight is the reading itself.
- When the only sign is inferred, the app still does not subtract, says "tared with the vessel", and
  keeps "Subtract the vessel" one touch away.

## The time

- The engine's clock is the app's. When the scale reports its timer, starts and stops are mirrored,
  and the app corrects itself if the two differ by more than 0.3 s.
- After the app is closed and reopened, the time continues from what was stored
  ([data-model.md](../data-model.md), BrewInProgress).

## Required tests

- Stories 2 and 4: every acceptance scenario, by number, with the simulated scale.
- Every item under "Trouble", and every edge case of the spec under "Weight and pouring".
- OXO and V60 recipes from start to end with no touch after "Start" (SC-009).
- Pause from the end of the pour and from the start of the step.
- Espresso: a sharp fall stops the time; a slow fall does not; a pause in pre-infusion does not.
- The tare ledger: tared by the app, by the scale's button, inferred, and not tared.
- Closing and reopening mid-brew: same step, time continued.
- A double touch on "Next step" skips one step, not two.
- A tare by the engine is confirmed by "go" alone and shown on screen; one by the person's touch gets
  the word.
- "Start" with the scale already at zero sends no tare. Espresso gets no "go", and carries on by
  subtraction when coffee falls before the zero is confirmed.
- A tare and a timer started by the scale are followed, and are not trouble.
