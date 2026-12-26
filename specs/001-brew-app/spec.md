# Feature Specification: Accessible coffee brewing app, first version

**Feature directory**: `specs/001-brew-app` | **Branch**: `001-brew-app`

**Created**: 2026-12-20 (rewritten in English the same day)

**Status**: Draft

**Input**: a phone app to follow espresso, pour-over and plain weighing with coffee scales, for everyone
and designed from the start for blind and low-vision people, and beautiful. Huge numbers, a spoken or
sound alert before the target is reached, recipes in steps, and vessels with their empty weight. In
Brazilian Portuguese and English. Sources: `app-balanca-acaia.md` and `references.md`, only in the
sections named for the specification.

## Clarifications

### Session 2026-12-20

- Q: Which scales does the first version support? → A: Acaia (new and old families), Timemore and Bookoo,
  plus any brand a tester confirms on a real scale. The owner has a Lunar 2021, a Pearl 2021 and a
  Timemore Black Mirror.
- Q: What about scales without Bluetooth? → A: A later version reads the scale's display with the camera,
  as an alternative weight source. Not in this version.
- Q: Which phones? → A: The reference device is the owner's recent Android phone. The app also serves other
  models, screens and versions. iPhone comes later, and nothing may prevent it.
- Q: Under which licence? → A: Free software, GPL-3.0, with an exception for app stores. The main goal is
  to help the blind and low-vision community.
- Q: For whom? → A: For everyone who brews coffee, designed from the start for blind and low-vision people.
- Q: In which languages? → A: Brazilian Portuguese and English, on screen and in speech, from the first
  version.
- Q: How does spoken mode announce a step or vessel change? → A: With one word, "troca" in Portuguese,
  without a beep.
- Q: Does the app speak the flow during a pour? → A: Off by default. Whoever turns it on chooses between
  hearing it once per pour and repeating it.
- Q: Which numbers does the app speak during espresso? → A: Only the target alert. Numbers are an option.
- Q: Is there a light theme? → A: Yes, accessible, besides the dark one.
- Q: Does the app keep brews? → A: Yes, by itself and only on the device.
- Q: Is the drink's weight easy to get? → A: Yes. Each vessel is registered with its empty weight, and the
  app subtracts it.
- Q: Does the app link to the owner's personal organiser? → A: Not in the first version, but the door
  stays open.
- Q: Do the suggested goals stand as they are (2 touches to start, 0.1 s to screen or alert, within 3 g
  in 9 of 10 pours, within 2 g in 4 of 5 espressos, reading without a magnifier, 1 touch to switch mode,
  2 s to notice a dropped scale)? → A: Yes, as they are.
- Q: What does the app do with a scale of a brand not yet tested on a real scale? → A: It is hidden by
  default. A setting, "Show experimental scales", makes it appear, marked as experimental, with a warning
  before connecting.
- Q: In espresso, when does the time stop? → A: At the person's touch, in the app or on the scale. With no
  touch, when the flow drops sharply, the sign that the pump stopped. The final weight is recorded when
  the coffee stops dripping.
- Q: In sensor mode, are "go" and the pace corrections ("slower", "faster") sounds or words? → A: All
  sounds. "Switch", "go", "slower" and "faster" each have their own sound.
- Q: In the light theme, does the brew screen also start at full brightness? → A: No. It starts at full
  brightness in the dark theme and at the device's brightness in the light theme, with the setting in
  both.

### Session 2026-12-21

- Q: How is a weight with a decimal spoken? → A: The target and the spoken numbers of a brew have no
  decimals. A weight the person asks for or saves ("Listen", the final weight, a vessel, the drink) is
  spoken with one decimal below 100 g ("eighteen point three grams") and without decimals from 100 g up.
  The screen always shows the exact value.
- Q: When the app tares by itself, does it say so aloud? → A: The screen shows that it tared, and what is
  heard is "go", said only after the zero is confirmed. The word for "tared" is spoken when the person
  touches "Tare".
- Q: Must it be easy to add another language later? → A: Yes, that is important. A new language enters with
  its texts and, when there is one, its voice, without changing the app's code.
- Q: Does the app tare at "Start"? → A: Only when the scale is not at zero. Some scales, such as the Lunar,
  already tare by themselves for espresso, and the app then follows the scale. In espresso there is no
  "go", and the time is the scale's own when the scale counts it.
- Q: How does trouble sound in sensor mode, which uses no words? → A: A sound that calls for attention,
  then the notice in words. Trouble is rare and asks the person to act, so a code of sounds would be hard
  to remember. The brew's alerts stay without words. A scale that comes back at zero is said as "scale
  zeroed", in both modes.
