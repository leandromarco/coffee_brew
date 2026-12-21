# Coffee Brew Constitution

"Coffee Brew" is a working name until the app has its own.

## Core Principles

### I. Accessible from the first screen (NON-NEGOTIABLE)

The app is for everyone, and it is designed from the start for blind and low-vision people.
Accessibility guides interface, component and test decisions from the first screen. It is not a
final step or a finish.

- Every screen, component and interface change MUST meet principles I to VI before it is accepted,
  on every system the app runs on.
- The minimum is **ABNT NBR 17060:2022** (mobile device apps) and **WCAG 2.2 level AA**, where it
  applies to apps. For contrast, the target is **AAA**.
- The app MUST work completely with the device's screen reader: names, roles, states, reading order
  and announcements. A whole brew, from connecting the scale to the end, MUST be possible without
  seeing the screen.
- The platform's standard component comes first. A custom component only enters when the standard
  one cannot do the job, and it follows the same rules.
- When accessibility and aesthetics conflict, accessibility wins, and the design is redone until it
  serves both (principle IV).

**Why:** the owner has low vision, and the app's main purpose is to help the blind and low-vision
community while being useful to anyone who brews coffee. Accessibility added later costs more and
stays incomplete. An app that works well for people who cannot see tends to work better for
everyone.

### II. Large numbers and text (priority no. 1)

- While brewing, the **weight is the largest element on the screen** and the time is the second.
  They take whatever space there is, in portrait or landscape.
- The number's size MUST NOT change during a brew: space is reserved for the largest expected value.
  Digits have a fixed width, so the number does not jump.
- Text MUST follow the font size set on the device and grow to 200% without loss of content or
  function. The app MUST also have its own size control.
- With large text or a narrow screen, everything reflows into one column, without horizontal
  scrolling. Fixed heights MUST NOT cut text.
- The typeface MUST distinguish 6, 8, 9 and 0, and also I, l and 1. It ships with the app.
- Line height is at least 1.5 in running text, and lines are at most 80 characters.

### III. Clean interface, visible controls

- Few things per screen. If space runs out, more screens, not crowded ones. Details stay hidden until
  asked for, and the screen says what it hides ("4 more numbers").
- The dark theme is the primary one. The light theme also exists, with the same care.
- All text MUST have a contrast of at least 7:1, in both themes.
- **In the dark theme, no text sits on a light background**, even above 7:1, because a light
  background dazzles. Buttons, alerts and labels stand out by their border. The main button has no
  fill: it has a thick border and bold text.
- Every button MUST have text, not only an icon. Touch targets are at least **48 × 48**, and on the
  brew screen at least **64** high, in the platform's density-independent unit.
- Controls MUST stay in the same place and do not move during a brew. Focus is always clearly
  visible.
- Information MUST NOT depend only on colour, sound, vibration, gesture or a graph.
- High brightness applies only to the brew screen, has an intensity setting and returns to normal
  when leaving it.

### IV. Beauty is a requirement

People with disabilities deserve a beautiful product too. An accessible but ugly screen is not done.

- Beauty comes from what also helps people see: size, contrast, empty space, alignment and few
  elements. The reference is a coffee scale's display, such as the Acaia Lunar's: huge white
  numbers on black.
- Colours, sizes, spacing and shapes come from **a single visual system**. No screen invents its own
  values.
- There is one accent colour, with one meaning. Nothing competes with the number.
- Motion appears only when it informs, and it goes away with the reduced-motion preference.
- Method illustrations follow one style, are simple and well outlined, and read on black.
- Important visual choices are made by the owner, comparing options **on their own phone**. The
  owner sees every new screen before it is accepted.

### V. Easy to use, no hand-holding

The app does not teach how to make coffee. It does what a person cannot do well with their eyes:
say the numbers and keep the rhythm (ABNT NBR ISO 9241-11 and ISO 9241-110).

- Frequent tasks MUST have a goal in touches or time, measured in tests.
- **Nothing interrupts a brew:** no question, permission request, update or screen turning off. What
  must be asked is asked before.
- What changes mid-brew, such as the alert mode, is **one touch** away.
- Repeated touches by mistake, with a wet or trembling finger, MUST NOT skip a step.
- The app tares at "Start", which is the person's own touch, and by itself only at a change planned
  in the recipe, always with the weight stable. It shows that it tared, and "go" is heard only after
  the zero is confirmed.
- **No mental arithmetic:** the app does the sums a person would otherwise do in their head, such as
  subtracting a vessel's empty weight to get the weight of the drink.
- **Recognition over recall:** what already exists is suggested from any word of its name.
- **Error prevention:** nothing is created, changed or deleted without a clear choice. Deleting can
  be undone.
