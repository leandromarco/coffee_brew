# Research: Coffee Brew, first version

**Plan**: [plan.md](plan.md) | **Spec**: [spec.md](spec.md) | **Date**: 2026-12-20

Each decision has an R number, cited by the plan, the contracts and, later, the tasks. Facts were
checked on 2026-12-20, and the sources are at the end. Where a fact could not be checked, the text
says so. A number marked "starting point" is tuned in the proofs of R23, with real water and by the
owner's ear and eye.

## R1. Kotlin, with the rules apart from the Android screens

- **Decision**: the app is written in Kotlin. The rules (calculations, recipes, alerts, scale
  protocols, data) live in a module that knows nothing about Android. The Android screens use Jetpack
  Compose, Android's own toolkit. iPhone is not built now. When it starts, its screens are either
  these same screens moved to Compose Multiplatform or new ones in Swift on top of the same rules.
  That choice needs a proof on a real iPhone, with VoiceOver and large text.
- **Rationale**:
  - The riskiest parts of this app are native: Bluetooth, sound on time, brightness, the brew
    carrying on under another app, and TalkBack. With Kotlin they are written in one language, with
    direct access.
  - Jetpack Compose is the platform's standard component set, which principle I asks for first, and
    TalkBack support is Google's own.
  - JetBrains still describes iOS accessibility in Compose Multiplatform as being in the early stages
    of development, and no confirmation was found that it follows the iPhone's text size setting.
    Betting the iPhone screens on it today would be a guess.
- **Cost of going back** (principle VIII): the screens exist only for Android. iPhone needs them
  again, by one of the two routes above. The rules, the Bluetooth library (R5) and the database (R16)
  already run on iPhone. The sound engine, the brew service and the brightness control are
  Android-only and sit behind interfaces (see the contracts).
- **Alternatives considered**:
  - **Flutter**: one codebase for the screens of both systems, with mature VoiceOver support, and
    screen tests on the computer. Rejected for this version because the native parts above would
    become bridges, with two languages on Android; because the most used Bluetooth plugin,
    `flutter_blue_plus`, moved to a licence of its own that charges companies and is not a free
    licence; and because it draws its own components. It becomes the better choice only if iPhone is
    wanted right after the first version. Switching later means rewriting the rules in Dart.
  - **Web inside an app**: reuses the earlier projects' components, but sound delay and brightness
    are its weak points, and Safari has no Web Bluetooth.
  - **Compose Multiplatform screens from day one**: no Mac to build or test them, and accessibility
    there is young.

## R2. Two modules and a boundary the compiler enforces

- **Decision**: two Gradle modules.
  - `shared`: Kotlin Multiplatform with common code only. For now it has one target, the JVM, so its
    tests run on the computer without a phone. iPhone targets are added when there is a Mac.
  - `androidApp`: screens, Bluetooth transport, sound, service, brightness and files.
- **Rationale**: common code cannot call Android or Java APIs, so "the calculations live in one
  place, separate from the screens, the sound, Bluetooth and the camera" (principle VII) is checked
  by the compiler, not by discipline. A camera source later is one more implementation of the same
  weight-source interface.
- **The application identifier** (decided with the owner on 2026-12-21): `app.idiccoffeebrew`,
  which is also the code's namespace. The debug build adds `.debug`, so it lives on the phone
  beside the published app.
  - "IDIC" is "infinite diversity in infinite combinations", from Star Trek: the owner's choice.
  - It cannot change after the first publication, and changing it before then erases what the
    test phone holds.
  - On that day the domain `idiccoffeebrew.app` was not registered, and Google Play had no app
    with this identifier. Registering the domain is optional and is the owner's purchase.
  - "IDIC" stays inside the identifier. Before it goes into the public name, the icon or the
    store's text, its trade mark is checked: no registration was found, but the search was not
    made in a trade mark office's own database.
- **Wiring**: one hand-written `AppContainer`. No annotation processors, which keeps the build light
  on any computer (R4).
- **To prove** (P7 in R23): that the Android app consumes the JVM target of `shared` under the
  current Android Gradle plugin. Fallback: add an Android target to `shared` with the plugin
  `com.android.kotlin.multiplatform.library`.
- **Alternatives considered**: one Android module with a lint rule (weaker, and nothing to reuse on
  iPhone); all iPhone targets declared now (they cannot be compiled on Linux).

## R3. Versions

- **Decision**: minimum Android 12 (API 31). Target and compile API 37 (Android 17).
- **Rationale**: from Android 12 on, finding and connecting to a scale needs one permission, "Nearby
  devices", declared as never used for location. Android 8 to 11 need the location permission and
  the phone's location switched on, which is hard to explain and slows the first use (SC-002).
- **Reach**: Google's distribution data gives Android 12 or newer on 77.7% of phones, Android 11 or
  newer on 88.2% and Android 8 or newer on 99.0%.