- Q: Where is what already exists suggested from a word of its name? → A: In two places. When the name of
  a recipe, a method or a vessel is typed, the ones that already exist with a word in common are shown.
  And the list of recipes has a "Find" field once it has more than 7 recipes.

### Session 2026-12-26

- Q: Do commands by voice enter this version? → A: No. They are the next feature, 002: optional, and off
  until the person turns them on. This feature stays without the microphone.
- Q: Does this feature bring an interface for a local AI engine? → A: No. It is born with 002. Local AI on
  the phone belongs to a second version, and no essential feature may depend on it.
- Q: Does the app speak whole sentences during a brew, such as "pour up to 50 grams"? → A: Not in this
  feature, which keeps short words. Whole sentences are judged in 002.

## User Scenarios & Testing *(mandatory)*

The **primary user** has low vision and uses very large text, dark mode and, at times, the phone's
magnifier. They do not use a screen reader. They know how to make coffee: they want no explanations, only
to hear the numbers and the rhythm. The app is **for everyone who brews coffee**, including people who use
a screen reader. "The person" covers all of them.

In the scenarios, **reaction time** is how long the person takes between hearing and stopping, and
**delays** are those of the scale and the sound. Spoken words are given in English, with the Portuguese
in parentheses where it matters.

### User Story 1 - See the weight and time from afar (Priority: P1)

The person turns on their scale, opens the app and sees the weight and time in huge numbers, updated at
once. It works for any weighing.

**Why this priority**: it is the base of everything and, on its own, solves what today's apps do not:
reading the scale with low vision.

**Independent Test**: connect to a scale of each supported brand, weigh different objects and read the
weight from a distance, without a magnifier.

**Acceptance Scenarios**:

1. **Given** the first use, with the scale on, **When** the person follows the app's steps, **Then** it
   explains why it needs each permission before asking, finds the scale, connects and shows the weight.
2. **Given** a scale already used and turned on, **When** the person opens the app, **Then** it connects by
   itself, without any touch.
3. **Given** the scale reading 36.4 g, **When** the person looks at the screen, **Then** they read
   "36.4 g" in English or "36,4 g" in Portuguese as the largest element, and the time as the second
   largest.
4. **Given** the weight rising from 9.9 g to 100.0 g, **When** it gains digits, **Then** the number's size
   does not change, and nothing around it moves.
5. **Given** the brew screen open, **When** the person goes five minutes without touching the phone,
   **Then** the screen stays on. On leaving, the brightness returns to what it was.
6. **Given** the weight on screen, **When** the scale turns off or goes out of range, **Then** within 2
   seconds the app says "no scale" on screen and by sound, and the last weight no longer looks current.
7. **Given** the brew screen, **When** the person touches "Listen", **Then** the app speaks the weight and
   time at that moment.
8. **Given** a scale of a brand not yet tested on a real scale, **When** the app searches, **Then** it is
   not listed. With "Show experimental scales" on, it is listed, marked as experimental, and the app warns
   before connecting.

---

### User Story 2 - Stop at the right target (Priority: P1)

The person picks a target in grams and pours, or pulls an espresso. The app alerts **before**, accounting
for the flow, the reaction time and the delays, so they stop with the weight on target.

**Why this priority**: it is why the app exists. Time passes between hearing and stopping, and an alert at
the target is already late.

**Independent Test**: with the simulated scale and with real water, pour up to 160 g and check the moment
of the alert and the final weight.

**Acceptance Scenarios**:

1. **Given** a 160 g target, a steady pour of 6 g/s, a reaction time of 1 s and delays of 0.2 s, **When**
   the weight reaches 152.8 g, **Then** the app alerts to stop.
2. **Given** the same target, **When** the flow drops from 6 to 3 g/s mid-pour, **Then** the alert moves to
   156.4 g.
3. **Given** an espresso with a 36 g target, a flow of 1.5 g/s, a reaction time of 1 s, delays of 0.2 s and
   a machine where 3 g still fall after the pump stops, **When** the weight reaches 31.2 g, **Then** the app
   alerts to stop.
4. **Given** the first espresso with a new method, **When** it ends, **Then** the app says how much coffee
   fell after the pump stopped and offers to use that value from then on. Without the person's choice, nothing
   changes.
5. **Given** a pour that always overshoots, **When** the person raises the reaction time in the settings,
   **Then** the next alert comes earlier.
