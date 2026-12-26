---

description: "Task list for the first version of Coffee Brew"
---

# Tasks: Coffee Brew, first version

**Input**: design documents in `specs/001-brew-app/`

**Prerequisites**: [plan.md](plan.md), [spec.md](spec.md), [research.md](research.md),
[data-model.md](data-model.md), [contracts/](contracts/), [quickstart.md](quickstart.md)

**Tests**: required (constitution, principle X). Each task brings its own tests, written with the code and
passing in the same commit.

**Organization**: by user story, in the build order of [plan.md](plan.md). The proofs on the real phone come
first. Each phase delivers something that works on its own.

## Format: `[ID] [P?] [Story] Description`

- **[P]**: can be done in parallel: different files, and no dependency on an unfinished task.
- **[US1] to [US9]**: the user story of the spec.
- **[US8]** tasks sit inside the phases of the other stories. Story 8, using the app without seeing the
  screen, is tested with each feature and has no phase of its own. See "Where story 8 is tested".
- **🔒**: needs the owner first: a yes (R24), the phone connected by USB, or their eyes and ears.
- data-model.md → `Entity.field`: the field's rule is in [data-model.md](data-model.md) and is not repeated
  here.

## Path conventions

The code's namespace and the application identifier are both `app.idiccoffeebrew`, chosen by the owner on
2026-12-21 (R2). The debug build adds `.debug`.

- `shared/…/` is `shared/src/commonMain/kotlin/app/idiccoffeebrew/`.
- `androidApp/…/` is `androidApp/src/main/kotlin/app/idiccoffeebrew/`.
- `test/…/` is `androidApp/src/test/kotlin/app/idiccoffeebrew/`: screen and unit tests, on the computer.
- `androidTest/…/` is `androidApp/src/androidTest/kotlin/app/idiccoffeebrew/`: tests that run on a phone,
  the floor phone of R20, which stays connected to the build machine.
- `debug/…/` is `androidApp/src/debug/kotlin/app/idiccoffeebrew/`: pages that exist only in the debug build.
- `db/` is `shared/src/commonMain/sqldelight/app/idiccoffeebrew/db/`.
- `res/` is `androidApp/src/main/res/`.
- `packets/` is `shared/src/commonTest/resources/packets/`.
- **"With tests"** means the file that mirrors the code: the same folders under
  `shared/src/commonTest/kotlin/app/idiccoffeebrew/` or under `test/…/`, and the same file name ending in
  `Test`. A test with a name of its own is written out.

## Rules for every task

- One task is one small local commit, with the code and its passing tests. The message is
  `type(area): summary`, with a short body that says why and `Task: T0xx`.
- Tests run without network, without a scale and with the simulated clock, and always give the same result.
  Building and testing happen on the build machine of R4, never on the older computer.
- **Every new or changed screen is tested in its own task, not at the end**, with the screen checks of T034:
  everything under "Required tests, for every screen" in [screens.md](contracts/screens.md), in every
  language and both themes. A screenshot is recorded again only on purpose, and the change is shown to the
  owner.
- Every text is in `res/values/strings.xml` and `res/values-pt-rBR/strings.xml`, written natively in each
  language, never in code. Every spoken phrase is in both lists of `tools/voice/phrases/`.
- A new screen brings its entry with it, on "Home" or in "Settings", as the map of
  [screens.md](contracts/screens.md) says. Every list is also tested empty, with what to do and the button
  for it.
- A "starting point" number of the contracts is a named constant in `shared/…/core/Tuning.kt`, never a
  number in the middle of the code.
- A real screen reader runs only on the phone. Never Orca, or any other, on the desktop.
- No code is copied or translated from pyacaia, Beanconqueror or any other GPL or AGPL project. Every
  protocol message has its source in `docs/protocol-sources.md`, and everything built in has its licence in
  `docs/licences.md`.
- No Bluetooth address, device name, personal data or key goes into the repository, the logs or a recording.
- Nothing is installed, and no new permission is asked, without the owner's yes.
- **At the end of each phase**, in this order: review each commit as in `prompts/review-commits.md`; add the
  phase to `specs/001-brew-app/study-guide.md`; stop and report; ask before sending anything to GitHub.

---

## Phase 1: Setup and proofs on the real phone

**Purpose**: the tools, an empty project that builds, and the answers that can change the plan (R23, P1 to
P7). The proof pages live only in the debug build. They come before the visual system, but the owner is the
one who uses them, so they follow the frame of T006.

- [ ] T001 🔒 On the build machine of R4, write its exact model, its system and what is already installed in
  `docs/building.md`. Then set up what is missing, after the owner's yes (R24): in Android Studio, the owner
  accepts the licences and installs the SDK with `platform-tools`, the API 37 platform and the build tools,
  without the emulator. Write in the same file the version of Android Studio's JDK, how to point the
  terminal to that JDK and to the SDK, how to repeat it all, with and without Android Studio, and the model
  and the Android version of each phone of the tests, read on the phone itself (R20).
- [ ] T002 [P] Create `specs/001-brew-app/proofs.md`: for each proof P1 to P7 of R23, the script, what
  counts as passing, the decisions it may change and the place for its measurements. Each proof's result is
  then written under R23 in research.md, in T017.
- [ ] T003 Create the empty project (R2, R3, R4): `settings.gradle.kts`, `build.gradle.kts`,
  `gradle.properties` with the modest settings of R4, `gradle/libs.versions.toml` pinning the newest
  versions of R3 that build together, the Gradle wrapper, `.gitignore`, `shared/build.gradle.kts` (Kotlin
  Multiplatform, `jvm()` only) and `androidApp/build.gradle.kts` (minimum API 31, built for API 37,
  namespace and application identifier `app.idiccoffeebrew`, with `.debug` added in the debug build, as R2),
  with one trivial test in each module. Start the list of the libraries that ship with the app, each with
  its licence and its source, in `docs/licences.md`: a task that adds a library adds its line, and
  `test/…/LicencesListTest.kt` fails when one is missing (R22).
- [ ] T004 Run proof P7: build both modules and run their tests on the build machine, and add a Robolectric
  and Roborazzi smoke test in `test/…/SmokeScreenTest.kt`. Record in `specs/001-brew-app/proofs.md` the
  times, the peak memory, the API level Robolectric simulates, the JDK it needs at that level (R4) and
  whether the app consumes the JVM target of `shared`. If it does not, apply the fallback of R2.
- [ ] T005 [P] Copy the commands of quickstart.md into the "Commands" section of `CLAUDE.md`, and complete
  `docs/building.md` so that anyone can build and test from the repository alone (principle VIII).
- [ ] T006 Create the debug-only shell for the proofs: `androidApp/src/debug/AndroidManifest.xml` and
  `debug/…/proofs/ProofsActivity.kt`, a list that opens each proof page, and `debug/…/proofs/ProofFrame.kt`,
  the frame every proof page uses: text that follows the phone's size, a dark background, one column,
  buttons with text and at least 64 high, and every text in English and in Portuguese, in
  `androidApp/src/debug/res/values/strings.xml` and `androidApp/src/debug/res/values-pt-rBR/strings.xml`
  (principle I). Declare `BLUETOOTH_SCAN`, never used for location, and `BLUETOOTH_CONNECT` in
  `androidApp/src/main/AndroidManifest.xml` (R5).
- [ ] T007 [P] Write the packet tools `tools/packets/scrub.py` and `tools/packets/check.py`, with tests in
  `tools/packets/tests/`: the format of scale-driver.md "Recorded packets", with no address and no device
  name. `check.py` also prints, for each recording, the bytes that never change from packet to packet, where
  a serial number would be, so the person who reads a recording reads that summary and not the hexadecimal.
  Add `shared/src/commonTest/kotlin/app/idiccoffeebrew/scales/RecordingsCheckTest.kt`, which refuses any
  file under `packets/` that carries an address pattern.
- [ ] T008 Build the packet recorder in `debug/…/proofs/RecorderScreen.kt`: search, connect with Kable,
  listen to every notifying characteristic, count packets per second, send the write sequences each family
  needs to start talking, and save a recording already without the address and the device name. Start
  `docs/protocol-sources.md` with the source of every sequence sent (R6).
- [ ] T009 🔒 Run proof P1 with the owner's Lunar 2021, Pearl 2021 and Black Mirror, with USB debugging
  turned on by the owner (R24): weight, timer, tare, the scale's own buttons, battery, a dropped connection
  and the pours of stories 1 to 4. Note the packets per second, whether a scale goes silent while stable,
  the 0.01 g mode and the Black Mirror's exact model. Record also what the app receives when the Lunar
  tares, and starts its timer, by itself, as the owner reports it does for espresso (R10). The owner reads
  the summary that `check.py` gives of each file before it goes to `packets/<family>/`. Result in
  `specs/001-brew-app/proofs.md`.
- [ ] T010 Build the delay meter in `debug/…/proofs/DelayMeterScreen.kt` and the sound probe in
  `debug/…/proofs/SoundProbe.kt`, which plays through `AudioTrack` in low-latency mode and through
  `SoundPool`: from a packet arriving to the frame shown and to the sound leaving, by the system's own
  timestamps and, only with the owner's yes for the microphone in the debug build, by a click heard back.
  With the same yes, it measures the scale's own delay: the microphone hears an object land on the scale,
  and the meter compares that moment with the first packet that shows the weight changing.