- **Cost of lowering later**: one more permission path, a check that location is on, and a tester
  with an old phone, in line with "supported only after a real test". Nothing in the design uses an
  API that forbids it.
- **Toolchain seen on 2026-12-20**, pinned in the project-skeleton task to the newest set that
  builds together, and changed only on purpose:
  - Kotlin 2.5.0, Gradle 9.9.4, Android Gradle plugin 9.5.3, Compose BOM 2026.12.00.
  - Kable 0.46.1, SQLDelight 2.4.1, DataStore 1.3.0, AppCompat 1.8.0, kotlinx.coroutines 1.11.0.
  - Robolectric 4.18.1, Roborazzi 1.82.0, Turbine 1.2.1.
- **Not checked**: whether Robolectric already simulates API 37. If not, screen tests run at the
  newest level it supports.

## R4. Where and how the app is built

- **Decision**: no emulator. The build runs from the command line with the Gradle wrapper, and the
  app is tested on the phone over USB.
- **Android Studio** is used on the build machine (decided by the owner on 2026-12-26). It stays
  optional for everyone else, because nothing in the build needs it.
- **The build machine** (decided by the owner on 2026-12-21): the owner's Precision, with a
  12th-generation Intel Core i7, 64 GB of memory and an NVIDIA RTX A1000. The first task records its
  exact model, its system and what is already installed. The older computer, where these documents
  were written, has 7.7 GB of memory and a CPU without AVX2, and is not used to build.
- **Needs installing** (owner's yes first, R24), unless the build machine already has it: a JDK and
  Android's SDK with `platform-tools`, the API 37 platform and the build tools. Android Studio
  brings the JDK, and installs the SDK on its first run, when the owner accepts the licences.
  Without Android Studio, a full JDK and Android's command-line tools do the same. About 4 GB of
  disk with Gradle's caches, by estimate, not counting Android Studio.
- **JDK**: 21 or newer, a minimum and not an exact version. The minimum comes from Robolectric,
  whose notes for version 4.16 ask for JDK 21 to run tests at API 36; the Android plugin alone
  needs 17. That note was read as quoted by others, so P7 confirms it. On the build machine the
  JDK is the one that comes with Android Studio, which changes when Android Studio updates
  itself. If a build ever breaks because of that, a JDK from the system is installed instead, and
  the reason is written down.
- **Python**: the system's own, for the voice and packet scripts. No version is pinned.
- **Pinned on purpose**: Kotlin, Gradle, the Android plugin and the libraries, because they must
  build together (R3). Anything else stays pinned only when strictly needed, with the reason
  written down.
- **Memory**: the build machine needs no special limit. `gradle.properties` still keeps modest
  values (starting point: 4 GB for Gradle), so that anyone can build on a smaller computer
  (principle VIII).
- **Network**: only to download dependencies once. After that, tests run with `--offline`.
- **To prove** (P7): that the empty project builds and its tests run on the build machine, with
  Robolectric and Roborazzi, how long they take, and which JDK Robolectric needs at the API level
  of the tests.
- **Alternatives considered**: the emulator (possible on the build machine, but what matters most
  here, which is Bluetooth, delay, brightness and TalkBack, exists only on the real phone; it can
  be added later if the owner wants); building in the cloud (possible later for
  releases, not needed to develop).

## R5. Bluetooth transport

- **Decision**: Kable (Apache-2.0), behind our own `ScaleTransport` interface
  ([scale-driver.md](contracts/scale-driver.md)).
- **Rationale**: it queues operations, exposes notifications as flows, and has the same API on
  Android and iPhone. Behind our interface, it can be replaced by Android's own API without touching
  drivers or screens.
- **Permissions**: `BLUETOOTH_SCAN`, flagged `neverForLocation`, and `BLUETOOTH_CONNECT`. The app
  explains why before asking (story 1). If the person refuses, registration and history keep working.
- **Reconnecting** (FR-003): the app remembers the last scale and tries it first on opening and after
  a drop, falling back to a search.
- **Privacy**: on Android the scale's identifier is its Bluetooth address. It stays in the app's own
  storage and never goes to the backup file, to logs or to recorded packets.
- **Alternatives considered**: Android's API directly (more code to get right, and nothing for
  iPhone); younger multiplatform libraries (less proven).

## R6. Scale protocols and where each comes from

- **Rule**: each driver is written from a manufacturer's public document, from permissively licensed
  code used as a description, and from packets we record ourselves. Nobody copies or translates code
  from pyacaia, Beanconqueror or any other GPL or AGPL project. `docs/protocol-sources.md` records the
  source of every message of every driver.