6. **Given** a finished espresso, **When** the coffee stops dripping, **Then** the app speaks and shows the
   final weight and time.

---

### User Story 3 - Choose how to be alerted (Priority: P1)

The person chooses between two modes: **spoken**, with few words and no beeps, and **parking sensor**, with
beeps that speed up until they become a continuous tone. They can switch mid-brew.

**Why this priority**: without an alert the person hears well and accepts every day, story 2 is worth
nothing.

**Independent Test**: do the same pour in both modes, switching halfway, with eyes closed, in each
language.

**Acceptance Scenarios**:

1. **Given** spoken mode and a 140 g target, **When** the pour approaches, **Then** the app speaks the
   target ("one hundred and forty", or "cento e quarenta") and, at the calculated moment, "stop" ("para").
   There is no beep.
2. **Given** a pour so fast that both phrases do not fit, **When** the alert moment comes, **Then** the app
   says only "stop", on time.
3. **Given** sensor mode, **When** the weight approaches the target, **Then** the beeps get faster and
   become a continuous tone at the calculated moment to stop.
4. **Given** a brew in progress in sensor mode, **When** the person touches the mode switch once, **Then**
   the next alert is already spoken, and the app uses that mode in the next brew too.
5. **Given** the app speaking the flow, **When** the moment to stop comes, **Then** that speech is cut off
   and "stop" comes out at once.
6. **Given** spoken numbers on in espresso, with weight every 10 g, **When** the weight passes 10 and 20 g,
   **Then** the app says "ten" and "twenty". A phrase more than half a second late is discarded.
7. **Given** the phone's volume at minimum, **When** the person is about to start, **Then** the app says so
   on screen before the brew.

---

### User Story 4 - Follow a recipe in steps (Priority: P2)

The person picks a recipe and starts. The app marks each step: it alerts at the target, notices the pour
has stopped, counts the pause, says "go" and moves on. It works like a metronome, without explaining
anything.

**Why this priority**: it is the daily use for pour-over, but it depends on the first three stories.

**Independent Test**: brew the OXO and V60 recipes below from start to end, without touching the phone
after starting.

**Acceptance Scenarios**:

1. **Given** the OXO recipe, with 160 g in the first vessel and 140 g in the second, **When** the first pour
   ends, **Then** the app says "switch" ("troca"). When the person removes the vessel and places the other,
   the scale is tared by itself with the weight stable, and only then does the app say "go" ("vai"). The
   next alert comes before 140 g.
2. **Given** a V60 recipe with 20 g of coffee, 300 g of water, a 50 g pre-infusion, a 45 s wait and five
   equal pours, **When** it starts, **Then** the targets are 50, 100, 150, 200, 250 and 300 g, the same
   numbers the scale shows.
3. **Given** the end of the pre-infusion, **When** 45 seconds pass since the weight stopped, **Then** the
   app says "go".
4. **Given** a 50 g step in 10 s, which asks for 5 g/s, **When** the person pours at 7 g/s for 2 seconds,
   **Then** the app says "slower" once. If the pace stays off, it does not repeat until the next pour.
5. **Given** a pour in which the person makes a short stop well before the target, **When** the weight
   stops, **Then** the app neither ends the step nor starts the pause.
6. **Given** a pour that stopped at 104 g with a 100 g target, **When** the next step comes, **Then** its
   target stays at 150 g.
7. **Given** a brew in progress, **When** the person answers the phone or opens another app, **Then** the
   time and the step carry on, and on returning they are at the right point.
8. **Given** a brew in progress, **When** the connection drops and comes back, **Then** the app reconnects
   by itself and continues from the same step, without stopping the time.

---

### User Story 5 - Register methods and recipes (Priority: P2)

The person registers the methods they use and their own recipes, one question at a time, in large text.

**Why this priority**: each person has their own recipes, and without registration story 4 has nothing to
guide.

**Independent Test**: register the OXO and V60 recipes of story 4 from scratch, with text at 200%.

**Acceptance Scenarios**:

1. **Given** registering a recipe, **When** the person moves forward, **Then** they see "Step N of M", can
   go back without losing anything, and review everything at the end before saving.
2. **Given** 300 g of water and a 50 g pre-infusion, **When** the person chooses "equal pours" and enters
   5, **Then** the app creates five 50 g steps with the same pause.
3. **Given** 300 g of water and a 50 g pre-infusion, **When** the person asks for 3 equal pours, **Then**
   the targets appear as 133.3 g, 216.7 g and 300 g, and the last one closes the exact total.
