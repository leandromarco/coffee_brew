# Contract: screens

**Code**: `androidApp/…/ui` | **Research**: R17, R18, R19, R20, R21 | **Principles**: I to V of the
[constitution](../../../.specify/memory/constitution.md)

## The single visual system

Every colour, size, spacing and shape comes from one set of tokens in `ui/theme`. A test fails if a
screen writes a value of its own.

**Colours, dark theme, on pure black** (starting point, contrast in parentheses)

- Numbers: `#ffffff` (21:1).
- Text: `#f3f4f6` (19.1:1). Supporting text: `#c6cbd4` (12.9:1).
- Accent, only for the target: `#ffc94d` (13.7:1).
- Error, always with the word: `#ffb3ab` (12.3:1).
- Borders, never text: `#8b929f` (6.7:1).

**Colours, light theme, on white**

- Numbers and text: `#111318` (18.6:1). Supporting text: `#3a404c` (10.4:1).
- Accent: `#8f3400` (7.9:1). Error: `#8a1414` (9.6:1). Borders: `#5c6370` (6.0:1).

**Rules of the system**

- All text has a contrast of at least 7:1, in both themes (FR-059).
- In the dark theme no text sits on a light background. Buttons, alerts and labels stand out by
  their border.
- The main button has no fill: a thick border and bold text.
- The accent means "target" and nothing else. Focus is shown by a thick outline in the text colour.
- Typeface: Atkinson Hyperlegible Next, with fixed-width digits in the weight and the time.
- Running text has a line height of at least 1.5 and lines of at most 80 characters.
- Motion appears only when it informs and goes away when the phone asks for less motion.

These values are a starting point. The owner chooses on the **comparison page** of the debug build,
on their own phone at full brightness: three font weights, the plain and the slashed zero, portrait
and landscape, and both themes (FR-063).

## The frame

- Every screen has, at the top and always in the same place, "Back" with its text, then the title.
  The first screen has the app's name instead of "Back".
- One column. No bar of icons and no button with only an icon (FR-061).
- The result of an action appears right below where it was done, and stays (FR-062).
- A deleted item leaves an "Undo" button in its place until the person leaves the screen. It does not
  vanish on a timer.
- In a list, the name is what opens the item, and the whole card responds to touch.
- An empty list says what to do, with the button for it.
- Details stay hidden until asked for, and the screen says what it hides.

## Map

- **Home**: the scale's state in words; the last recipe with "Start"; then "Recipes", "Weigh",
  "Vessels", "History" and "Settings". From opening the app to starting the last recipe: at most 2
  touches (SC-001).
- **Connect a scale**: why the permission is needed, then the request, the search, the list and the
  weight (story 1). Says what to check when nothing is found.
- **Brew**: see below.
- **Brew result**: final weight and time; for espresso, what still fell and the offer to use it;
  "Weigh the drink"; "Done".
- **Drink weight**: the vessel, the reading and the drink's weight in a big number, spoken (story 6).
- **Weigh**: plain weighing, with "Tare", "Listen", the time, and "Set a target".
- **Recipes**, **Recipe** and **Edit recipe**: the list, with "Methods" one touch away and "Find"
  when it is long; one recipe with "Start", "Edit", "Copy" and "Delete"; and the registration in
  steps (story 5).
- **Methods** and **Edit method**, reached from "Recipes": name, kind, when the time starts, what
  still falls, illustration.
- **Vessels** and **Edit vessel**: name and "Save weight" from the scale, or typed (FR-049).
- **History** and **Brew detail**: the list by date; the summary in words, then the graph (story 7).
- **Settings**: "Alerts and voice", "Language", "Text and theme", "Brightness", "Scales", "History",
  "Copy" and "About", each on its own screen.
- **Copy**: "Save a copy" and "Bring a copy back" (story 9).
- **About**: the licence, the credits for voices, typeface and illustrations, the libraries that
  ship with the app, each with its licence (FR-066), and the note that brand names only say what the
  app works with.
- **Debug build only**: the comparison page, the packet recorder and the delay meter.

## Brew screen

From top to bottom, in portrait:

1. The scale's state, in words and small: "Lunar connected, battery 80%".
2. The step line: "Step 2 of 6, up to 100 g". The word of the moment takes its place: **STOP**,
   "Switch", "Tared", "Go", "Slower", "Faster". When "go" follows a tare, it reads "Tared. Go".
