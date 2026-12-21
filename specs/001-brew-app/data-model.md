# Data model: Coffee Brew, first version

**Plan**: [plan.md](plan.md) | **Research**: [research.md](research.md) (R7, R16)

Names are the ones used in the code. Everything is stored on the device only.

## Conventions

- **Weights** are whole milligrams, in fields ending in `Mg`. Where a weight came from a scale, the
  number of decimals the scale sent is kept beside it, so the screen shows it as it arrived.
- **Durations** are milliseconds, in fields ending in `Ms`. **Dates** are instants, in fields ending
  in `At`.
- **Identifiers** are random UUIDs, so items from a copy never collide with the ones in the app.
- **Deleting** sets `deletedAt`. The item leaves every list and comes back whole with "Undo". Deleted
  items are removed for good 30 days later, or at once by "Delete all" after its confirmation.
- **Text** typed by the person (names) is kept as typed. Built-in names come from the app's texts in
  the current language and are not stored.

## Method

How coffee is made: a way of brewing, or one espresso machine.

- `id`
- `name`: required, up to 60 characters.
- `kind`: `ESPRESSO` or `POUR`.
- `timerStart`: `ON_TOUCH` (default for espresso) or `ON_FIRST_WATER` (default for pour). The person
  can change it (FR-045). When the scale runs its own timer, the app follows that time (FR-046).
- `afterStopMg`: how much still falls after stopping. Starts at 0. Never negative.
- `afterStopMeasuredMg`: the last measured values, newest first, at most 5. They feed the proposal of
  FR-017 and are never applied by themselves.
- `illustration`: the key of a built-in drawing, or none.
- `builtInKey`: set for the ready-made methods (espresso, V60, OXO Rapid Brewer and a flat-bottom
  pour-over). They can be edited and deleted like any other.
- `createdAt`, `updatedAt`, `deletedAt`

Rules: two methods may share a name; the list then shows both. Deleting a method that recipes use is
allowed after saying how many recipes use it, and those recipes keep working with their copy of the
method's values.

## Recipe

- `id`
- `name`: required, up to 60 characters.
- `methodId`
- `doseMg`: the coffee dose. Information only; above 0.
- `totalMg`: total of water, or of drink for espresso. Above 0 and not above the largest capacity of
  the supported scales (2000 g).
- `vesselId`: optional (FR-033).
- `steps`: one or more, in order.
- `lastUsedAt`: the most recent one is offered on the first screen (FR-039).
- `createdAt`, `updatedAt`, `deletedAt`

Rules:

- A recipe without steps is refused, with the reason.
- If the steps do not add up to `totalMg`, the app says the difference and lets the person fix it or
  save as it is (FR-037).
- "Copy" makes a new recipe with a new `id` and the name followed by "copy" in the current language.

## Step

- `id`, `recipeId`, `position`
- `amountMg`: what this step adds. Above 0.
- `pourDurationMs`: optional. With it, the step has a pace (FR-044).
- `pauseMs`: optional. The wait before the next step.
- `pauseFrom`: `POUR_END` (default) or `STEP_START` (FR-035).
- `vesselChange`: when true, the step ends with "switch", a tare and "go" (FR-043).

Derived, never stored: the step's **target**, which is the sum of the amounts since the last vessel
change, the number the scale shows (FR-042).

"Equal pours" is a shortcut of the editor, not a kind of step: it creates N ordinary steps. Each gets
the remaining water divided by N, in whole milligrams, and the last one takes what is left, so the
sum is exact (FR-036).

## Vessel

- `id`
- `name`: required, up to 60 characters.
- `emptyWeightMg`: above 0 and not above the scale's capacity.
- `decimals`: how the weight was read or typed.
- `createdAt`, `updatedAt`, `deletedAt`

## Brew

One making of a recipe, or of a loose target. Weighing without a target is not a brew.

- `id`
- `startedAt`, `endedAt`
- `kind`: `RECIPE` or `LOOSE_TARGET`
- `methodSnapshot`, `recipeSnapshot`, `vesselSnapshot`: copies of the method, the recipe with its
  steps and the vessel as they were that day (story 7, scenario 4). The recipe and vessel ones are
  empty for a loose target.
- `doseMg`, `totalMg`, `targetMg`: kept apart from the snapshots so later calculations, such as the
  extraction yield, need not open them (principle IX).
- `finalWeightMg`, `durationMs`
- `drinkWeightMg`: only when the drink was weighed (FR-050).
- `afterStopMeasuredMg`: for espresso, what fell after the pump stopped.
- `scaleLabel`: brand and model in words. Never the Bluetooth address.
- `weightSource`: `BLUETOOTH` today; `CAMERA` later (principle VII).
- `alertMode`: the mode in use at the end.
- `interrupted`: true when the brew did not reach its end (FR-053).
- `samples`: the measurements for the graph, as pairs of time since the start and weight, stored
  compactly.