4. **Given** steps adding up to 280 g in a 300 g recipe, **When** the person goes to save, **Then** the app
   says 20 g are missing and lets them fix it or save as it is.
5. **Given** a deleted recipe, **When** the person touches "Undo", **Then** it comes back whole.
6. **Given** two espresso machines, **When** the person creates a method for each, **Then** each keeps how
   much coffee still falls after stopping.
7. **Given** the list of methods, **When** the person opens it, **Then** each appears with its name and its
   own illustration, legible in both themes.

---

### User Story 6 - Know the weight of the drink (Priority: P2)

The person registers each vessel they use (a carafe, a cup) once, with its empty weight. After brewing,
they place the vessel with the drink on the scale, and the app gives the weight of the drink, without any
mental arithmetic.

**Why this priority**: it is small and useful on its own ("how much coffee is in the carafe?"), and it
keeps the drink's weight in each brew, which a later version needs to compute the extraction.

**Independent Test**: register a carafe, brew, place the carafe with the drink on the scale and compare
the app's drink weight with the scale's reading minus the carafe's weight.

**Acceptance Scenarios**:

1. **Given** registering a vessel, **When** the person places it empty and dry on the scale and touches
   "Save weight", **Then** the app shows the weight in a big number, speaks it, and keeps it with the name
   the person types or dictates.
2. **Given** a 312.0 g carafe and the scale not tared, **When** the person places the carafe with the drink
   and the scale reads 572.5 g, **Then** the app shows that the drink weighs 260.5 g and says "two hundred
   and sixty-one grams".
3. **Given** a recipe that names its vessel, **When** the brew ends and the person weighs the drink,
   **Then** the app uses that vessel without asking which.
4. **Given** the scale tared with the vessel on it, by the app or by the scale's own button, **When** the
   drink is weighed, **Then** the app does not subtract the vessel a second time.
5. **Given** a stable weight within 1 g of a registered vessel, **When** the person places an empty vessel,
   **Then** the app may suggest "looks like the glass carafe", but never switches by itself.
6. **Given** a weighed drink, **When** the brew is saved, **Then** the drink's weight is kept with it.

---

### User Story 7 - Review what happened (Priority: P3)

Each brew is kept on the device. The person sees how it went, with the weight and flow graph and the
summary in words.

**Why this priority**: it helps get the next coffee right, but brewing works without it.

**Independent Test**: do two brews, open the history, compare them, delete one and undo.

**Acceptance Scenarios**:

1. **Given** a finished brew, **When** the person opens the history, **Then** it is there, with the date,
   method, recipe, weight, time and graph, without anyone having asked to save it.
2. **Given** a brew's graph, **When** the person cannot see it, **Then** the summary in words says the same:
   final weight and time, average flow, the highest flow and when it happened.
3. **Given** a brew in progress, **When** the person touches "Show graph", **Then** it appears without
   hiding the weight, and the alerts carry on.
4. **Given** a recipe changed after being used, **When** the person opens an old brew, **Then** they see
   the recipe as it was that day.
5. **Given** the history turned off, **When** a brew ends, **Then** nothing is saved.

---

### User Story 8 - Use it without seeing the screen (Priority: P1)

A blind person, with the phone's screen reader, connects the scale, picks a recipe and makes coffee by ear
alone.

**Why this priority**: the app is designed for the blind and low-vision community. This holds on every
screen, from the first, and is not a separate step.

**Independent Test**: with the screen reader on and the screen covered, do stories 1 to 6, in each
language.

**Acceptance Scenarios**:

1. **Given** the screen reader on, **When** the weight changes constantly, **Then** the screen reader does
   not announce every change. The person hears the weight when they ask for it.
2. **Given** the screen reader speaking, **When** the moment to stop comes, **Then** the app's alert is
   heard on time, and the two voices do not overlap.
3. **Given** any screen, **When** the person moves through it, **Then** each control has a name, role and
   state, in the same order it appears.
4. **Given** a method illustration, **When** the screen reader reaches it, **Then** it is not read twice
   along with the name.

---

### User Story 9 - Keep a copy of the recipes (Priority: P3)

The person saves methods, recipes, vessels and history to a file and brings it all back, on the same
phone or another.

**Why this priority**: without an account or internet, it is what protects the recipes if the phone is
lost.

**Independent Test**: save the copy, delete everything, bring it back and compare.

**Acceptance Scenarios**:

1. **Given** recipes, vessels and brews saved, **When** the person saves the copy, deletes everything and
   brings it back, **Then** everything returns the same.