- **Acaia**:
  - Two families, confirmed in MIT code: the old one talks through characteristic `2a80`; the new one
    through a pair of characteristics starting with `49535343`. Both need a periodic heartbeat.
  - Sources: AcaiaArduinoBLE (MIT), LunarGateway (MIT) and btscale (ISC, old family, from 2016).
  - Caveat: AcaiaArduinoBLE says it also used "some minor notes from pyacaia". Facts about a protocol
    are not code, but to stay clean every message is confirmed against our own recordings (P1) before
    it is used.
  - That library reports the Lunar 2021 connection as "hit or miss" on its hardware, with firmware
    v1.0.016. The Pearl 2021 is not in its table. The owner's two scales decide.
  - First version: Lunar 2021 and Pearl 2021 are listed as supported after the owner's test. The old
    family stays experimental until someone who owns one tests it.
- **Bookoo**: the manufacturer's own documents (MIT) for the Themis Mini and Ultra: service `0x0FFE`,
  weight on `0xFF11`, commands on `0xFF12`, an XOR checksum, and commands to tare and to start, stop
  and reset the timer. Experimental until tested on a real scale.
- **Timemore**: the manufacturer now publishes its protocol (version 1.0.3, June 2026) for the Black
  Mirror Dot (TES017) and Basic 3 Link (TES016): service `0xFFF0`, notifications on `0xFFF1`, writes
  on `0xFFF2`, framed messages with CRC-16. The repository has no licence file; it is public
  documentation from the manufacturer, which the constitution accepts as a source, and we copy no
  code from it. Older Black Mirror models are not in that document. If the owner's scale is one of
  them and can be made to work, its driver comes from our own recordings. Experimental until tested.
- **Brands only found in GPL code** stay out, as the spec says.

## R7. Units, time and resolution

- **Decision**: a weight is a whole number of milligrams, kept together with the number of decimals
  the scale sent. Time during a brew is milliseconds on a clock that never goes backwards, injected
  so tests can simulate it. Dates are wall-clock instants.
- **Rationale**: whole numbers make sums exact ("round only for display"), cover scales of 0.1 g and
  of 0.01 g, and let the screen show exactly what the scale sent (FR-007). A simulated clock is what
  principle X asks for.
- **On screen**: our own formatter writes "36.4 g" or "36,4 g" from the language, so both are tested
  the same way on any computer.

## R8. Flow and bumps

- **Decision**: the flow is the slope of a straight line fitted to the samples of the last second
  (starting point), needing at least three samples, and never below zero. A sample that jumps more
  than a pour can explain (starting point: above 50 g/s) is held back until the next ones confirm it
  or it returns.
- **Rationale**: a line over one second does not jump with every drop of a pulsed pour, and still
  follows a change of pace within the 2 seconds the pace rule uses. Holding only the suspicious
  sample keeps bumps out without delaying normal samples, so the 0.1 s goal (SC-006) is not spent on
  a filter.
- **Alternatives considered**: difference between the last two samples (too jumpy); an exponential
  average (lags and never settles); a median filter on every sample (delays all of them by one).
- **Rules and tests**: [calculations.md](contracts/calculations.md).

## R9. Early alert, the spoken target and the sensor beeps

- **Decision**: the alert point is the spec's formula (FR-015): the target, minus what still falls,
  minus the flow times the sum of the reaction time and the delays. It is recomputed at every
  sample and fires once per target.
- **The delays** are two numbers, both measured in P2: the scale's, per driver, and the sound's, per
  output (speaker, wired, Bluetooth earphones), adjustable in the settings.
- **Spoken mode**: the target is said only if it finishes before the alert point. Otherwise only
  "stop" is said, on time (story 3, scenario 2).
- **Sensor mode**: the beeps follow the grams left to the alert point, not the seconds. With the
  kettle held still they keep their rhythm, as a parking sensor does with the car stopped.
- **Trouble in sensor mode** (decided with the owner on 2026-12-21): a sound that calls for
  attention, then the notice in words. The brew's alerts stay without words.
- **Rules and tests**: [calculations.md](contracts/calculations.md) and
  [alerts-and-voice.md](contracts/alerts-and-voice.md).

## R10. Pours, pauses, steps and taring by itself

- **Decision**: a pour starts when the weight rises above the last stable weight and ends when it is
  stable for one second (starting point). The pause counts from the first stable sample, not from the
  moment the app noticed (FR-040). A step ends only when the weight stops past the target or within
  10% of the step's amount (FR-041). Targets are fixed sums since the last tare, so overshooting one
  step does not move the next (story 4, scenario 6).
- **Taring by itself** happens only at a vessel change planned in the recipe, with the weight
  stable, and "go" is said only after the zero is confirmed (FR-043).
- **Taring at "Start"** (decided with the owner on 2026-12-21; constitution 1.1.1): "Start" is the
  person's touch, and the app tares then only if the scale is not at zero. For a pour it shows the
  tare and says "go". For espresso there is no "go", and the time is the scale's own when the
  scale counts it (R26).