- [ ] T011 🔒 Run proof P2 with the speaker, wired earphones and Bluetooth earphones. Record in
  `specs/001-brew-app/proofs.md` the scale's delay for each family and the sound's delay for each output,
  which become the defaults of data-model.md → `ScaleProfile.scaleDelayMs` and `Settings.soundDelayMs`, and
  whether R9 and R12 stand. Without the microphone, the scale's delay stays a starting point, and the
  reaction time absorbs the difference. Measure the sound's delay on the floor phone too (R20): when the
  two phones differ, the default is the reference phone's, and the difference is written down.
- [ ] T012 🔒 Run proof P3 with `debug/…/proofs/BrightnessProofScreen.kt`: full brightness with the screen
  kept on, the previous brightness back on leaving, and what battery saver does. The owner looks at it in a
  dark and in a light page. Result in `specs/001-brew-app/proofs.md` (R17).
- [ ] T013 🔒 Write the first voice script in `tools/voice/make_samples.py`, with the ten brew phrases of
  SC-013 written natively in `tools/voice/phrases/en.toml` and `tools/voice/phrases/pt-BR.toml`. It renders
  them with each candidate of R13. Install the voice tools only after the owner's yes (R24), note how long
  the rendering takes, and write each candidate's licence and source in `docs/licences.md`.
- [ ] T014 🔒 Run proof P4 with `debug/…/proofs/VoiceCompareScreen.kt`, which plays the candidates without
  their names: the owner rates the ten phrases of each Portuguese voice, and the English ones wait for a
  native speaker (R24). Record the chosen voices, or the fallback, in `specs/001-brew-app/proofs.md` and in
  R13.
- [ ] T015 🔒 Run proof P5 with `debug/…/proofs/ScreenReaderProofScreen.kt`: a weight that changes and is not
  a live region, and a "stop" from the sound probe, with and without asking for audio focus. The owner turns
  TalkBack on, on the phone only, and listens for overlap with words and with beeps. Result in
  `specs/001-brew-app/proofs.md` (R14).
- [ ] T016 🔒 Run proof P6 with `debug/…/proofs/ProofService.kt`, a foreground service of the type "connected
  device", started from a visible page, that beeps every few seconds: with another app open and with the
  screen locked, the sound carries on and the notice shows. Result in `specs/001-brew-app/proofs.md` (R15,
  R27). If the sound stops, the owner is asked before the type "media playback" is tried.
- [ ] T017 Write each proof's result under R23 in `specs/001-brew-app/research.md`, from the measurements in
  `specs/001-brew-app/proofs.md`, and adjust R2, R4, R6, R8 to R10, R12 to R15, R17 and R27, and the
  contracts they touch. Take to the owner any decision that changed.

**Checkpoint**: every proof has a written result, or is marked as waiting for a scale, a person or a tool.
One that waits holds back only the tasks that depend on it: see "Dependencies".

---

## Phase 2: Foundation (blocks every story)

**Purpose**: what every story uses: measuring, the simulated scale, settings and data, the visual system,
the screen checks, and the sound with its voice packs.

**⚠️ CRITICAL**: no story starts before this phase is done.

- [ ] T018 Define the base types (R7): `shared/…/core/measure/Weight.kt`, whole milligrams with the decimals
  the scale sent; `shared/…/core/Clock.kt`, milliseconds that never go backwards, with a manual clock for
  tests and the simulated scale; and `shared/…/core/Tuning.kt`, the one place for the "starting point"
  numbers. With tests.
- [ ] T019 [P] Write numbers for the eye in `shared/…/core/speech/NumberFormat.kt`: the decimals as sent,
  the minus sign, and the decimal mark and the unit that the app's texts give for the language in use, so
  the code never chooses by a language's name (FR-007, FR-031; principle VIII). With tests for both marks,
  negative weights and scales of 0.1 g and 0.01 g.
- [ ] T020 [P] Define the phrase keys in `shared/…/core/speech/PhraseKey.kt`, every one under "Phrases" and
  "Sounds of sensor mode" in alerts-and-voice.md, and the rule for the ear in
  `shared/…/core/speech/SpokenWeight.kt` (R25, FR-027). With tests for the nine spoken weights of
  calculations.md "Required tests".