- **Results always visible:** every action shows what it did, or why it did not, near where it was
  done. Actions MUST NOT fail silently. Every error says what to do.
- Registration goes in steps, one question at a time. Number fields open the numeric keyboard and
  accept both comma and point.
- The app follows the platform's conventions whenever they do not conflict with principles I to IV.

### VI. Short, human, timely voice

During a brew, the answer is heard, not read.

- Speech is minimal. Each rhythm correction is said **only once per pour**.
- The stop alert has priority and interrupts any other speech.
- **A late number is not spoken.** Speech that missed its moment is discarded, not queued.
- The voice MUST sound natural, with whole phrases and numbers, never assembled from pieces.
- Every phrase exists in **Brazilian Portuguese and English**, written natively in each language
  rather than translated word for word, and reviewed by a native speaker before publishing.
- If the chosen voice is missing, the app uses the fallback and says so **before** the brew starts.
- Everything heard also appears on screen, and whatever the screen announces during a brew is also
  heard.
- The app's voice and the screen reader MUST NOT speak at the same time. The weight, which changes
  constantly, is not announced on its own by the screen reader.
- Everything done by voice MUST also be possible on screen. The microphone only listens after the
  person chooses it, and the screen shows that it is listening.

### VII. Honest, real-time measurement

- The weight shown is what the scale sent, at the resolution it sent. Predictions and estimates
  appear as such. The app NEVER invents a number.
- **A stale weight MUST NOT look current.** If the scale stops responding, the app says so on screen
  and by sound, reconnects by itself and keeps the time and the step.
- **A weight read by the camera is marked as such** and NEVER looks more certain than it is. A
  reading the camera is unsure of is not shown as the current weight, and a jump the pour cannot
  explain is rejected.
- A camera reading that will be **stored**, such as a vessel's empty weight, is shown as a big
  number and spoken, and is stored only after the person confirms it. Live readings during a brew
  are not confirmed one by one.
- The early alert accounts for the flow, the person's reaction time and the delays of the scale, the
  camera and the sound. The reaction time is adjustable.
- The calculations live in one place, separate from the screens, the sound, Bluetooth and the
  camera.
- The delay between a weight arriving and the number on screen or the alert MUST have a goal for
  each way of reading the weight, measured on a real device. Slow work MUST NOT hold up reading the
  scale.

### VIII. Portable and ready for the public

The first device is the owner's Android phone. The destination is the general public, iPhone
included, as **free software**.

- The app's rules (calculations, recipes, steps, alerts and scale protocols) DO NOT DEPEND on the
  operating system, the screen or the scale brand. What belongs to each system sits behind a clear
  boundary.
- A decision that closes the door to iPhone MUST record the reason and the cost of going back.
- What exists only on some devices, such as HDR brightness or a local language model, is an extra.
  The app works fully without it.
- **Interchangeable weight sources:** the weight comes from a Bluetooth scale or, as an alternative,
  from the camera reading a scale's display. A brew works the same with any source. What a source
  cannot do, such as taring the scale, the app does itself by subtracting the weight, and it says so
  before the brew.
- A new brand, or a new way of reading the weight, MUST be addable without changing the screens or
  the calculations.
- **A brand is listed as supported only after a test on a real scale**, by the owner or by a tester
  who owns one. Before that, it is not offered, or it is clearly marked as experimental.
- **Two languages from the first version:** Brazilian Portuguese and English, in everything the
  person sees or hears. Texts and phrases live apart from the code. Numbers, decimals and units
  follow the chosen language. A new language MUST be addable without changing the code.
- Nothing that belongs only to the owner (recipes, machines, keys) is built into the app.
- Anyone MUST be able to build the app and run the tests by following what is in the repository.

### IX. Works offline, loses nothing

- Connecting, weighing, brewing, hearing the alerts and entering recipes on screen MUST work without
  internet and without an account. Reading by camera too, when it exists.
- Recipes, vessels and brews MUST NOT be lost or overwritten silently. Closing the app or answering a
  call does not lose a brew in progress.
- A recipe understood by a language model is read back, can be corrected and never replaces another
  without asking.
- The person MUST be able to save their recipes and vessels to a file and bring them back.
- Each brew keeps what later calculations need, such as the dose, the water, the target and the
  weight of the drink, so a feature added later also works on past brews.

### X. Tests with every feature

- Each feature arrives with its own tests, written with it. They are automatic, always give the same
  result and run without network, without a scale and with a simulated clock.
- **Simulated scale, for every supported brand:** recorded and generated packets, with steady,
  accelerating, pulsed and interrupted pours, lost packets, a dropped connection and a vessel
  removed.