2. **Given** a recipe in the file that differs from the one in the app, with the same name, **When** the
   person brings the copy back, **Then** both stay, labelled, and neither is overwritten.
3. **Given** a damaged file or one from another app, **When** the person tries to bring it back, **Then**
   nothing changes, and the app says why.

---

### Edge Cases

**Scale and connection**

- **No scale found:** the app says what to check (on, nearby, not held by another app) and offers to
  search again.
- **Two scales on:** it connects to the last one used. Switching is a few touches away, by name.
- **Permission denied:** the app explains how to grant it. Registration and history keep working.
- **A scale that cannot tare or time on command**, because of its brand or old firmware: the app tares by
  subtracting the weight and keeps its own time, and says so before the brew. If the scale's display then
  differs from the app, the app says why.
- **Scale in ounces:** the app says so before starting and asks to switch to grams. Meanwhile there is no
  target.
- **Low scale battery:** an alert before starting, not in the middle.
- **A scale that comes back zeroed** after dropping, with the vessel on it: the app says so, suspends the
  target alerts and waits for the person to choose how to go on.
- **The scale's own buttons:** taring, starting and stopping with them counts the same as in the app.
  A scale that tares or starts its time by itself counts the same too.

**Weight and pouring**

- **Vessel removed** mid-step: the negative weight shows as it is, with no alert and no end of step.
- **Pulsed or very irregular pour:** the flow used for the alert does not jump with every drop.
- **Target already passed** when the app notices: "stop" comes out at once, and the screen says by how
  much.
- **A bump on the scale:** a jump that soon returns triggers no alert, end of step or tare.
- **A very slow espresso:** a low but steady flow does not stop the time. Only a sharp drop does.
- **Pouring before "go":** the app accepts it, ends the pause and follows the step.
- **Water poured before the tare finishes**, at a vessel change: the app says it did not tare and shows
  the button.

**Vessels**

- **Wet vessel** when saving its weight: drops weigh 0.1 to 0.5 g. The app asks for it dry, and the error
  barely changes the extraction.
- **Two vessels of similar weight:** the app does not suggest either by weight alone.
- **Drink weighed without a vessel chosen:** the app asks which vessel, or shows the gross weight as such.
- **Vessel weight above the scale's capacity, zero or negative:** refused, with the reason.

**Sound**

- **Wireless earphones**, which lag more: the alert accounts for that delay, which can be adjusted.
- **Music playing:** it is lowered during alerts and comes back afterwards.
- **A call mid-brew:** the brew carries on. The app does not speak over the conversation; the screen shows
  the alerts.
- **Natural voice unavailable** in the chosen language: the app uses the phone's voice and says so before
  starting. With no voice at all, it suggests sensor mode.

**Use**

- **Two touches in a row by mistake** (less than 0.4 second apart) count as one.
- **App closed or phone restarted** mid-brew: on opening, it offers to continue or end the brew.
- **A very long recipe name:** the line wraps, without cutting or horizontal scrolling.
- **A name like one that already exists:** the app shows the ones that exist while the name is typed, and
  does not stop the person from keeping the new one.
- **A long list of recipes:** above 7 recipes, the list has a "Find" field that finds by any word of the
  name, whatever the capitals and accents.
- **A recipe without steps, with a zero or negative target, or above what the scale can hold:** refused,
  with the reason.
- **Device storage full:** the brew carries on, and the app says it will not be saved.
- **Empty list:** it says what to do, with the button for it.
- **Language changed** in the app: every screen and phrase switches, numbers included, without restarting
  a brew in progress.

## Requirements *(mandatory)*

### Functional Requirements

**Connecting to the scale**

- **FR-001**: The app MUST connect to the supported scales that send the weight by Bluetooth, without the
  person needing to know which one they have. In this version: Acaia, new and old families; Timemore;
  Bookoo; and any brand a tester confirms on a real scale.
- **FR-002**: A brand MUST be offered as supported only after a test on a real scale. Before that, it is
  hidden by default. The setting "Show experimental scales", off by default, lists it marked as
  experimental, and the app warns before connecting.
- **FR-003**: The app MUST reconnect by itself to the last scale used, on opening and after a drop.
- **FR-004**: The app MUST always show, in words, whether the scale is connected, and its battery when the
  scale reports it.
- **FR-005**: With no new weight for up to 2 seconds, the app MUST say on screen and by sound that there is
  no scale. A stale weight MUST NOT look current.