- **Confirming a tare** (answered by the owner on 2026-12-21): when the app tares by itself, the
  screen shows that it tared, and what is heard is "go", which is never said without the zero
  confirmed. The word for "tared" is spoken when the person touches "Tare". Speech stays minimal
  (principle VI), and the person still learns of every tare (principle V).
- **A scale that tares by itself**: the owner reports that the Lunar already tares by itself for
  espresso (2026-12-21). P1 records what the app receives when a scale tares, and starts its timer,
  by itself.
- **A scale that cannot tare or time on command**: the app subtracts the weight and keeps its own
  time, through the same interface, and says so before the brew (FR-006).
- **Rules and tests**: [brew-engine.md](contracts/brew-engine.md).

## R11. Espresso: when it ends and how much still falls

- **Decision**: the time stops at the person's touch, in the app or on the scale. With no touch, it
  stops when the flow falls sharply (starting point: below a quarter of its recent level within one
  second, and staying there). A slow, steady flow never stops it. The final weight is taken when the
  coffee stops dripping.
- **What still falls** is measured as the final weight minus the weight when the pump stopped. After
  each brew the app shows it and proposes the middle value of the last three for that method. It
  changes only if the person accepts (FR-017).
- **Rules and tests**: [brew-engine.md](contracts/brew-engine.md).

## R12. One sound engine

- **Decision**: one engine on `AudioTrack` in low-latency mode. It plays voice clips already decoded
  in memory and generates the beeps and the continuous tone itself, sample by sample. "Stop", in
  both languages, is always loaded.
- **Rationale**: sensor mode needs beeps with exact intervals that turn into a tone, which a clip
  player cannot do. One engine also gives one place for priority: "stop" cuts anything else in the
  same audio buffer. Google's guidance for latency-sensitive output from Kotlin is this mode.
- **Other sound**: music is lowered during an alert and comes back (transient audio focus). During a
  call the app does not speak, and the screen shows the alerts. Before a brew, the app warns if the
  volume is at minimum (story 3, scenario 7).
- **To prove** (P2): the real delay through the speaker, wired earphones and Bluetooth earphones,
  compared with `SoundPool`. Bluetooth audio is compressed before it is sent and lags more, which is
  why its delay is a separate, adjustable number.
- **Alternatives considered**: `SoundPool` for clips plus something else for beeps (two paths, two
  delays, priority split in two); Oboe in C++ (a native toolchain for a gain to be proven).

## R13. Voice: recorded clips, made once

- **Decision**: every phrase or number is one recorded clip, never assembled from pieces, generated
  once on a computer by a script in `tools/voice` and shipped inside the app as one pack per voice.
  There is no neural voice running on the phone in this version. The phone's own voice is the
  fallback.
- **Rationale**: clips play at once and offline, and sound as good as the best voice available on a
  computer. Everything said during a brew is known in advance, so nothing needs to be synthesised on
  the phone. That also keeps Piper's current program, which is GPL-3.0, and espeak-ng out of the app.