- `stepLog`: for each step, its target, when the alert fired, when the weight stopped and the weight
  then.
- `deletedAt`

Derived, never stored: average flow, highest flow and when it happened, for the summary in words
(FR-055).

## BrewInProgress

At most one. It exists so a brew survives the app being closed (R15).

- `brewId`
- `methodSnapshot`, `recipeSnapshot`, `vesselSnapshot` and `alertMode`, as in Brew.
- `stepIndex` and `phase`: where the engine was.
- `tareOffsetMg`: what the app itself is subtracting, when the scale cannot tare.
- `startedAt` and `elapsedMs`, the elapsed time at the last write, so the time carries on.
- `samples`: the measurements up to the last write, so the graph keeps them.
- `updatedAt`

Written at every change of step or phase. What was measured between the last write and the close is
lost, and the graph shows that gap as it is. Removed when the brew ends. If it is found on opening,
the app offers to continue or to end the brew; ending it saves the brew as interrupted.

## KnownScale

A scale the app has already used (FR-003).

- `id`
- `platformId`: the system's identifier for the scale. On Android it is the Bluetooth address. It
  stays in the app's storage and never goes to the copy, to logs or to recordings.
- `profileKey`: which driver serves it (see ScaleProfile).
- `displayName`: the name shown in lists.
- `decimals`, `batteryPercent`: as last reported.
- `lastUsedAt`

## ScaleProfile

Not stored: it is a list in the code, one entry per protocol family
([scale-driver.md](contracts/scale-driver.md)).

- `key`, `brand`, `family`
- `status`: `TESTED` or `EXPERIMENTAL` (FR-002). It changes only with a recorded real-scale test.
- `capabilities`: what the scale accepts doing on command, and what it reports.
- `scaleDelayMs`: the scale's own delay, measured in proof P2.
- `source`: where the protocol came from.

## Settings

One set, in DataStore. Each has a default.

- `language`: `SYSTEM` (default) or the tag of one of the app's languages, such as `en` or `pt-BR`. The
  languages offered come from the app's resources, never from a list in the code (principle VIII).
- `theme`: `SYSTEM` (default), `DARK` or `LIGHT`.
- `textScalePercent`: 100 (default) to 300.
- `fullBrightness`: follows the theme by default (on in dark, off in light), or fixed on or off;
  `brightnessPercent`: the intensity.
- `alertMode`: `SPOKEN` (default) or `SENSOR`. Remembered between brews (FR-022).
- `voice`: one choice per language tag: a voice pack or the phone's voice.
- `speakFlow`: `OFF` (default), `ONCE` or `REPEAT`, with `speakFlowEveryMs`.
- `spokenNumbers`: `OFF` (default), `WEIGHT`, `TIME` or `BOTH`, with `everyGrams` (10) and
  `everySeconds` (10).
- `reactionTimeMs`: 1000 by default, 0 to 3000 in steps of 100 (FR-016).
- `soundDelayMs`: one value per kind of output (speaker, wired, Bluetooth), each adjustable.
- `vibration`: off by default.
- `historyEnabled`: on by default.
- `showExperimentalScales`: off by default.
- `lastScaleId`, `lastRecipeId`

## Relationships

- A method has many recipes. A recipe has one method, one or more steps and, optionally, one vessel.
- A brew points to nothing that can change: it carries its own copies.
- A known scale points to a profile by key. If a later version removes a profile, the scale is shown
  as no longer supported, with the reason.

## States

**Connection** (one per weight source)

- `IDLE` → `SEARCHING` → `CONNECTING` → `READY`
- `READY` → `LOST` when no sign of life arrives in 1.5 s; the person is told within 2 s (FR-005).
- `LOST` → `CONNECTING` by itself, again and again, while the screen says "No scale".
- Any state → `BLOCKED` when the permission or Bluetooth itself is off, with what to do.

**Brew, pour kind** (details in [brew-engine.md](contracts/brew-engine.md))

- `READY` → `POURING` → `STOP_SAID` → `SETTLED` → `PAUSE` → `POURING` of the next step
- With a vessel change: `SETTLED` → `SWITCH` → `TARING` → `POURING`
- After the last step: `SETTLED` → `DONE`
- From any state: `SUSPENDED` when the scale comes back zeroed, until the person chooses how to go on.

**Brew, espresso kind**

- `READY` → `RUNNING` → `STOP_SAID` → `DRIPPING` → `DONE`