- **FR-006**: The app MUST be able to tare and to start, stop and reset the time, and follow when that is
  done with the scale's own buttons or by the scale itself, in its automatic modes. What a scale cannot do
  on command, the app does itself (taring by subtracting the weight, keeping its own time) and says so
  before the brew.
- **FR-007**: The weight MUST appear as the scale sent it, at its resolution.

**Brew screen**

- **FR-008**: The weight MUST be the largest element and the time the second. Their size does not change
  during a brew, and the digits do not jump.
- **FR-009**: The screen MUST show the step, the target and the progress towards it, with a mark at the
  alert point.
- **FR-010**: The screen MUST work in portrait and landscape. In landscape, the weight takes almost the
  whole width.
- **FR-011**: The screen MUST stay on during a brew. If the device does not allow it, the app says so
  before.
- **FR-012**: The brew screen MUST be able to use full brightness, with an intensity setting, and restore
  the previous brightness on leaving. By default it starts at full brightness
  in the dark theme and at the device's brightness in the light theme.
- **FR-013**: Stop, tare, listen, switch the alert mode and move to the next step MUST be one touch away
  and always in the same place.
- **FR-014**: No question, permission request or update MUST appear during a brew.

**Early alert**

- **FR-015**: The app MUST alert when the weight reaches: the target, minus what still falls after
  stopping, minus the current flow times the sum of the reaction time and the delays.
- **FR-016**: The reaction time MUST start at 1 second and be adjustable from 0 to 3 seconds, in steps of
  0.1.
- **FR-017**: Each method MUST keep how much still falls after stopping. The app measures it in brews and
  proposes a new value, which applies only if the person accepts.
- **FR-018**: The stop alert MUST take priority over any other sound from the app.
- **FR-019**: The alert MUST also appear on screen, as a large word ("STOP"), and may come with vibration if
  the person turns it on.

**Alert modes and voice**

- **FR-020**: In spoken mode, the app MUST use only short phrases ("stop", "switch", "go", "slower",
  "faster", numbers, and their Portuguese equivalents) and no beeps.
- **FR-021**: In sensor mode, the beeps MUST speed up as the weight approaches the target and become a
  continuous tone at the alert moment. Sensor mode uses no words for the brew's alerts: "switch", "go",
  "slower" and "faster" each have their own sound, distinct from the others, which the person can listen
  to in the settings. The screen shows the matching word. A notice of trouble is the exception: it is
  spoken in words, after a sound that calls for attention.
- **FR-022**: The app MUST remember the last mode used. On first use, it starts in spoken mode.
- **FR-023**: Speaking the flow MUST come turned off. Whoever turns it on chooses between once per pour and
  repeating, with an adjustable interval.
- **FR-024**: Speaking numbers during espresso MUST come turned off. Whoever turns it on chooses weight,
  time or both, with intervals starting at 10 g and 10 s.
- **FR-025**: At the end of every brew, the app MUST show and speak the final weight and time.
- **FR-026**: A spoken number more than half a second late MUST be discarded.
- **FR-027**: Brew phrases MUST sound natural, with each number said whole, and work without internet.
  A weight the person asks for or saves MUST be spoken with one decimal below 100 g and without decimals
  from 100 g up. The target and the spoken numbers of a brew have no decimals.
- **FR-028**: The person MUST be able to choose the voice for each language and hear a sample first.

**Languages**

- **FR-029**: Everything the person sees or hears MUST exist in Brazilian Portuguese and in English. The
  app follows the phone's language and can be set to another one in the app. A new language MUST be
  addable without changing the app's code.
- **FR-030**: Each phrase MUST be written natively in each language, not translated word for word.
- **FR-031**: Numbers, decimals and units MUST follow the chosen language, on screen and in speech.

**Recipes and methods**

- **FR-032**: The person MUST be able to create, edit, copy and delete methods and recipes, and undo a
  deletion.
- **FR-033**: A recipe MUST have a name, a method, a coffee dose, a total of water or drink and one or more
  steps. It may name its vessel.
- **FR-034**: A step MUST have its amount in grams and may have a pour duration, its own pause and a vessel
  change.
- **FR-035**: A pause MUST be able to count from the end of the pour, the default, or from the start of the
  step.
- **FR-036**: The "equal pours" shortcut MUST split the remaining water into equal parts, with the same
  pause and the same duration.
- **FR-037**: Registration MUST go in steps, one question at a time, and show when the steps do not add up
  to the total.
- **FR-038**: The app MUST come with ready-made methods (espresso, V60, OXO Rapid Brewer and another
  pour-over), each with an original illustration. It comes with nobody's recipes.