- **What is recorded**, per language: the fixed words; whole numbers from 0 to 2000 on their own
  ("one hundred and forty"); the same with the unit ("thirty-six grams"); weights below 100 g with
  one decimal ("eighteen point three grams", see R25); seconds and minutes; and flows ("six grams
  per second"). About 5,100 clips, 25 to 35 MB per voice by estimate.
- **Format**: Ogg Opus, mono. A pack is a ZIP stored without compression, with an index, so it can be
  inspected with ordinary tools.
- **Candidates with a free licence**, to be heard in P4:
  - Piper voices for Brazilian Portuguese, `faber`, `cadu` and `jeff`: their model cards give the
    dataset licence as CC0.
  - Piper voices for English from public-domain recordings: `ljspeech` (US) and `cori` (UK).
  - Kokoro (Apache-2.0 weights), which has three Brazilian Portuguese voices and several English
    ones. One listing rates its Portuguese below its English.
- **Ruled out**: voices trained on data that forbids commercial or public use, such as Piper's
  `lessac` (its own research licence), `ryan` and `hfc_female` (CC BY-NC-SA).
- **Cloud voices** enter only if the provider's terms let the clips be redistributed under a free
  licence. That is checked voice by voice in P4, and none is assumed.
- **Choosing** is done by the owner's ear, blind, on ten brew phrases (SC-013), and by a native
  speaker for English. Each chosen voice's licence goes into `docs/licences.md` and the credits
  screen (FR-066).
- **The phrase lists** are written natively in each language (FR-030) and are the single source for
  the script. A test fails if any phrase key is missing from any pack.
- **Where the packs live**: in the repository, one file per voice, replaced only when the phrases or
  the voice change. If the repository grows past about 300 MB, they move to a repository of their
  own.
- **To prove** (P4): that the generation tools run on the build machine, and how long a whole pack
  takes there. The script is in the repository, so it can run on any other machine too.

## R14. The app's voice and the screen reader

- **Decision**:
  - The weight and the time are never live regions. The screen reader says them only when the person
    focuses them, and "Listen" speaks them with the app's voice (FR-057).
  - During a brew the app does not send announcements to the screen reader. What must be heard is
    played by the app's own engine, so there is one voice in charge.
  - "Stop" is always played on time, whatever else is sounding.
- **Not known yet**: how TalkBack and the app's sound share the speaker on the reference phone, and
  whether asking for audio focus makes TalkBack pause. No reliable source was found. Android is
  deprecating `announceForAccessibility`, so the design does not depend on it.
- **To prove** (P5), on the phone and never on the desktop: a whole brew with TalkBack on, in both
  alert modes, listening for overlap.

## R15. A brew that carries on, and one that can be resumed

- **Decision**: touching "Start" also starts a foreground service that owns the brew: the scale
  connection, the clock, the engine and the sound. The screen only shows what the service holds.
- **Rationale**: answering the phone, rotating it, changing the language or opening another app
  destroys or hides the screen, and the brew must not notice (story 4, scenario 7). On Android 17 an
  app in the background may only play sound from a foreground service that was started while the app
  was visible, which is exactly this moment.
- **Permissions asked before the brew, never during** (FR-014): notifications, so the service's
  notice can be seen.
- **Resuming** (edge case "app closed"): at every change of step the service writes the brew's state
  to the database. On opening, the app offers to continue or to end it.
- **To prove** (P6): on the reference phone, start a brew, open another app and lock the screen, and
  check that the alerts still sound.

## R16. Data on the device and the copy in a file

- **Decision**: SQLite through SQLDelight (Apache-2.0) for methods, recipes, vessels, brews and known
  scales. DataStore for the settings. The copy is one JSON file with a version number, written and
  read through the system's file picker, with no storage permission.
- **Rationale**: SQLDelight generates typed Kotlin from plain SQL in common code, runs on iPhone, and
  its tests use an in-memory database on the computer. JSON can be read by a person and by a future
  version.
- **Nothing lost or overwritten silently** (principle IX): deleting marks a row and can be undone; a
  brew keeps a copy of its recipe as it was; bringing a copy back never replaces a different item
  with the same name ([backup-file.md](contracts/backup-file.md)).
- **A brew's measurements** are stored compactly with the brew. Five minutes at ten samples per
  second is about 3,000 samples.
- **Alternatives considered**: Room (also multiplatform now, but needs an annotation processor, which
  weighs on the build); plain JSON files for everything (history queries and undo get
  fragile).

## R17. Interface and the single visual system

- **Decision**: Jetpack Compose with Material 3 components, themed by one set of tokens. No screen
  writes a colour, size or spacing of its own; a test fails if one does.
- **Starting tokens**: the colours, calculated contrasts and typeface of "Visual direction" in
  `references.md`, for both themes. They are a starting point for the comparison page, not a
  decision.
- **Typeface**: Atkinson Hyperlegible Next (SIL OFL 1.1), shipped with the app, with fixed-width
  digits for the weight and the time.
- **The weight's size** is computed once, from the width available and the widest value the scale can
  show, and does not change during a brew (FR-008).
- **Text size**: follows the phone's setting and has its own control up to 300% (FR-058).
- **Brightness**: the brew screen sets the window's brightness and restores it on leaving; the screen
  is kept on by a window flag (FR-011, FR-012). With battery saver on, the app says before the brew
  that brightness may be limited.
- **Rules checked by tests**: [screens.md](contracts/screens.md).
- **Comparison page**: a page in the debug build, opened on the owner's phone at full brightness, to
  choose the font weight, the zero, portrait or landscape, and the two themes (principle IV,
  FR-063).

## R18. Two languages

- **Decision**: every text is an Android string resource, in English and in Brazilian Portuguese,
  never in code. The app follows the phone's language and can be fixed to the other one through
  Android's per-app language support (AppCompat on Android 12, the system's own from Android 13).
- **Mid-brew** (edge case "language changed"): Android recreates the screen when the language
  changes, and the brew lives in the service (R15), so it does not restart.
- **A test** fails if a text exists in one language and not in another, or if a screen cuts text in
  any of them.
- **A new language** needs no change to the app's code (principle VIII), which the owner confirmed
  as important on 2026-12-21. It is:
  - one folder of texts, `res/values-<tag>/strings.xml`, and one line in `locales_config.xml`;
  - one phrase list in `tools/voice/phrases/`, with its numbers in words, and, when there is a voice
    with a free licence, one voice pack. Without a pack, the phone's own voice speaks that language.
- **What depends on the language sits in the texts**: the decimal mark, the unit, plurals and the
  order of the words. The list of languages is read from the resources. The code never names a
  language, and a test fails if it does.
- **Tests run over every language the app has**, not over a fixed pair. A made-up third language,
  only in the tests, proves that one enters with no change to the code. To try first: Android's
  pseudo-locales.