- [ ] T021 Implement samples and bumps in `shared/…/core/measure/SampleFilter.kt`, as calculations.md
  "Samples" and "Bumps": the screen gets every sample, and decisions get only the accepted ones. With tests:
  a jump that returns changes nothing, and a vessel placed is accepted without a flow (edge case "A bump on
  the scale").
- [ ] T022 Implement the flow in `shared/…/core/measure/Flow.kt` and stability in
  `shared/…/core/measure/Stability.kt` (R8). With tests: steady, accelerating, pulsed and interrupted pours,
  one packet in three lost, 5 and 20 samples per second, the steady cases within 0.2 g/s, and "stable since"
  as the first sample of the run (edge case "Pulsed or very irregular pour").
- [ ] T023 Define the three layers of scale-driver.md in `shared/…/scales/api/`: `WeightSource.kt`,
  `ScaleDriver.kt`, `ScaleTransport.kt`, `ScaleEvents.kt` and `ScaleProfile.kt` (data-model.md →
  `ScaleProfile.key`, `ScaleProfile.brand`, `ScaleProfile.family`, `ScaleProfile.status`,
  `ScaleProfile.capabilities`, `ScaleProfile.scaleDelayMs`, `ScaleProfile.source`).
- [ ] T024 Read and write recorded packets in `shared/…/scales/sim/PacketFile.kt`, in the format of
  scale-driver.md "Recorded packets". With tests, including the refusal of a file that carries an address.
- [ ] T025 Build the simulated scale in `shared/…/scales/sim/SimTransport.kt` and
  `shared/…/scales/sim/PourGenerator.kt`, with a plain reference driver in
  `shared/…/scales/sim/SimDriver.kt`: it implements `ScaleTransport`, replays a recording on the manual
  clock, and generates steady, accelerating, pulsed and interrupted pours, lost packets, a dropped
  connection, a vessel removed, a bump and a scale back at zero. It answers commands and refuses them, as a
  real scale does (principle X). With tests.
- [ ] T026 Turn a driver on a link into a weight source in `shared/…/scales/api/DriverSource.kt`: the
  connection states of data-model.md "States", the arrival stamped by the transport, damaged packets dropped
  and counted, and `LOST` after 1.5 s with no sign of life (FR-005). With tests on the reference driver.
- [ ] T027 Define the settings in `shared/…/data/Settings.kt`, with a `SettingsRepository`, an in-memory one
  for tests, and the DataStore one in `androidApp/…/platform/DataStoreSettings.kt` (data-model.md →
  `Settings.language`, `Settings.theme`, `Settings.textScalePercent`, `Settings.fullBrightness`,
  `Settings.brightnessPercent`, `Settings.alertMode`, `Settings.voice`, `Settings.speakFlow`,
  `Settings.speakFlowEveryMs`, `Settings.spokenNumbers`, `Settings.everyGrams`, `Settings.everySeconds`,
  `Settings.reactionTimeMs`, `Settings.soundDelayMs`, `Settings.vibration`, `Settings.historyEnabled`,
  `Settings.showExperimentalScales`, `Settings.lastScaleId`, `Settings.lastRecipeId`). With tests of every
  default and every limit, and of a language the app does not have, which falls back to the phone's.
- [ ] T028 Set up the database (R16): SQLDelight in `shared/build.gradle.kts`, `shared/…/data/Database.kt`,
  an in-memory database for tests, and the helpers for identifiers, `deletedAt`, "Undo" and the removal
  after 30 days in `shared/…/data/SoftDelete.kt`, as data-model.md "Conventions". The first table is
  `db/KnownScale.sq`, with `shared/…/data/KnownScaleRepository.kt` (data-model.md → `KnownScale.platformId`,
  `KnownScale.profileKey`, `KnownScale.displayName`, `KnownScale.decimals`, `KnownScale.batteryPercent`,
  `KnownScale.lastUsedAt`). With tests.
- [ ] T029 Order the sounds in `shared/…/core/alert/SoundRequest.kt` and
  `shared/…/core/alert/SoundScheduler.kt`, as alerts-and-voice.md "Priority" and "Timing": eight priorities,
  a higher one cutting a lower one at once, a request of priority 5 to 7 dropped when more than 0.5 s late,
  `Stop` never waiting and never dropped, and at most one request waiting (FR-018, FR-026). With tests:
  `Stop` cuts a number and a flow phrase, nothing cuts `Stop`, and a late number is dropped.
- [ ] T030 Create the app's shell: `androidApp/…/MainActivity.kt`, `androidApp/…/AppContainer.kt` with the
  wiring by hand (R2), the routes in `androidApp/…/ui/Navigation.kt`, and `debug/…/DebugWiring.kt`, which
  lets the debug build and the phone tests run on the simulated scale. `test/…/ManifestTest.kt` fails if the
  app asks for the internet or for a permission outside the list of R27, and if the installed app asks for
  the microphone, which only the debug build may have (FR-064).
- [ ] T031 [P] Add Atkinson Hyperlegible Next to `res/font/`, with its licence (SIL OFL 1.1) and its source
  in `docs/licences.md` (R17).
- [ ] T032 Build the single visual system in `androidApp/…/ui/theme/`: `Tokens.kt`, `Color.kt`, `Type.kt`
  and `Theme.kt`, from the starting tokens of screens.md, with both themes following the phone or fixed in
  the app (FR-059), the app's own text size on top of the phone's (FR-058), a focus outline, thick and in
  the text colour, on every control that can take focus (principle III), and no motion when the phone asks
  for less. `test/…/ui/theme/ContrastTest.kt` requires 7:1 for every text token and, in the dark theme, text
  lighter than its background. `test/…/ui/theme/TokenGuardTest.kt` fails when a colour, size or spacing is
  written outside `ui/theme`.
- [ ] T033 Set up the languages (R18): `res/values/strings.xml`, `res/values-pt-rBR/strings.xml`,
  `res/xml/locales_config.xml` and `androidApp/…/platform/AppLanguage.kt`, which follows the phone or fixes
  any language of the app (FR-029, FR-030, FR-031). The list of languages is read from `locales_config.xml`
  and never written in code, so a new language needs no change to the code (principle VIII), and
  `docs/adding-a-language.md` gives the steps. `test/…/StringsParityTest.kt` fails when a text is missing in
  any language or written in code. `test/…/LanguagesTest.kt` fails when the code names a language, and
  proves, with a made-up third language that exists only for the test, that one enters the list and is used.
- [ ] T034 Write the screen checks in `test/…/testing/ScreenChecks.kt`. For any screen, in every language of
  the app and both themes, they check: names, roles, states and reading order through the semantics tree,
  which stands for the screen reader; that every button has text; touch targets; a visible focus on every
  control that can take it; text at 100%, 200% and 300% and a width of 320, with no cut and no sideways
  scroll; a Roborazzi screenshot; and the automatic accessibility checks (R20).
  `test/…/testing/ScreenCoverageTest.kt` fails when a route of `Navigation.kt` has no test that uses them
  (SC-012, FR-056).
- [ ] T035 Build the shared components in `androidApp/…/ui/components/`, as screens.md "The frame":
  `AppFrame.kt` ("Back" with its text, then the title), `MainButton.kt` (a border and no fill),
  `ListCard.kt`, `ResultLine.kt` (the result right below the action, FR-062), `UndoRow.kt`, `EmptyState.kt`,
  `NumberField.kt` (numeric keyboard, comma and point, hint and error above the field) and `TouchGuard.kt`
  (two touches less than 0.4 s apart count as one). With tests in `test/…/ui/components/ComponentsTest.kt`,
  through the screen checks (FR-060, FR-061).
- [ ] T036 Build the big number in `androidApp/…/ui/components/BigNumber.kt`: its size is computed once,
  from the width and the widest value the scale can show, with its decimals and the minus sign; the digits
  have a fixed width; and the unit sits on the same line, smaller (FR-008). With tests: the same size from
  9.9 g to 2000.0 g, in portrait and in landscape.
- [ ] T037 🔒 Build the comparison page in `debug/…/compare/ComparePage.kt`: three font weights, the plain
  and the slashed zero, portrait and landscape, both themes, and the weight reserved for the scale's
  capacity or for three whole digits. The owner chooses on their own phone at full brightness (R17, FR-063).
  Write the choice into `androidApp/…/ui/theme/Tokens.kt` and into
  `specs/001-brew-app/contracts/screens.md`.
- [ ] T038 [P] Write the accessibility reviewer in `.claude/agents/accessibility-reviewer.md`: it reads each
  new or changed screen against principles I to VI, reports each problem with its criterion and its fix,
  edits no code and never starts a screen reader. Its checklist is
  `specs/001-brew-app/checklists/accessibility.md`, in our own words, from WCAG 2.2 AA with AAA contrast and
  the public checklist for NBR 17060 (R21).
- [ ] T039 Write the phone checks in `androidTest/…/testing/PhoneScreenChecks.kt`: they open any route on
  the simulated scale, on the phone, with Compose's own accessibility checks turned on (R20).
- [ ] T040 Build the sound engine in `androidApp/…/audio/SoundEngine.kt` and `androidApp/…/audio/Tones.kt`
  (R12), behind `shared/…/core/alert/SoundOutput.kt`: `AudioTrack` in low-latency mode, clips already
  decoded, the beeps and the continuous tone generated sample by sample, and `Stop` cutting anything in the
  same buffer. With tests of the mixing in `test/…/audio/SoundMixerTest.kt`, and on the phone
  `androidTest/…/audio/SoundDelayTest.kt`: from the request to the sound starting, at most 0.1 s in 95% of
  cases (SC-006).
- [ ] T041 Read voice packs in `androidApp/…/audio/VoicePack.kt`, as alerts-and-voice.md "Voice pack", and
  add the phone's own voice in `androidApp/…/audio/PhoneVoice.kt`, both behind
  `shared/…/core/speech/Voice.kt`. With tests on a tiny pack in `androidApp/src/test/resources/voices/`: a
  missing or unreadable phrase is reported, and never played wrong.
- [ ] T042 Write the pack builder in `tools/voice/build_pack.py`, with the complete phrase lists
  `tools/voice/phrases/en.toml` and `tools/voice/phrases/pt-BR.toml` and the numbers in words in
  `tools/voice/numbers_en.py` and `tools/voice/numbers_pt_br.py`: every key of T020, each one a whole
  recording, written natively (R13, R25, FR-030). A new language brings its own phrase list and its numbers
  in words beside these, and nothing else in the tool changes. The builder refuses a clip with more than 10
  ms of silence at the start, a pack with uneven loudness, or a `Stop` longer than 0.4 s. With tests in
  `tools/voice/tests/`.
- [ ] T043 Build one pack per language, with the voices chosen in T014, into
  `androidApp/src/main/assets/voices/`, each with its licence and source in its `index.json` and in
  `docs/licences.md`. `test/…/audio/VoicePackCoverageTest.kt` fails when any phrase key is missing from any
  pack. The English pack stays provisional until a native speaker hears it (T141).
- [ ] T044 Build the first settings screens in `androidApp/…/ui/screens/settings/`: `SettingsScreen.kt`,
  which lists only the screens that already exist, `TextAndThemeScreen.kt` (FR-058, FR-059) and
  `LanguageScreen.kt`, which offers the phone's language and every language of the app (FR-029). With tests
  through the screen checks.
- [X] T045 [P] Add `LICENSE`, with the text of GPL-3.0, and `LICENSE-EXCEPTION.md`, with the additional
  permission for app stores under section 7, written for this project and marked as a draft until T139
  (R22). Start `docs/licences.md` with the notice of the Spec Kit files kept in the repository. Done on
  2026-12-21, ahead of its phase, because the repository became public that day.
- [ ] T046 Run the accessibility reviewer on the frame, the components and the settings screens, under
  `androidApp/…/ui/components/` and `androidApp/…/ui/screens/settings/`, and fix every finding.
- [ ] T047 🔒 Hold the phone session for the foundation, recorded in
  `specs/001-brew-app/checklists/phone-sessions.md`: the phone tests of this phase pass; with TalkBack on,
  the owner moves through the settings in both languages; then the owner approves the frame and the settings
  screens in both themes (FR-063).

**Checkpoint**: `./gradlew check --offline` passes; on the phone the app opens on its settings, in both
languages and both themes; and the simulated scale pours in the tests.

---

## Phase 3: User Story 1 - See the weight and time from afar (Priority: P1) 🎯 MVP

**Goal**: turn on the scale, open the app and read the weight and the time in huge numbers, for any
weighing.

**Independent Test**: connect to a scale of each supported brand, weigh different objects and read the
weight from a distance, without a magnifier.

- [ ] T048 [US1] Write the driver for Acaia's new family in `shared/…/scales/acaia/AcaiaNewDriver.kt` and
  `shared/…/scales/acaia/AcaiaCodec.kt`, from the sources named in R6, used as a description, and from the
  recordings of T009: weight, timer, battery, the scale's own buttons, the tare and timer commands, and the
  heartbeat. A short, damaged or split packet never becomes a weight. Its encoder for the simulated scale,
  `shared/…/scales/sim/encoders/AcaiaNewEncoder.kt`, reproduces the recordings byte for byte. The profile
  starts as `EXPERIMENTAL`. With every test that scale-driver.md "Required tests" asks of a driver, and
  every message's source in `docs/protocol-sources.md`.
- [ ] T049 [P] [US1] Write the driver for Acaia's old family in `shared/…/scales/acaia/AcaiaOldDriver.kt`,
  with `shared/…/scales/sim/encoders/AcaiaOldEncoder.kt`, the same way. With no scale to record, its test
  packets are built from the sources and marked as such. `EXPERIMENTAL`.
- [ ] T050 [P] [US1] Write the Bookoo driver in `shared/…/scales/bookoo/BookooDriver.kt`, with
  `shared/…/scales/sim/encoders/BookooEncoder.kt`, from the manufacturer's own documents (R6): the weight,
  the XOR checksum, the tare and the timer commands. `EXPERIMENTAL`. With the same tests and sources.
- [ ] T051 [P] [US1] Write the Timemore driver in `shared/…/scales/timemore/TimemoreDriver.kt`, with
  `shared/…/scales/sim/encoders/TimemoreEncoder.kt`, from the manufacturer's published protocol (R6): framed
  messages with CRC-16. If T009 showed that the owner's Black Mirror is an older model, its messages come
  from our own recordings, or the model stays out, with the reason written in `docs/protocol-sources.md`.
  `EXPERIMENTAL`. With the same tests.
- [ ] T052 [US1] List the profiles in `shared/…/scales/ScaleCatalog.kt` and match advertisements in
  `shared/…/scales/ScaleFinder.kt`: the person never says which scale they have, and an experimental profile
  is listed only with "Show experimental scales" on, marked as such (FR-001, FR-002). With tests.
- [ ] T053 [US1] Keep the scale in `shared/…/scales/ScaleSession.kt`: it remembers the scales already used,
  connects to the last one on opening and after a drop, and falls back to a search; with two scales on, it
  picks the last one used (FR-003). It tares and controls the time on command, does it itself by subtracting
  the weight or keeping its own time when the scale answers `NotSupported`, and follows the scale's own
  buttons and what the scale does by itself in its automatic modes (FR-006, R26; edge case "The scale's own
  buttons"). With tests on the simulated scale: reconnection on opening and after a drop, and a dropped
  scale told within 2 s every time (SC-008).
- [ ] T054 [US1] Carry the bytes in `androidApp/…/ble/KableTransport.kt`, which implements `ScaleTransport`
  with Kable (R5), and handle the permission in `androidApp/…/ble/BluetoothPermission.kt`: asked only after
  the app explains why, and `BLOCKED`, with what to do, when it is refused or Bluetooth is off. The address
  is never logged. With tests of the permission's states, and on the phone
  `androidTest/…/ble/RealScaleTest.kt`, skipped when no scale answers.
- [ ] T055 [US1] Build "Connect a scale" in `androidApp/…/ui/screens/connect/ConnectScreen.kt`: why the
  permission is needed, then the request, the search, the list by name and the weight; an experimental scale
  marked, with a warning before connecting; what to check when nothing is found, with "Search again"; and
  how to grant a refused permission, while registration and history keep working (story 1, scenarios 1 and
  8; edge cases "No scale found" and "Permission denied"). With tests through the screen checks.
- [ ] T056 [US1] Build "Scales" in `androidApp/…/ui/screens/settings/ScalesScreen.kt`: the scales already
  used, by name, another one a few touches away, and "Show experimental scales" (FR-002; edge case "Two
  scales on"). With tests.
- [ ] T057 [US1] Keep the screen on and control its brightness in `androidApp/…/platform/ScreenControl.kt`,
  with the setting in `androidApp/…/ui/screens/settings/BrightnessScreen.kt`: full brightness by default in
  the dark theme and the phone's own in the light theme, an intensity, the previous brightness back on
  leaving, and a notice before the brew when battery saver limits it (FR-011, FR-012; story 1, scenario 5).
  With tests, and on the phone `androidTest/…/platform/ScreenControlTest.kt`.
- [ ] T058 [US1] Say the weight and the time on request in `shared/…/core/speech/Listen.kt`: the weight by
  the rule for the ear of T020, then the time as minutes and seconds, as alerts-and-voice.md "Results and
  Listen" (story 1, scenario 7). With tests.
- [ ] T059 [US1] Build "Weigh" in `androidApp/…/ui/screens/weigh/WeighScreen.kt`, with its state holder: the
  scale's state and battery in words (FR-004); the weight as the largest element, exactly as the scale sent
  it, and the time as the second (FR-007, FR-008; story 1, scenarios 3 and 4); "Tare", "Listen" and the
  time's start, stop and reset, always in the same place (FR-013); a tare confirmed on screen and by the
  word `Tared` (R10); "No scale" in place of the weight, with its sound, within 2 s, and the scale's return
  said too (FR-005; story 1, scenario 6); a notice when the scale is in ounces; portrait and landscape
  (FR-010); the screen kept on and bright (T057). The weight and the time are never announced on their own
  (FR-057). With tests through the screen checks, and the extra checks screens.md asks of the brew screen.
- [ ] T060 [US1] Build "Home" in `androidApp/…/ui/screens/home/HomeScreen.kt`: the scale's state in words,
  "Weigh" and "Settings", and the scale connecting by itself on opening, with no touch (story 1, scenario
  2). Other entries arrive with their screens. With tests.
- [ ] T061 [US1] Measure on the phone, in `androidTest/…/DelayToScreenTest.kt`, with the simulated scale:
  from a weight arriving to the number on screen, at most 0.1 s in 95% of cases (SC-006).
- [ ] T062 [US1] Run the accessibility reviewer on this story's screens, under
  `androidApp/…/ui/screens/connect/`, `androidApp/…/ui/screens/weigh/`, `androidApp/…/ui/screens/home/` and
  `androidApp/…/ui/screens/settings/`, and fix every finding.
- [ ] T063 [US8] 🔒 Hold the phone session for story 1, recorded in
  `specs/001-brew-app/checklists/phone-sessions.md`, with real scales, in English and in Portuguese: the
  phone tests of this phase pass; with TalkBack on and the screen covered, the owner connects a scale and
  hears the weight with "Listen", and the changing weight is never announced on its own (story 8, scenarios
  1 and 3); the owner does scenario 1 of quickstart.md, timing the first use (SC-002) and reading the weight
  at brewing distance without a magnifier, 10 of 10 (SC-003); then approves each new screen in both themes
  (FR-063, SC-015).

**Checkpoint**: the app reads a real scale in huge numbers and says the weight on request. It is already
useful for any weighing.

---

## Phase 4: User Story 2 - Stop at the right target (Priority: P1)

**Goal**: pick a target in grams and be alerted before it, so the pour or the espresso stops on target.

**Independent Test**: with the simulated scale and with real water, pour up to 160 g and check the moment of
the alert and the final weight.

- [ ] T064 [US2] Compute the alert point in `shared/…/core/alert/EarlyAlert.kt`, as calculations.md "Early
  alert": recomputed at every accepted sample, fired once per target, and at once when the target is already
  passed, with by how much (FR-015). With tests on the spec's numbers: 152.8 g, 156.4 g, 31.2 g, and a
  higher reaction time bringing the alert earlier (story 2, scenarios 1, 2, 3 and 5).
- [ ] T065 [P] [US2] Add methods: `shared/…/core/recipe/Method.kt`, `db/Method.sq` and
  `shared/…/data/MethodRepository.kt` (data-model.md → `Method.name`, `Method.kind`, `Method.timerStart`,
  `Method.afterStopMg`, `Method.builtInKey`, `Method.deletedAt`). The four ready-made methods are created on
  first use, with their names from the app's texts (FR-038). With tests.
- [ ] T066 [US2] Notice a pour's start and end in `shared/…/core/brew/PourDetector.kt`, as brew-engine.md "A
  pour": the start is the first sample of the rise, and the end is the "stable since" moment, not the moment
  the rule noticed (FR-040). With tests.
- [ ] T067 [US2] Write the brew engine for one target in `shared/…/core/brew/BrewEngine.kt` and
  `shared/…/core/brew/BrewState.kt`, as brew-engine.md "Starting", "A pour" and "Touches": "Start" tares
  only when the scale is not at zero, with the weight stable, and confirms the zero; for a pour it then asks
  for "go"; the time starts at the touch or at the first water, as the method says, or follows the scale's
  own timer when the scale runs one (FR-045, FR-046, R26); at the alert point it asks for "stop"; "Stop"
  ends the brew; "Tare" keeps the target matching the scale; and a target already passed gets "stop" at
  once. With tests on the simulated scale for story 2, scenarios 1, 2 and 5, the edge case "Target already
  passed", and "Start" with the scale already at zero, which sends no tare.
- [ ] T068 [US2] Add espresso to the engine in `shared/…/core/brew/EspressoEnd.kt`, as brew-engine.md
  "Espresso": the time stops at the touch, in the app or on the scale, or at a sharp fall of the flow, armed
  only after the alert or half the target; a slow fall never stops it; the final weight is taken when the
  dripping ends; the scale's own automatic timer is followed, in its start and in its stop; there is no
  "go"; and when coffee falls before the zero is confirmed, the engine subtracts the weight it saw at
  "Start" (FR-046, R26). With tests: story 2, scenarios 3 and 6, a sharp fall, a slow fall, a pause in
  pre-infusion, a scale that tares and times by itself, and the edge case "A very slow espresso".
- [ ] T069 [US2] Measure what still falls in `shared/…/core/brew/AfterStop.kt`: the final weight minus the
  weight when the pump stopped, kept with the method, and a proposal from the middle of the last three,
  which changes nothing unless the person accepts (FR-017; data-model.md → `Method.afterStopMeasuredMg`).
  With tests for story 2, scenario 4.
- [ ] T070 [P] [US2] Gather what must be said before a brew in `shared/…/core/brew/BeforeBrew.kt`, as
  brew-engine.md "Before the brew": what the scale cannot do on command and the app will do itself (FR-006);
  a scale in ounces, which gets no target until it is in grams; a scale battery at 20% or less; and the
  notices that other parts hand over: brightness limited by battery saver, from T057, and later the voice
  and the volume, from T086. Nothing is asked once the brew starts (FR-014). With tests for the edge cases
  "A scale that cannot tare or time on command", "Scale in ounces" and "Low scale battery".
- [ ] T071 [US2] Keep each brew: `shared/…/core/brew/BrewRecord.kt`, `db/Brew.sq` and
  `shared/…/data/BrewRepository.kt` (data-model.md → `Brew.startedAt`, `Brew.endedAt`, `Brew.kind`,
  `Brew.methodSnapshot`, `Brew.doseMg`, `Brew.totalMg`, `Brew.targetMg`, `Brew.finalWeightMg`,
  `Brew.durationMs`, `Brew.afterStopMeasuredMg`, `Brew.scaleLabel`, `Brew.weightSource`, `Brew.alertMode`,
  `Brew.interrupted`, `Brew.samples`, `Brew.deletedAt`). A brew with a target is saved by itself at its end,
  only on the device (FR-053). With the storage full, the brew carries on and the screen says it will not be
  saved. With tests, including that no address is ever kept in a brew.
- [ ] T072 [US2] Turn what the engine reports into sound requests in `shared/…/core/alert/Announcer.kt`:
  `Go`, `Stop`, `NoScale`, `ScaleBack`, `Tared` when the person touches "Tare", and the final weight and
  time at the end of every brew (FR-025). When the app tares, what is heard is `Go`, and the screen shows
  that it tared; in espresso there is no `Go` (R10). `Stop` may come with vibration, in
  `androidApp/…/platform/Vibration.kt`, when the person turns it on (FR-019). With tests, including that a
  tare by the engine is heard as `Go` alone and one by the person's touch as `Tared`.
- [ ] T073 [US2] Run the brew in a foreground service: `androidApp/…/brew/BrewService.kt` and
  `androidApp/…/brew/BrewController.kt` (R15), of the type P6 confirmed (R27). It starts at "Start", while
  the app is visible, and owns the scale, the clock, the engine and the sound. The screen only shows what
  the service holds, so rotating the phone or leaving the screen does not touch the brew (FR-047). The
  permission for its notice is asked before the brew, never during (FR-014). With tests, and on the phone
  `androidTest/…/brew/BackgroundBrewTest.kt`: the alerts still sound under another app and with the screen
  locked.
- [ ] T074 [US2] Build "Set a target" in `androidApp/…/ui/screens/brew/SetTargetScreen.kt`, reached from
  "Weigh": the target in grams and the method, with the last one used offered first; zero, a negative number
  or more than the scale holds is refused, with the reason. The notices of T070 show in
  `androidApp/…/ui/screens/brew/BeforeBrewScreen.kt`, only when there is something to say, with "Start".
  With tests.
- [ ] T075 [US2] Build "Brew" in `androidApp/…/ui/screens/brew/BrewScreen.kt`, with its state holder, as
  screens.md "Brew screen": the scale's state in words (FR-004), the step line with the word of the moment,
  which includes "Tared" at every tare, **STOP** as a large word (FR-019), the weight, the time, and the
  thick bar up to the target with a mark at the alert point (FR-009); "Stop", "Tare" and "Listen" in fixed
  places, with the places of the alert mode, "Next step" and "Show graph" reserved from now, so no button
  ever moves (FR-013); portrait and landscape (FR-010); the screen on and bright (FR-011, FR-012); no
  question, permission or update here (FR-014); and the weight never announced on its own (FR-057). With
  tests through the screen checks, and the extra checks screens.md asks of the brew screen.
- [ ] T076 [US2] Build "Brew result" in `androidApp/…/ui/screens/brew/BrewResultScreen.kt`: the final weight
  and time, shown and spoken (FR-025); for espresso, what still fell and the offer to use that value from
  then on, which changes nothing without the person's choice (story 2, scenarios 4 and 6); and "Done". With
  tests.
- [ ] T077 [US2] Start "Alerts and voice" in `androidApp/…/ui/screens/settings/AlertsAndVoiceScreen.kt`: the
  reaction time, from 0 to 3 s in steps of 0.1, and the vibration (FR-016). With tests, including story 2,
  scenario 5.
- [ ] T078 [US2] Check the alert's timing in
  `shared/src/commonTest/kotlin/app/idiccoffeebrew/core/alert/AlertTimingTest.kt`: for every kind of
  generated pour, and every driver of the catalog at its own packet rate, the alert comes within 0.2 s of
  the computed moment (SC-007).
- [ ] T079 [US2] Measure on the phone, in `androidTest/…/DelayToAlertTest.kt`, with the simulated scale:
  from a weight arriving to the alert starting to play, at most 0.1 s in 95% of cases (SC-006).
- [ ] T080 [US2] Run the accessibility reviewer on this story's screens, under
  `androidApp/…/ui/screens/brew/` and `androidApp/…/ui/screens/settings/`, and fix every finding.
- [ ] T081 [US8] 🔒 Hold the phone session for story 2, recorded in
  `specs/001-brew-app/checklists/phone-sessions.md`, in both languages: the phone tests of this phase pass;
  with TalkBack on and the screen covered, the owner sets a target, pours and hears "stop" on time (story 8,
  scenario 2); with real water, ten pours to 160 g end within 3 g in nine, after adjusting the reaction time
  (SC-004), and after three espressos the next five end within 2 g in four (SC-005), as scenarios 2 and 3 of
  quickstart.md; then the owner approves each new screen in both themes (FR-063, SC-015).

**Checkpoint**: one target, alerted before it, by a word and on screen.

---

## Phase 5: User Story 3 - Choose how to be alerted (Priority: P1)

**Goal**: choose between spoken mode and parking-sensor mode, and switch mid-brew with one touch.

**Independent Test**: do the same pour in both modes, switching halfway, with eyes closed, in each language.

- [ ] T082 [P] [US3] Decide when the target is spoken in `shared/…/core/alert/SpokenTarget.kt`, as
  calculations.md "Spoken target": only if it finishes before the alert point; otherwise only "stop", on
  time. With tests for story 3, scenarios 1 and 2.
- [ ] T083 [P] [US3] Compute the sensor beeps in `shared/…/core/alert/SensorBeeps.kt`, as calculations.md
  "Sensor beeps": they follow the grams left to the alert point, speed up, become a continuous tone at the
  alert, and never slow down while the distance shrinks (FR-021). With tests for story 3, scenario 3.
- [ ] T084 [US3] Give the announcer its two modes in `shared/…/core/alert/Announcer.kt`, as
  alerts-and-voice.md "Two modes" and "Spoken numbers and flow": spoken mode, with short phrases and no
  beeps (FR-020); sensor mode, with beeps, a sound of its own for each of "switch", "go", "slower" and
  "faster", no words for the brew's alerts, and each notice of trouble as the attention sound and then its
  words (FR-021); the final weight and time spoken in both; a mode switched mid-brew used by the very next
  request (SC-018) and remembered (FR-022); and spoken numbers and the flow, both off by default (FR-023,
  FR-024). With tests for story 3, scenarios 4, 5 and 6, for a pour too fast for both phrases, for each
  notice of trouble in sensor mode, and that the target and the spoken numbers never use `GramsTenths`.
- [ ] T085 [US3] Generate the sensor sounds in `androidApp/…/audio/Tones.kt`: five short sounds, unlike each
  other in rhythm and pitch, with no sample from elsewhere. Before "Start", `androidApp/…/audio/Preload.kt`
  keeps decoded the five brew words, the four notices of trouble, every target of the brew and the spoken
  numbers the settings will need, as alerts-and-voice.md "Before the brew". With tests.
- [ ] T086 [US3] Choose the voice in `androidApp/…/audio/VoiceChooser.kt`: for each language, a voice pack
  or the phone's voice, with a sample first (FR-028). When the pack lacks a phrase or cannot be read, the
  phone's voice is used and the person is told before the brew; with no voice at all, the app suggests
  sensor mode; and a volume at minimum is said before the brew too (story 3, scenario 7; edge case "Natural
  voice unavailable"). These join the notices of T070. With tests.
- [ ] T087 [US3] Add the alert mode to "Brew", in `androidApp/…/ui/screens/brew/BrewScreen.kt`: one touch,
  in its reserved place, with the present mode in words (FR-013). The screen says what the sound says, as
  alerts-and-voice.md "The screen says the same": the bar fills up to the mark as the beeps speed up, and
  each word appears on the step line (FR-060). With tests that every sound has its equivalent on screen.
- [ ] T088 [US3] Complete "Alerts and voice" in `androidApp/…/ui/screens/settings/AlertsAndVoiceScreen.kt`:
  the mode; the voice for each language, with "Hear a sample"; each sensor sound, to listen to; spoken
  numbers and the flow, with their intervals; and the sound delay for each kind of output (edge case
  "Wireless earphones"). With tests.
- [ ] T089 [US3] Follow the output in use in `androidApp/…/audio/OutputWatcher.kt`: the early alert uses the
  sound delay of the speaker, of wired earphones or of Bluetooth earphones, and changes with them mid-brew;
  music is lowered during an alert and comes back; and during a call the app does not speak, while the
  screen shows every alert (edge cases "Music playing" and "A call mid-brew"). With tests, and on the phone
  `androidTest/…/audio/OutputsTest.kt`.
- [ ] T090 [US3] Run the accessibility reviewer on the screens this story changed, under
  `androidApp/…/ui/screens/brew/` and `androidApp/…/ui/screens/settings/`, and fix every finding.
- [ ] T091 [US8] 🔒 Hold the phone session for story 3, recorded in
  `specs/001-brew-app/checklists/phone-sessions.md`, in both languages: the phone tests of this phase pass;
  the owner does the same pour in spoken and in sensor mode with eyes closed, switching halfway with one
  touch, as scenario 4 of quickstart.md (SC-018), and tells the four sensor sounds apart in 9 of 10 tries
  after hearing them once (SC-019); with TalkBack on, "stop" is heard on time and the two voices do not
  overlap, in both modes (story 8, scenario 2); then the owner approves each new or changed screen in both
  themes (FR-063, SC-015).

**Checkpoint**: stories 1, 2 and 3 work together, and the app serves any weighing and any single target.
Stop here, use it with real coffee and tune the starting points before going on.

---

## Phase 6: User Story 5 - Register methods and recipes (Priority: P2)

**Goal**: register one's own methods and recipes, one question at a time, in large text. It comes before
story 4, which needs a recipe to follow.

**Independent Test**: register the OXO and V60 recipes of story 4 from scratch, with text at 200%.

- [ ] T092 [US5] Add recipes and steps: `shared/…/core/recipe/Recipe.kt`, `shared/…/core/recipe/Step.kt`,
  `db/Recipe.sq` and `shared/…/data/RecipeRepository.kt` (data-model.md → `Recipe.name`, `Recipe.methodId`,
  `Recipe.doseMg`, `Recipe.totalMg`, `Recipe.steps`, `Recipe.deletedAt`, `Step.position`, `Step.amountMg`,
  `Step.pourDurationMs`, `Step.pauseMs`, `Step.pauseFrom`, `Step.vesselChange`). Create, edit, copy and
  delete, with undo (FR-032 to FR-035). With tests, including story 5, scenario 5.
- [ ] T093 [P] [US5] Validate a recipe in `shared/…/core/recipe/RecipeValidation.kt`: one without steps,
  with a zero or negative amount, or above what the scale holds is refused, with the reason; steps that do
  not add up to the total give the difference, and the person fixes it or saves as it is (FR-037; story 5,
  scenario 4). Find names in `shared/…/core/recipe/NameMatch.kt`, as screens.md "Finding by name": any word
  typed that begins a word of the name, whatever the capitals and accents, with no word of any language in
  the rule (principles V and VIII). With tests for both.
- [ ] T094 [P] [US5] Compute equal pours in `shared/…/core/recipe/EqualPours.kt` and the targets in
  `shared/…/core/recipe/Targets.kt`, as calculations.md "Equal pours" and "Targets" (FR-036, FR-042). With
  tests on the spec's numbers: five steps of 50 g with targets from 100 to 300 g, and three pours shown as
  133.3 g, 216.7 g and 300 g (story 5, scenarios 2 and 3).
- [ ] T095 [P] [US5] Draw the four method illustrations: the sources in `design/illustrations/` and the
  drawables in `res/drawable/`, original, in one stroke style, taking the theme's colour so they read on
  black and on white, with nothing copied or traced from a manufacturer (FR-038, R19). Their licence goes
  into `docs/licences.md`. `test/…/ui/IllustrationsTest.kt` checks that each ready-made method has its own.
- [ ] T096 [US5] Build "Methods" and "Edit method" in `androidApp/…/ui/screens/methods/MethodsScreen.kt` and
  `androidApp/…/ui/screens/methods/EditMethodScreen.kt`: registered one question per screen, as screens.md
  "Registration in steps": the name, with the methods that already exist listed under it as it is typed, the
  kind, when the time starts, what still falls and the illustration (data-model.md → `Method.illustration`);
  create, edit, copy and delete with undo, saying how many recipes use a method before it is deleted, and
  those recipes keep working (FR-032). Each machine keeps its own "what still falls" (story 5, scenario 6).
  An illustration is decorative for the screen reader: the name beside it is what is read (story 8, scenario
  4). With tests, including story 5, scenario 7.
- [ ] T097 [US5] Build "Recipes" and "Recipe" in `androidApp/…/ui/screens/recipes/RecipesScreen.kt` and
  `androidApp/…/ui/screens/recipes/RecipeScreen.kt`: the list, with "Methods" one touch away, what to do
  when it is empty, and "Find" above it when there are more than 7 recipes, which narrows the list by T093's
  rule, says how many were found and, when none is, offers to clear the field (edge case "A long list of
  recipes"); one recipe with "Edit", "Copy" and "Delete"; and "Undo" in the deleted item's place until the
  person leaves. A very long name wraps (edge cases "A very long recipe name" and "Empty list"). With tests.
- [ ] T098 [US5] Build the registration in steps in
  `androidApp/…/ui/screens/recipes/editor/RecipeEditor.kt`, as screens.md "Registration in steps": one
  question per screen with "Step N of M", "Previous" keeping what was typed, the recipes that already exist
  listed under the name as it is typed, one touch opening one of them (edge case "A name like one that
  already exists"), the "equal pours" shortcut, and a review of everything before "Save", with the
  difference when the steps do not add up (FR-033, FR-034, FR-035, FR-037). With tests for story 5,
  scenarios 1 to 4.
- [ ] T099 [US5] Run the accessibility reviewer on this story's screens, under
  `androidApp/…/ui/screens/methods/` and `androidApp/…/ui/screens/recipes/`, and fix every finding.
- [ ] T100 [US8] 🔒 Hold the phone session for story 5, recorded in
  `specs/001-brew-app/checklists/phone-sessions.md`: the phone tests of this phase pass; with text at 200%,
  the owner registers the V60 recipe of story 4 in under 2 minutes (SC-010), and then the OXO recipe, as
  scenario 6 of quickstart.md; with TalkBack on and the screen covered, the owner registers a recipe in each
  language, and no illustration is read twice (story 8, scenarios 3 and 4); then the owner approves each new
  screen and the illustrations in both themes (FR-063, SC-015).

**Checkpoint**: the OXO and V60 recipes exist in the app, ready for story 4.

---

## Phase 7: User Story 4 - Follow a recipe in steps (Priority: P2)

**Goal**: start a recipe and be led through its steps like a metronome, without touching the phone.

**Independent Test**: brew the OXO and V60 recipes from start to end, without touching the phone after
starting.

- [ ] T101 [US4] Decide the end of a step in `shared/…/core/brew/StepRules.kt`, as brew-engine.md "The end
  of a step": stable and past the target, or within 10% of the step's amount; a short stop before that ends
  nothing; and the next target never moves (FR-041, FR-042). With tests for story 4, scenarios 5 and 6.
- [ ] T102 [US4] Count the pauses in `shared/…/core/brew/Pauses.kt`, as brew-engine.md "After a step": from
  the end of the pour or from the start of the step, then "go"; water before "go" is accepted (FR-035,
  FR-040). With tests for story 4, scenario 3, both ways of counting, and the edge case "Pouring before go".
- [ ] T103 [US4] Handle a vessel change in `shared/…/core/brew/VesselChange.kt`, as brew-engine.md "A vessel
  change": "switch", the weight leaving and settling, the tare by itself or the subtraction, the zero
  confirmed, and only then "go", with the targets starting again from zero (FR-043). With water before the
  zero is confirmed, the app says it did not tare and the screen shows "Tare". With tests for story 4,
  scenario 1, and the edge case "Water poured before the tare finishes".
- [ ] T104 [P] [US4] Judge the pace in `shared/…/core/alert/Pace.kt`, as calculations.md "Pace": more than
  25% off for 2 s, at most once per pour (FR-044). With tests for story 4, scenario 4.
- [ ] T105 [US4] Run a whole recipe in `shared/…/core/brew/BrewEngine.kt`: the steps in order, from the
  copies of the recipe and the method; "Next step" ending the present step, with two touches in a row
  counting as one; "Stop" with steps left saving the brew as interrupted; and the step log (data-model.md →
  `Brew.recipeSnapshot`, `Brew.stepLog`). The announcer in `shared/…/core/alert/Announcer.kt` gains
  `Switch`, `Slower` and `Faster`, in both modes, and `NotTared`. With tests on the simulated scale, for
  every profile of the catalog: story 4, scenario 2; the OXO and V60 recipes from start to end with no touch
  after "Start" (SC-009); and a double touch on "Next step" skipping one step, not two (edge case "Two
  touches in a row by mistake").
- [ ] T106 [US4] Handle trouble mid-brew in `shared/…/core/brew/Trouble.kt`, as brew-engine.md "Trouble": a
  vessel removed shows the negative weight, with no alert and no end of step; with no scale, the time and
  the step carry on, and the brew continues when the scale is back (story 4, scenario 8); a scale back at
  zero after a drop is said as `ScaleZeroed` and suspends the target alerts until the person chooses
  "Continue from…" or "End"; and a scale that tares by itself is followed as a tare, never as trouble (R26).
  With tests for every item, and the edge cases "Vessel removed" and "A scale that comes back zeroed".
- [ ] T107 [US4] Make a brew survive the app being closed: `db/BrewInProgress.sq` and
  `shared/…/data/BrewInProgressStore.kt` (data-model.md → `BrewInProgress.brewId`,
  `BrewInProgress.methodSnapshot`, `BrewInProgress.recipeSnapshot`, `BrewInProgress.vesselSnapshot`,
  `BrewInProgress.alertMode`, `BrewInProgress.stepIndex`, `BrewInProgress.phase`,
  `BrewInProgress.tareOffsetMg`, `BrewInProgress.startedAt`, `BrewInProgress.elapsedMs`,
  `BrewInProgress.samples`, `BrewInProgress.updatedAt`), written at every change of step or phase. On
  opening, the app offers to continue or to end the brew, and ending saves it as interrupted. With tests:
  closed and reopened mid-brew, the same step, the time continued and what was measured before the close
  still in the graph (edge case "App closed or phone restarted").
- [ ] T108 [US4] Show a recipe on "Brew", in `androidApp/…/ui/screens/brew/BrewScreen.kt`: "Step 2 of 6, up
  to 100 g"; the words "Switch", "Tared", "Go", "Slower" and "Faster" on the step line, with "Tared. Go"
  when "go" follows a tare; "Next step" in its reserved place (FR-013); "Tare" offered when the app could
  not tare; and the choice when the scale comes back at zero. With tests through the screen checks, in every
  state.
- [ ] T109 [US4] Start a recipe from "Home" and from "Recipe", in
  `androidApp/…/ui/screens/home/HomeScreen.kt` and `androidApp/…/ui/screens/recipes/RecipeScreen.kt`: the
  first screen brings the last recipe used, ready to start, and the offer to continue a brew found in
  progress (FR-039; data-model.md → `Recipe.lastUsedAt`). With tests: from opening the app to starting the
  last recipe, at most 2 touches (SC-001).
- [ ] T110 [US4] Prove on the phone, in `androidTest/…/brew/CarryOnTest.kt`, with the simulated scale, that
  a brew carries on: under another app, through a rotation, and when the language is changed, with every
  text and phrase switching without restarting the brew (story 4, scenario 7; FR-047; edge case "Language
  changed").
- [ ] T111 [US4] Run the accessibility reviewer on the screens this story changed, under
  `androidApp/…/ui/screens/brew/`, `androidApp/…/ui/screens/home/` and `androidApp/…/ui/screens/recipes/`,
  and fix every finding.
- [ ] T112 [US8] 🔒 Hold the phone session for story 4, recorded in
  `specs/001-brew-app/checklists/phone-sessions.md`: the phone tests of this phase pass; with real water,
  the owner brews the OXO and V60 recipes from start to end without touching the phone, and answers a call
  in the middle, as scenario 5 of quickstart.md; the count of SC-009, nine of ten brews with no touch after
  starting, begins here in the same file and closes in T144; with TalkBack on and the screen covered, the
  owner picks a recipe and brews by ear alone, in each language; then the owner approves each new or changed
  screen in both themes (FR-063, SC-015).

**Checkpoint**: the daily pour-over works from start to end.

---

## Phase 8: User Story 6 - Know the weight of the drink (Priority: P2)

**Goal**: register each vessel once and get the drink's weight with no mental arithmetic.

**Independent Test**: register a carafe, brew, place the carafe with the drink on the scale and compare the
app's drink weight with the scale's reading minus the carafe's weight.

- [ ] T113 [US6] Add vessels: `shared/…/core/recipe/Vessel.kt`, `db/Vessel.sq` and
  `shared/…/data/VesselRepository.kt` (data-model.md → `Vessel.name`, `Vessel.emptyWeightMg`,
  `Vessel.decimals`, `Vessel.deletedAt`). Register, edit and delete, with undo; an empty weight of zero,
  negative or above the scale's capacity is refused, with the reason (FR-048). With tests.
- [ ] T114 [P] [US6] Compute the drink's weight and the suggestion in `shared/…/core/brew/DrinkWeight.kt`,
  as calculations.md "Vessels": the reading minus the vessel's empty weight (FR-050), and a vessel suggested
  only when a stable reading is within 1 g of exactly one, never switched by itself (FR-052). With tests:
  572.5 g − 312.0 g = 260.5 g, the result matching to the scale's resolution (SC-016), and the edge case
  "Two vessels of similar weight".
- [ ] T115 [US6] Keep the tare ledger in `shared/…/core/brew/TareLedger.kt`, as brew-engine.md "The tare
  ledger": every tare of the brew, the stable weight before it, and how the app knows; when the present zero
  already includes the vessel, nothing is subtracted (FR-051). With tests: tared by the app, by the scale's
  button, inferred, and not tared (story 6, scenario 4).
- [ ] T116 [US6] Build "Vessels" and "Edit vessel" in `androidApp/…/ui/screens/vessels/VesselsScreen.kt` and
  `androidApp/…/ui/screens/vessels/EditVesselScreen.kt`: one question per screen, as screens.md
  "Registration in steps": the name, typed or dictated with the phone's keyboard, with the vessels that
  already exist listed under it as it is typed; then "Save weight" from a stable reading, or the weight
  typed on the numeric keyboard; the saved weight shown in a big number and spoken by the rule for the ear;
  and the request to weigh it dry (FR-049; story 6, scenario 1; edge case "Wet vessel"). With tests.
- [ ] T117 [US6] Build "Drink weight" in `androidApp/…/ui/screens/drink/DrinkWeightScreen.kt`, one touch
  away from "Brew result": the vessel, the reading and the drink's weight in a big number, spoken (FR-050;
  story 6, scenario 2). A recipe may name its vessel, asked in the registration and used without a question
  (story 6, scenario 3; data-model.md → `Recipe.vesselId`, `Brew.vesselSnapshot`). With no vessel chosen,
  the app asks which, or shows the gross weight as such. A suggestion reads "looks like the glass carafe"
  and never switches by itself (story 6, scenario 5). The drink's weight is kept with the brew (story 6,
  scenario 6; data-model.md → `Brew.drinkWeightMg`). With tests, including "Subtract the vessel" one touch
  away when the tare was only inferred.
- [ ] T118 [US6] Run the accessibility reviewer on this story's screens, under
  `androidApp/…/ui/screens/vessels/` and `androidApp/…/ui/screens/drink/`, and fix every finding.
- [ ] T119 [US8] Do stories 1 to 6 by the semantics tree alone in `test/…/WithoutSeeingTest.kt`, on the
  simulated scale, in each language: connect, register a recipe and a vessel, brew and weigh the drink,
  finding every control by its name, role and state, in the order it appears (story 8, scenario 3; FR-056).
- [ ] T120 [US8] 🔒 Hold the phone session for story 6, recorded in
  `specs/001-brew-app/checklists/phone-sessions.md`, in both languages: the phone tests of this phase pass;
  the owner does scenario 7 of quickstart.md: from placing the vessel with the drink to hearing its weight,
  one touch (SC-016), a dose of about 18 g said with its tenth, and a drink above 100 g said in whole grams
  (R25); the same with TalkBack on and the screen covered; then the owner approves each new screen in both
  themes (FR-063, SC-015).

**Checkpoint**: stories 1 to 6 work, by eye and by ear.

---

## Phase 9: User Story 7 - Review what happened (Priority: P3)

**Goal**: see how each brew went, with the weight and flow graph and the summary in words.

**Independent Test**: do two brews, open the history, compare them, delete one and undo.

- [ ] T121 [P] [US7] Write the summary in words in `shared/…/core/brew/BrewSummary.kt`: the final weight and
  time, the average flow, and the highest flow and when it happened (FR-055). With tests.
- [ ] T122 [US7] Add the history's rules to `shared/…/data/BrewRepository.kt`: the list by date; a brew
  deleted, with undo; all deleted at once, after a confirmation; and nothing saved while the history is off
  (FR-054). An old brew shows the recipe as it was that day (story 7, scenario 4). With tests, including
  story 7, scenario 5.
- [ ] T123 [P] [US7] Draw the graph in `androidApp/…/ui/components/BrewGraph.kt`: weight and flow, one line
  solid and one dashed, each with its label, never told apart by colour alone, and described to the screen
  reader by the summary in words (FR-055, FR-060). With tests.
- [ ] T124 [US7] Build "History", "Brew detail" and the history's settings in
  `androidApp/…/ui/screens/history/HistoryScreen.kt`, `androidApp/…/ui/screens/history/BrewDetailScreen.kt`
  and `androidApp/…/ui/screens/settings/HistorySettingsScreen.kt`: the list with date, method, recipe,
  weight and time; the summary in words, then the graph; "Delete" with "Undo"; the history turned on or off;
  and "Delete all", with its confirmation. With tests for story 7, scenarios 1, 2 and 4.
- [ ] T125 [US7] Add "Show graph" to "Brew", in `androidApp/…/ui/screens/brew/BrewScreen.kt`, in its
  reserved place: the graph opens without hiding the weight, and the alerts carry on (story 7, scenario 3).
  With tests.
- [ ] T126 [US7] Run the accessibility reviewer on this story's screens, under
  `androidApp/…/ui/screens/history/`, `androidApp/…/ui/screens/brew/` and
  `androidApp/…/ui/screens/settings/`, and fix every finding.
- [ ] T127 [US8] 🔒 Hold the phone session for story 7, recorded in
  `specs/001-brew-app/checklists/phone-sessions.md`, in both languages: the phone tests of this phase pass;
  the owner does scenario 8 of quickstart.md; with TalkBack on and the screen covered, the owner hears how a
  brew went from the summary in words, without the graph; then the owner approves each new or changed screen
  in both themes (FR-063, SC-015).

**Checkpoint**: each brew can be reviewed, deleted and brought back.

---

## Phase 10: User Story 9 - Keep a copy of the recipes (Priority: P3)

**Goal**: save methods, recipes, vessels and history to a file and bring it all back, on the same phone or
another.

**Independent Test**: save the copy, delete everything, bring it back and compare.

- [ ] T128 [US9] Write the copy in `shared/…/data/copy/CopyFormat.kt` and
  `shared/…/data/copy/CopyExport.kt`, as backup-file.md "The file" and "What never goes into the file"
  (FR-065). With tests: no Bluetooth address, no setting and no deleted item in a saved file.
- [ ] T129 [US9] Bring a copy back in `shared/…/data/copy/CopyImport.kt`, as backup-file.md "Bringing a copy
  back", "Versions" and "Limits": the whole file checked first, and nothing changed when anything is wrong;
  what the file has, then the person's choice; and a different content under the same identifier or name
  kept beside the existing one, labelled, never overwriting it. With every test under "Required tests" in
  backup-file.md (SC-014; story 9, scenarios 1 to 3).
- [ ] T130 [US9] Build "Copy" in `androidApp/…/ui/screens/settings/CopyScreen.kt`, with the system's file
  picker in `androidApp/…/platform/CopyFiles.kt` and no storage permission: "Save a copy", after saying the
  file is not encrypted, and "Bring a copy back", with what the file has, the person's choice and the result
  in numbers. With tests.
- [ ] T131 [US9] Run the accessibility reviewer on "Copy", in
  `androidApp/…/ui/screens/settings/CopyScreen.kt`, and fix every finding.
- [ ] T132 [US8] 🔒 Hold the phone session for story 9, recorded in
  `specs/001-brew-app/checklists/phone-sessions.md`, in both languages: the phone tests of this phase pass;
  the owner does scenario 10 of quickstart.md, also with TalkBack on and the screen covered; then the owner
  approves the new screen in both themes (FR-063, SC-015).

**Checkpoint**: every story of the spec works.

---

## Phase 11: Real scales, people and publication

**Purpose**: what closes the first version: each brand on a real scale, the people who must try the app, the
licences and the publication.

- [ ] T133 Keep the packet recorder and the delay meter for testers, in `debug/…/tools/RecorderScreen.kt`
  and `debug/…/tools/DelayMeterScreen.kt`, in both languages and through the screen checks, and remove the
  other proof pages under `debug/…/proofs/` (R23).
- [ ] T134 [P] Build "About" in `androidApp/…/ui/screens/settings/AboutScreen.kt`: the app's licence; the
  credits for the voices, the typeface and the illustrations; the libraries that ship with the app, each
  with its licence's text, as `docs/licences.md` lists them; and the note that brand names only say what the
  app works with (FR-066). With tests, and with `docs/licences.md` complete.
- [ ] T135 Measure on the phone, in `androidTest/…/FirstScreenTest.kt`, that the first screen is ready, with
  the last recipe, within 2 s of opening the app (plan.md, "Performance Goals").
- [ ] T136 🔒 Test the Lunar 2021 and the Pearl 2021 on the real scales, stories 1 to 4, by the owner, with
  the written confirmation in `specs/001-brew-app/checklists/real-scales.md` and their recordings under
  `packets/` as tests. Only then mark Acaia's new family `TESTED` in `shared/…/scales/ScaleCatalog.kt`
  (FR-002, SC-017).
- [ ] T137 🔒 Do the same for the owner's Black Mirror, if its model is supported, and mark Timemore `TESTED`
  in `shared/…/scales/ScaleCatalog.kt`. Acaia's old family and Bookoo stay `EXPERIMENTAL` until someone who
  owns one confirms them the same way, in `specs/001-brew-app/checklists/real-scales.md`.
- [ ] T138 Run the accessibility reviewer on the screens of this phase,
  `androidApp/…/ui/screens/settings/AboutScreen.kt` and the testers' tools under `debug/…/tools/`, then the
  security review and the code review over `shared/` and `androidApp/`, and fix every finding.
- [ ] T139 Check the licences before publication: `docs/licences.md` and `docs/protocol-sources.md`
  complete, nothing built in without a free licence compatible with the app's, and the wording of
  `LICENSE-EXCEPTION.md` reviewed (R22; publication gate).
- [ ] T140 🔒 Compare `specs/001-brew-app/checklists/accessibility.md` with the official text of NBR 17060,
  which the owner buys first (R21, R24), and fix what differs. Until then the app claims WCAG 2.2 AA with
  AAA contrast, and not the norm.
- [ ] T141 🔒 Have a native English speaker review the English texts in `res/values/strings.xml`, the phrases
  in `tools/voice/phrases/en.toml` and the English voice, natural in at least 9 of 10 brew phrases; the
  owner does the same, blind, for the Portuguese voice (SC-013; principle VI). Rebuild the packs if a phrase
  changes.
- [ ] T142 🔒 Write the script of the owner's low-vision test in
  `specs/001-brew-app/checklists/low-vision-manual.md`, from stories 1 to 7, and do it with real coffee, in
  both themes (principle X). Then the owner approves "About" and the testers' tools in both themes (FR-063,
  SC-015).
- [ ] T143 🔒 Have a person who uses a screen reader every day connect a scale, register a recipe and make a
  coffee without help, recorded in `specs/001-brew-app/checklists/phone-sessions.md` (SC-011).
- [ ] T144 🔒 Run the whole of `specs/001-brew-app/quickstart.md`, scenario 11 included, close the count of
  SC-009 begun in T112, and write `README.md`: what the app is, how to build it, how to test a scale of
  another brand and how to add a language. Hold one whole session on the floor phone as well, recorded in
  `specs/001-brew-app/checklists/phone-sessions.md`: a brew from start to end, with the largest text and
  with TalkBack (R20). A borrowed phone may check the app once, and the app is removed from it afterwards.
- [ ] T145 🔒 Take the app's final name from the owner and set it in the texts,
  `androidApp/src/main/res/values/strings.xml` and its Portuguese pair (R24). Confirm with the owner that
  the application identifier in `androidApp/build.gradle.kts` stays `app.idiccoffeebrew`, since it cannot
  change after the first publication, that "IDIC" appears nowhere the public sees unless its trade mark was
  checked, and whether the domain is to be registered (R2).
- [ ] T146 🔒 Prepare the release build, with the signing key kept outside the repository, and write its
  steps in `docs/building.md`. Publish only after T139 and with the owner's yes, where the owner chooses.

**Checkpoint**: ready for the public.

---

## Where story 8 is tested

Story 8 is priority P1 and has no phase, because it holds on every screen from the first.

- **Scenario 1**, the changing weight is not announced on its own: T059, T075 and proof T015.
- **Scenario 2**, "stop" on time and the two voices never together: T015, T081 and T091.
- **Scenario 3**, every control with its name, role and state, in order: the screen checks of T034 in every
  screen task, and T119.
- **Scenario 4**, an illustration is not read twice: T096 and T100.
- **The independent test**, stories 1 to 6 with the screen covered, in each language: on the computer, T119;
  on the phone, T063, T081, T091, T100, T112 and T120, then T127 and T132 for the later stories.
- **Before publication**: a person who uses a screen reader every day, in T143.

## Dependencies and order

**Between phases**

- Phase 1 → phase 2 → the stories, in this order: US1 → US2 → US3 → US5 → US4 → US6 → US7 → US9 → phase 11.
- Inside phase 1, T003 and T004 come first. If the project does not build on the build machine, nothing else
  starts.
- A proof that waits holds back only what depends on it:
  - P1 (T009) → T048, T051.
  - P2 (T011) → T040, the default delays of T027 and each profile's scale delay.
  - P3 (T012) → T057.
  - P4 (T014) → T042 and T043.
  - P5 (T015) → T040 and T059.
  - P6 (T016) → T073.
- Until the voices are chosen, the app speaks with the phone's own voice (T041), so P4 does not hold back
  the stories.

**Between stories**

- US1 needs only the foundation.
- US2 uses "Weigh" (T059) and the scale session (T053) of US1.
- US3 uses the engine and "Brew" of US2.
- US5 uses the methods of US2 (T065).
- US4 uses the recipes of US5 and the engine of US2 and US3.
- US6 uses "Brew result" (T076), the engine and the registration (T098).
- US7 uses the brews saved since US2 (T071).
- US9 uses every table: methods, recipes, vessels and brews.
- US8 has its tasks in every story's phase.

**Inside each story**: the rules in `shared` → the data → the screens with their checks → the tests on the
phone → the reviewer → the phone session.

## Parallel examples

- Phase 1: T002, T005 and T007, beside the project's first build.
- Phase 2: T019 and T020; then T031, T038 and T045.
- US1: the drivers T049, T050 and T051, after T048 sets the pattern. Each writes its own section of
  `docs/protocol-sources.md`.
- US2: T065 and T070, beside the engine.
- US3: T082 and T083.
- US5: T093, T094 and T095.

## Implementation strategy

1. **Proofs first**: phase 1. Stop, and decide with the owner whatever a proof changed.
2. **MVP**: phases 2 and 3. Story 1 alone already reads the scale in huge numbers and says the weight.
3. **The reason the app exists**: phases 4 and 5. Stop, use it with real coffee and tune the starting
   points.
4. **The daily pour-over**: phases 6, 7 and 8.
5. **History and copy**: phases 9 and 10.
6. **Real scales, people and publication**: phase 11.

Each phase ends with the commit review, the study guide, a report and the question about GitHub, as "Rules
for every task" says.

## Notes

- A task marked 🔒 that waits for the owner does not stop the tasks that do not depend on it.
- A phone session gathers what needs the owner at the phone, so each story asks for one sitting. It happens
  on the owner's own phone, the reference of R20.
- **Decided with the owner after `/speckit-analyze`, on 2026-12-21**, and recorded in the spec's
  clarifications and in research R2, R10, R26 and R27: taring at "Start" and espresso, with constitution
  1.1.1; trouble spoken in sensor mode; the list of permissions; where names are found; and the application
  identifier. Nothing from that analysis is left open.
- **Decided with the owner on 2026-12-26**, and recorded in references.md: commands by voice, the interface
  for a local AI engine and whole sentences during a brew belong to feature 002, and local AI to a second
  version. No task of this list is added or removed for them.