- **Alerts:** the alert's timing, priority, speech discarded for being late and a correction said
  only once.
- **Both languages:** every screen and every phrase in Brazilian Portuguese and in English, with no
  text missing or cut off in either.
- **Accessibility, on every screen:** names, roles, states and reading order; text at 100% and 200%
  and a narrow screen, without cuts; touch targets; 7:1 contrast; and, in the dark theme, text
  lighter than its background.
- **Appearance:** screenshots of the screens, so no visual change goes unnoticed.
- **Real device:** connection, delay, voice and brightness, with each supported scale.
- **Camera, when it exists:** read against a Bluetooth scale on the same pour, to measure its errors
  and its delay.
- **Manual:** a low-vision test by the owner, with real coffee. Before publishing, also a person who
  uses a screen reader every day.
- **Real screen reader:** NEVER in the owner's working session on the computer. On 2026-12-15, Orca
  crashed the owner's desktop.

## Privacy, licences and rights

- The app asks for no account, has no ads and does not track usage. Recipes, vessels and brews stay
  on the device.
- The app does NOT store the person's voice. Camera images are processed on the device and are not
  kept, except the vessel photos the person chooses to take. If speech, text or images ever go to
  the internet, the person is told before the first use and can type instead.
- Keys and passwords stay out of the code and the published app, and they NEVER appear in logs.
- **The app is free software, under GPL-3.0 with an exception for app stores.** Everything built into
  it, from code to voices, fonts, models and illustrations, MUST have a free licence compatible with
  the app's, recorded in the repository.
- Studying how a project works is allowed. Copying or translating code that prevents the exception,
  such as pyacaia's or Beanconqueror's, is NOT allowed. Each scale protocol comes from the
  manufacturer's public documentation or from a permissively licensed source, and the repository
  records which.
- A proprietary service or model only enters as an extra the person turns on, and it is never
  required.
- **The repository is written as public from the first commit**, because its history will be public
  too. It MUST NOT contain personal data, keys or the scales' Bluetooth addresses in recorded
  packets, testers' packets included.
- Scale brand names appear only to say which scales the app works with, without suggesting any
  affiliation.

## Development workflow and quality gates

- **Spec Kit:** constitution → specification → clarification → plan → tasks → implementation. The
  specification describes what the app does and for whom, without technology.
- **Ambiguity is asked about, not assumed.**
- **Risks first:** what depends on a real scale or device is proven early, before the rest is built
  on top of it.
- **Accessibility reviewer:** takes no part in implementation and does not edit code. It reviews each
  new or changed screen against principles I to VI and reports each problem with the criterion and
  the fix.
- **Acceptance gate:** no feature is accepted with a failing test or an open reviewer finding.
- **Publication gate:** nothing is published without a licence check and the owner's approval.
- **Languages:** documents, code, comments and commit messages are in English. What the person sees
  or hears in the app is in Brazilian Portuguese and English. Conversation with the owner may be in
  Portuguese.

## Governance

- This constitution prevails over other practices, guides and implementation preferences. The
  owner's original notes, `app-balanca-acaia.md` (in Portuguese), are the input for the stages, with
  the corrections and decisions recorded in `references.md`. If they change in a way that
  contradicts the constitution, the constitution is amended first.
- **Normative language:** the rules are mandatory, written with MUST, MUST NOT and NEVER, or stated
  in the present tense.
- **Amendments:** only with the owner's approval. Each one records what changed, why, the new version
  and the date, and checks the plans in progress that it affects.
- **Versioning (semantic):** MAJOR when a principle is removed or redefined incompatibly; MINOR when a
  principle or section is added or expanded; PATCH for clarifications.
- **Compliance:** every plan goes through the "Constitution Check" before research and after design.
  Every violation is justified, with the simpler alternative that was rejected and why.
  `/speckit-analyze` checks compliance before implementation.
- **Origin:** adapted from the constitutions of two earlier projects by the owner. Version 1.0.0 was
  written in Portuguese; 1.1.0 rewrites it in English with the amendments of 2026-12-20.
- **Amendment 1.1.1, 2026-12-21**, a clarification approved by the owner. Principle V said that the
  app only tares by itself at a planned change, "and it says that it tared". It now says that the
  app also tares at "Start", by the person's touch, that it shows the tare, and that "go" is heard
  only after the zero is confirmed. Why: the plan tares at "Start", some scales already tare by
  themselves for espresso, and the owner chose to hear only "go". Plan checked the same day:
  `specs/001-brew-app`.

**Version**: 1.1.1 | **Ratified**: 2026-12-20 | **Last amended**: 2026-12-21