- **Not checked**: languages written from right to left. The screens use start and end, never left
  and right, so they can follow, but a real test waits for the first such language.

## R19. Illustrations

- **Decision**: original vector drawings, one stroke style, drawn for this app and kept as SVG
  sources in `design/illustrations/`. They take the theme's colour, so they read on black and on
  white. For the screen reader they are decorative, since the name sits next to them (story 8,
  scenario 4).
- **Licence**: ours, the same as the app's. No manufacturer image is copied or traced.

## R20. Tests

- **Rules** (`shared`, on the computer): `kotlin.test` with a simulated clock and Turbine. They cover
  every rule of the contracts, with the spec's own numbers as cases.
- **Simulated scale** (principle X): for every driver, generated pours (steady, accelerating, pulsed,
  interrupted), lost packets, a dropped connection, a vessel removed and a bump, plus the recorded
  packets replayed. It implements the same transport interface the real Bluetooth does, so the whole
  app can run against it.
- **Screens** (on the computer, without an emulator): Robolectric with Compose's test rule. For every
  screen, in both languages and both themes: names, roles, states and reading order; text at 100%,
  200% and 300% and a narrow screen, with no cut; touch targets; and Roborazzi screenshots, so no
  visual change goes unnoticed.
- **Contrast**: a test computes the contrast of every text token against its background and requires
  7:1, and, in the dark theme, text lighter than its background.
- **Automatic accessibility checks**: Roborazzi's accessibility module runs Google's Accessibility
  Test Framework on the computer; it is marked experimental. Compose's own
  `enableAccessibilityChecks` does not work on Robolectric and needs Android 14, so it runs on the
  phone, in the instrumented tests.
- **On the phone**, over USB: Bluetooth with each scale at hand, the delay goals, brightness, the
  brew under another app, and the checks above.
- **Which phones** (decided with the owner on 2026-12-26):
  - The reference is the owner's own phone, a Motorola Signature. What depends on the owner's eyes
    and ears is done on it: the proofs, the phone sessions and each screen's approval.
  - The floor is a Moto G32, a weaker phone that shipped with Android 12. It stays connected to the
    build machine and runs the instrumented tests, repeats proof P2, and has one whole session
    before publication.
  - A borrowed phone may check the app once before publication. No task depends on it.
- **Screen reader**: simulated in the tests through the semantics tree. The real one only on the
  phone. Never Orca on the desktop.
- **Manual**: the owner's low-vision test with real coffee, each screen's approval, and, before
  publishing, a person who uses a screen reader every day (SC-011).

## R21. Accessibility standards

- **Decision**: the checklist for every screen is built from WCAG 2.2 level AA (contrast at AAA) and
  from the public checklist for NBR 17060, which is based on the ABNT committee's own.
- **NBR 17060:2022**: 33 pages, shown as in force, sold for R$ 197,10 at one reseller. Its official
  text has not been read. The owner buys it before publication, and the checklist is then compared
  with it. Its text has copyright: the checklist in the repository uses our own words.
- **The accessibility reviewer** of the constitution is a separate agent that reads each new or
  changed screen against principles I to VI and edits no code.

## R22. Licence

- **Decision**: GPL-3.0-or-later, with an additional permission under section 7 that allows
  distribution through app stores. The wording is written for this project, taking as models the
  exceptions other GPL apps use for the same purpose, and is reviewed before the first publication.
- **Why our own code matters**: only the copyright holders can grant that permission. That is why no
  code is taken from GPL or AGPL projects (R6).
- **What is built in**, all compatible with GPL-3.0, recorded in `docs/licences.md`:
  - Apache-2.0: Kotlin and its libraries, AndroidX and Compose, Kable, SQLDelight.
  - SIL OFL 1.1: the typeface.
  - Voices: each one's own licence (R13).
  - Test tools (Robolectric, Roborazzi, Turbine) are not shipped.
- **The app shows them**: "About" lists the libraries that ship with the app, each with its
  licence's text, because Apache-2.0 asks that the licence go with the app (FR-066).
- **F-Droid**: nothing proprietary is used, and no Google Play library is required.

## R23. Proofs on the real phone, before building on top

They are the first phase of the tasks. Each one records its result here, and may change the
decisions named.

- **P1. Scales.** Connect the Lunar 2021, the Pearl 2021 and the Black Mirror. Record weight, timer,
  tare, the scale's own buttons and battery; count packets per second; see whether a scale goes
  silent when the weight is stable; see whether the 0.01 g mode comes through. May change R6, R8 and
  R10.
- **P2. Delay.** From the scale to the screen and to the sound, through the speaker, wired earphones
  and Bluetooth earphones, and the scale's own delay, from the weight landing to its packet. The
  sound's delay is measured on the reference phone and on the floor phone (R20). May change R9 and
  R12.
- **P3. Brightness.** Full brightness on the brew screen, restored on leaving, with the screen kept
  on. May change R17.