- **FR-039**: The first screen MUST bring the last recipe used, ready to start.

**Following the recipe**

- **FR-040**: The app MUST notice by itself the start and end of each pour. The pause counts from the
  moment the weight stopped, not from when the app noticed.
- **FR-041**: A step MUST end when the weight stops past the target or within 10% of the step's amount.
  Stopped before that, the app waits, and the person can move to the next step with one touch.
- **FR-042**: The targets shown and spoken MUST be the numbers the scale shows, summed since the last tare.
  When the app tares by itself, they are the numbers the app shows.
- **FR-043**: At a vessel change, the app MUST tare by itself with the weight stable and only say "go"
  after confirming the zero.
- **FR-044**: In a step with a duration, the app MUST warn about the pace when the flow is more than 25% off
  for 2 seconds, at most once per pour.
- **FR-045**: The time MUST start at the touch, for espresso, or when water starts falling, for pour-over.
  The method says which applies, and the person can change it.
- **FR-046**: In espresso, the time MUST stop at the person's touch, in the app or on the scale, or, with no
  touch, when the flow drops sharply. A slow but steady flow does not stop it. The final weight is
  recorded when the coffee stops dripping. When the scale runs its own automatic timer, the app follows
  that time.
- **FR-047**: The brew MUST carry on, with whatever alerts the device allows, when the person opens another
  app, and be resumable if the app is closed.

**Vessels**

- **FR-048**: The person MUST be able to register, edit and delete vessels, with undo. A vessel has a name
  and an empty weight.
- **FR-049**: The empty weight MUST be saved with one touch, from a stable reading on the scale, or typed
  on the numeric keyboard. The name is typed or dictated with the phone's keyboard. The app shows the
  saved weight in a big number and speaks it.
- **FR-050**: After a brew, the app MUST give the drink's weight by subtracting the vessel's empty weight
  from the reading, on screen and by voice, with one touch.
- **FR-051**: The app MUST NOT subtract a vessel the scale was already tared with.
- **FR-052**: The app MAY suggest a vessel whose empty weight matches a stable reading within 1 g, but it
  MUST NOT switch vessels by itself, and it suggests none when two vessels match.

**History and graph**

- **FR-053**: The app MUST save by itself, only on the device, each brew with a target: date, method,
  recipe as it was, scale, dose, water, target, final weight, time, the drink's weight when weighed and the
  graph's measurements. An interrupted brew carries that mark.
- **FR-054**: The person MUST be able to delete a brew, with undo, delete all, with confirmation, and turn
  the history off.
- **FR-055**: The graph MUST show weight and flow, tell the lines apart without relying on colour, and come
  with the summary in words.

**Accessibility and appearance, on every screen**

- **FR-056**: Every function MUST be usable with the device's screen reader alone, in both languages.
- **FR-057**: The changing weight MUST NOT be announced by the screen reader on its own, and the app and the
  screen reader MUST NOT speak at the same time.
- **FR-058**: Text MUST follow the device's font size and have its own control, up to 300%, without cutting
  or horizontal scrolling.
- **FR-059**: The app MUST have dark and light themes, both with a contrast of at least 7:1 in all text. The
  theme follows the device's and can be fixed in the app.
- **FR-060**: Information MUST NOT depend only on colour, sound, vibration, gesture or a graph.
- **FR-061**: Buttons MUST have text. Those on the brew screen are at least 64 points high, and the others
  48.
- **FR-062**: Every action MUST show its result, or why it did not work, near where it was done.
- **FR-063**: Each screen's appearance MUST be approved by the owner, on their own phone, before
  acceptance.

**Data and publishing**

- **FR-064**: Everything MUST work without internet, without an account, without ads and without
  tracking.
- **FR-065**: The person MUST be able to save methods, recipes, vessels and history to a file and bring
  them back, without silently overwriting anything.
- **FR-066**: The app MUST show its own licence and the credits for the voices, the typeface and the
  illustrations, and the licence of everything else built into it.

### Key Entities

- **Scale**: brand, family, name, what it accepts doing, resolution, battery and whether it was tested on
  a real scale. The app remembers the ones already used.
- **Method**: name, illustration, type (espresso or pour), when the time starts and how much still falls
  after stopping.
- **Recipe**: name, method, dose, total, steps in order and, optionally, its vessel.
- **Step**: amount, pour duration, pause, where the pause counts from and whether there is a vessel change.
- **Vessel**: name and empty weight.
- **Brew**: one making of a recipe, or of a loose target. It keeps the recipe as it was, the dose, water
  and target, the measurements, the result, the drink's weight when weighed, and whether it was
  interrupted.