3. The weight, the largest element.
4. The time, the second largest.
5. A thick bar up to the target, with a mark at the alert point (FR-009).
6. The buttons, always in the same place: "Stop", "Tare", "Listen", the alert mode with its present
   value in words, "Next step" and "Show graph" (FR-013).

Rules:

- **The weight's size** is fixed when the screen opens and does not change during the brew. Space is
  reserved for the scale's capacity with its decimals and the minus sign. The unit sits on the same
  line, smaller. Digits have a fixed width, so nothing jumps from 9.9 g to 100.0 g (FR-008).
- The comparison page also shows the alternative of reserving three whole digits when the brew
  cannot pass 999.9 g, which makes the number about a fifth larger.
- **Landscape**: the weight takes almost the whole width, with the time and the step line beside the
  buttons (FR-010).
- **Buttons** are at least 64 high, laid out once when the screen opens, and never move.
- **No scale**: "No scale" takes the place of the weight (FR-005).
- **The graph** opens without hiding the weight, and the alerts carry on (story 7, scenario 3). Its
  two lines differ by stroke, solid and dashed, with a label on each, not only by colour (FR-055).
- **Brightness**: full on entering in the dark theme and the phone's own in the light theme, with
  the setting in both; restored on leaving (FR-012). The screen stays on (FR-011).
- Nothing asks a question, requests a permission or offers an update here (FR-014).

## Weigh

"Weigh" follows every rule of the brew screen that applies to it: the weight as the largest element
and the time as the second, the size fixed when the screen opens, buttons at least 64 high that
never move, portrait and landscape, "No scale" in place of the weight, the screen kept on and the
brightness. Where the spec and the constitution say "the brew screen", they mean "Weigh" and "Brew".

## Registration in steps (FR-037)

- Recipes, methods and vessels are all registered this way (principle V).
- One question per screen, with "Step N of M".
- "Previous" keeps what was typed. On the first step it is not greyed out: it says it is the first.
- Number fields open the numeric keyboard and accept comma and point.
- The hint and the error sit above the field.
- A review of everything comes before "Save". Steps that do not add up to the total are shown there,
  with the difference.

## Finding by name (principle V, "recognition over recall")

Decided with the owner on 2026-12-21. It applies in two places.

- **The rule**: a name is found when any word typed begins a word of the name. Capitals and accents
  make no difference. The rule holds no word of any language (principle VIII).
- **In registration**: at the name of a recipe, a method or a vessel, the ones that already exist
  and are found by what was typed are listed under the field. One touch opens one of them. Nothing
  is blocked: two items may have the same name.
- **On "Recipes"**: a "Find" field above the list, only when there are more than 7 recipes. The
  list narrows as the person types, the screen says how many were found, and when none is found it
  says so, with the button to clear the field.

## Text and size

- Text follows the phone's size and the app's own control, up to 300% together (FR-058).
- At any size, and on a narrow screen, everything reflows into one column. Nothing is cut and nothing
  scrolls sideways. A long name wraps.
- Touch targets are at least 48 by 48, and 64 high on the brew screen.

## For the screen reader (story 8)

- Every control has a name, a role and a state, in the order it appears.
- The weight and the time are read when focused and are never announced on their own.
- An illustration is decorative: the name beside it is what is read.
- Everything can be done with the screen reader's standard gestures.

## Languages

- Every text exists in English and in Brazilian Portuguese, in resource files, never in code
  (FR-029).
- Numbers, decimals and units follow the chosen language (FR-031).
- The languages offered come from the resources, never from a list in the code. A new one needs no
  change to the code (principle VIII).

## Required tests, for every screen

In every language of the app and both themes:

- Names, roles, states and reading order.
- Every button has text; touch targets; 64 high on the brew screen.
- Focus visible on every control that can take it.
- Text at 100%, 200% and 300%, and a width of 320, with no cut and no sideways scroll.
- Contrast of 7:1 for every text token; in the dark theme, text lighter than its background.
- No colour, size or spacing outside the tokens.
- No text missing in any language.
- Where a name is typed: what already exists is listed, with and without accents and capitals.
- A screenshot, compared with the approved one.
- The automatic accessibility checks of R20.

For the brew screen and for "Weigh", also: the weight's size unchanged from 9.9 g to 2000.0 g; buttons
in the same place in every state; "No scale" in place of the weight; portrait and landscape.

Before a screen is accepted: the accessibility reviewer has no open finding, and the owner has
approved it on their phone.