- **P4. Voices.** Three or four candidates per language, ten phrases each, heard blind; the licence of
  each. May change R13.
- **P5. Screen reader.** A brew with TalkBack on. May change R14.
- **P6. Background.** A brew under another app and with the screen locked. May change R15 and
  R27.
- **P7. Build.** The empty project builds and its tests run on the build machine of R4. May change
  R2 and R4.

The recorder and the delay meter stay in the debug build after the proofs, because testers need them
to confirm other brands. A recording is scrubbed before it is saved: no Bluetooth address, and no
device name, which often carries part of the address.

## R24. What needs the owner's yes or action

- Installing Android Studio, accepting its licences and installing the SDK (R4), and anything for
  the voice script (R13).
- Turning on USB debugging on the phones of the tests (R20).
- Listening to the voices and choosing (P4); choosing the look on the comparison page (R17);
  approving each screen (FR-063).
- Confirming the model of the Black Mirror.
- Buying the NBR 17060 text before publication (R21), and, if wanted, a Bookoo scale.
- The app's final name, before the first publication. The application identifier is decided (R2),
  and registering its domain is the owner's choice.
- A native English speaker for the phrases and the voice.
- A person who uses a screen reader every day (SC-011), and someone who owns a scale of each other
  brand, to confirm it.
- Any permission outside the list of R27.
- Every push to GitHub.

## R25. Decimals in speech

Answered by the owner on 2026-12-21. The spec assumed spoken numbers without decimals, yet story 6
had the app say a drink of 260.5 g. The spec now carries the answer in its clarifications and in
FR-027.

- **Decision**: what the app says on its own during a brew does not change: the target and the
  spoken numbers in whole grams, the flow in halves of a gram per second. A weight the person asks
  for or saves is said with one decimal when it is below 100 g, and in whole grams from 100 g up.
  That covers "Listen", the final weight, a vessel's empty weight and the drink's weight. The screen
  always shows the exact value.
- **Rationale**: below 100 g a tenth matters, as in a dose of 18.3 g or an espresso of 36.4 g. Above
  that, a tenth changes nothing the person does, and a shorter phrase is easier to follow. During a
  pour the weight moves faster than a decimal can be said.
- **How**: each weight from 0.1 to 99.9 g with a tenth other than zero is one more recording, with
  its unit ("eighteen point three grams", "dezoito vírgula três gramas"). That is 900 clips per
  voice. A weight such as 18.0 g uses the clip of the whole number. No number is assembled from
  pieces, so principle VI holds. The rule, with its rounding, is in
  [calculations.md](contracts/calculations.md), and the phrase key is in
  [alerts-and-voice.md](contracts/alerts-and-voice.md).
- **Consequence to know**: from 100 g up the voice rounds, so a drink that the screen shows as
  260.5 g is said as "two hundred and sixty-one grams".
- **Alternatives considered**: no decimals in speech at all (weighing a dose of espresso would need
  the screen); one decimal at every weight (18,000 more clips per voice, and longer phrases); the
  decimal built from two clips, "eighteen" then "point three" (assembled speech, against
  principle VI).

## R26. Scales that tare and time by themselves

Researched on 2026-12-21, after the owner said that the Lunar already tares by itself for espresso.
What the app does at "Start" was decided the same day: see R10.