- **Settings**: language, experimental scales shown or not, alert mode, voice for each language, spoken
  numbers and flow, reaction time, sound delay, theme, text size, brightness, vibration and history.

## Success Criteria *(mandatory)*

### Measurable Outcomes

- **SC-001**: With the scale on, from opening the app to starting the last recipe takes at most 2 touches.
- **SC-002**: On first use, a person without help connects the scale and sees the weight in under 2
  minutes.
- **SC-003**: The primary user reads the weight without a magnifier, with the phone on the counter, at
  their normal brewing distance, in 10 of 10 readings, telling 6, 8, 9 and 0 apart.
- **SC-004**: With water, a 160 g target and about 6 g/s, after adjusting the reaction time, the final
  weight is within 3 g of the target in 9 of 10 pours.
- **SC-005**: In espresso, after 3 brews with the same method, the final weight is within 2 g of the target
  in 4 of 5.
- **SC-006**: Between the app receiving the weight and showing it, or starting to play the alert, at most
  0.1 second passes in 95% of cases.
- **SC-007**: In tests with the simulated scale, the alert comes within 0.2 second of the calculated moment
  for every kind of pour, for every supported brand.
- **SC-008**: When the scale drops, the person is told within 2 seconds in 100% of tests.
- **SC-009**: The OXO and V60 recipes run from start to end with no touch after starting, in 9 of 10 brews.
- **SC-010**: Registering the V60 recipe of story 4 takes under 2 minutes, with text at 200%.
- **SC-011**: A person who uses a screen reader every day connects, registers a recipe and makes a coffee
  without help.
- **SC-012**: Every screen passes the automatic check in both languages: names and states, 7:1 contrast in
  both themes, touch targets, text from 100% to 300% and a narrow screen, without cuts.
- **SC-013**: In a blind comparison, the primary user considers the Portuguese voice natural in at least 9
  of 10 brew phrases, and a native English speaker does the same for the English voice.
- **SC-014**: Saving, deleting and bringing back the copy returns 100% of the recipes, vessels and brews.
- **SC-015**: The main screens, in both themes, are approved by the owner for their appearance.
- **SC-016**: From placing a registered vessel with the drink on the scale to hearing the drink's weight
  takes at most 1 touch, and the result matches the reading minus the vessel's weight to the scale's
  resolution.
- **SC-017**: Every brand listed as supported has passed a real-scale test of stories 1 to 4.
- **SC-018**: Switching the alert mode mid-brew takes 1 touch, and the next alert already uses the new mode.
- **SC-019**: After hearing them once in the settings, the primary user tells the four sensor-mode sounds
  ("switch", "go", "slower", "faster") apart in 9 of 10 tries.

## Assumptions

Choices made here because the documents did not say. They may change in clarification.

- **English spoken words:** "stop", "switch" and "go" are suggestions, to be confirmed by a native speaker.
- **Pace:** 25% off for 2 seconds is a starting point, to be tuned with real water.
- **Weighing without a target** does not enter the history.
- **Coffee dose:** recipe information. To weigh the beans, use plain weighing.
- **Methods named after products** (V60, OXO) and scale brand names only say what the app works with,
  without any affiliation.
- **Old Acaia scales and untested brands:** checked with the simulated scale and kept behind "Show
  experimental scales" until someone who owns one tests it.
- **Timemore:** the owner's Black Mirror model is to be confirmed. Timemore has several protocol variants.
- **Superautomatic machine:** the app weighs and alerts the same way. Stopping depends on the machine.
- **Vessels:** weighed empty and dry. A vessel's weight is kept to the scale's resolution.

### Out of scope for this version

- Recipe entry and commands by voice. The commands are the next feature, 002.
- Whole sentences spoken during a brew: judged in 002.
- Local AI on the phone, for requests in free language: a second version, and never essential.
- Only the numbers brighter than the rest of the screen.
- Weighing minerals, with targets below 1 g.
- Use by assistants, through a server of its own.
- iPhone.
- **The camera as a weight source**, for scales without Bluetooth, with a voice assistant to position the
  phone. Also recognising vessels by photo and reading a vessel's empty weight on a scale's display, with
  confirmation in a big number and by voice.
- **Extraction yield** from a refractometer's TDS reading.
- Brands without a real-scale test, such as Brewista X, whose protocol is not public.
- Link with the personal organiser.
- Alerts such as "twenty grams to go": spoken numbers and sensor mode already give a sense of distance.