- **Lunar 2021** (Acaia's manual, revision of 2024): seven modes, all on by default, changed by
  holding the power button. Three of them tare by themselves, in the manual's words "when a stable
  weight is placed on the scale":
  - mode 4 tares, and its timer starts at the first drops;
  - mode 5 tares and starts the timer at once, so the time includes the pre-infusion;
  - mode 6 only tares.
- **Its other modes**: mode 3 starts the timer at the first drops and leaves the tare to the person.
  Mode 7 is for pour-over: the person tares, and the timer starts at the first water.
- **Its timer stops by itself** when the espresso stops flowing or the cup is removed. In mode 7,
  only when the equipment is removed.
- **It resets by itself**: with the cup removed and 30 s idle (setting: off, 10 or 30), it zeroes
  the timer and tares again. With no flow for 60 s (setting: 10 to 120) it resets too.
- **Its flow detection is tuned for espresso**: the manual warns that the timer of mode 3 may not
  trigger with a kettle.
- **Pearl 2021** (Acaia's manual): five modes, and only weighing and dual display are on by
  default. Its pour-over mode starts the timer at the first water, and the person tares. Its
  portafilter and beverage modes tare by themselves at each step.
- **Bookoo** (the maker's protocol): an automatic mode that waits for the first drops. Every weight
  packet carries the scale's own time. The Ultra also sends an event when a brew starts or stops by
  itself; the Mini does not.
- **Timemore** (the maker's protocol, v1.0.3): no automatic mode in the document. Every weight
  packet carries the scale's time in seconds, and a notice is sent when the timer's state changes.
- **Not found**: what an Acaia scale sends over Bluetooth when it tares or starts its timer by
  itself, and any way for an app to ask which mode a scale is in. P1 records what arrives.
- **What follows for the app**, whatever is decided about "Start":
  - A tare or a timer started by the scale is followed, as FR-006 and FR-046 already say for the
    scale's buttons and its automatic timer. It is never treated as trouble, and the app never
    fights it.
  - The app's rules depend only on what arrives: the weight, the time, and events when the scale
    sends them. They never depend on knowing the scale's mode.
  - For pour-over the scales leave the tare to the person, so a tare by the app at "Start" still
    helps there.

## R27. Every permission the app declares

Approved by the owner on 2026-12-21, as one list. A test of the manifest fails on any other, and a
new one needs the owner's yes first.

- **Asked of the person, before the brew and never during** (FR-014):
  - "Nearby devices", to find and connect the scale: `BLUETOOTH_SCAN`, flagged `neverForLocation`,
    and `BLUETOOTH_CONNECT` (R5).
  - Notifications, so the notice of a brew in progress can be seen: `POST_NOTIFICATIONS` (R15).
- **Given at install, with no question**:
  - The foreground service of the brew, of the type "connected device": `FOREGROUND_SERVICE` and
    `FOREGROUND_SERVICE_CONNECTED_DEVICE` (R15).
  - Vibration with "stop", when the person turns it on: `VIBRATE` (FR-019).
- **Only in the debug build, never in the app people install**: the microphone, `RECORD_AUDIO`, to
  measure the delay in proof P2.
- **Never declared**: the internet, location, storage and the camera (FR-064).
- **Open until P6**: for sound in the background, Android 17 recommends a service of the type
  "media playback". By the written rule ours is enough, since it starts while the app is visible.
  If P6 shows that it is not, the owner is asked before the other type is added.

## Sources

- Compose on iPhone: [accessibility](https://kotlinlang.org/docs/multiplatform/compose-ios-accessibility.html)
- Android: [version distribution](https://dl.google.com/android/studio/metadata/distributions.json),
  [Bluetooth permissions](https://developer.android.com/develop/connectivity/bluetooth/bt-permissions),
  [Android 17 changes for all apps](https://developer.android.com/about/versions/17/behavior-changes-all),
  [background audio hardening](https://developer.android.com/about/versions/17/changes/bg-audio),
  [foreground service types](https://developer.android.com/develop/background-work/services/fgs/service-types),
  [audio latency](https://developer.android.com/ndk/guides/audio/audio-latency),
  [Compose accessibility testing](https://developer.android.com/develop/ui/compose/accessibility/testing),
  [KMP library plugin](https://developer.android.com/kotlin/multiplatform/plugin)
- Libraries: [Kable](https://github.com/JuulLabs/kable), [SQLDelight](https://github.com/sqldelight/sqldelight),
  [Roborazzi](https://github.com/takahirom/roborazzi), [Robolectric](https://github.com/robolectric/robolectric)
- Acaia: [AcaiaArduinoBLE (MIT)](https://github.com/tatemazer/AcaiaArduinoBLE),
  [LunarGateway (MIT)](https://github.com/frowin/LunarGateway), [btscale (ISC)](https://github.com/bpowers/btscale)
- Acaia's manuals: [Lunar 2021](https://home.lamarzoccousa.com/wp-content/uploads/2025/01/Lunar2021_MAN_AEAF16001_EN.pdf),
  [Pearl 2021](https://cdn.shopify.com/s/files/1/1656/1527/files/Pearl2021_USER_MANUAL.pdf)
- Bookoo: [official protocols (MIT)](https://github.com/BooKooCode/OpenSource)
- Timemore: [official protocol](https://github.com/TIMEMORE-COFFEE/open-scale-protocol),
  [ha-timemore-dot (MIT)](https://github.com/ayn/ha-timemore-dot)
- Voices: [Piper voices](https://huggingface.co/rhasspy/piper-voices),
  [Kokoro](https://huggingface.co/hexgrad/Kokoro-82M)
- Typeface: [Atkinson Hyperlegible Next (OFL)](https://github.com/googlefonts/atkinson-hyperlegible-next)
- Flutter: [flutter_blue_plus licence](https://pub.dev/packages/flutter_blue_plus/license),
  [assistive technologies](https://docs.flutter.dev/ui/accessibility/assistive-technologies)
- NBR 17060: [reseller page](https://www.target.com.br/produtos/normas-tecnicas/46105/nbr17060-acessibilidade-em-aplicativos-de-dispositivos-moveis-requisitos),
  [public checklist](https://www.academiadeacessibilidade.com.br/ferramentas/checklist-abnt-17060/index.html)
- Store exception, as a model: [Signal's](https://scancode-licensedb.aboutcode.org/signal-gpl-3.0-exception.html)
