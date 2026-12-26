# Implementation Plan: Coffee Brew, first version

**Branch**: `001-brew-app` | **Date**: 2026-12-20 | **Spec**: [spec.md](spec.md)

**Input**: [spec.md](spec.md), the [constitution](../../.specify/memory/constitution.md) 1.1.1, the
technical sections of `app-balanca-acaia.md` as suggestions, and, from `references.md`, "PWA or
app?", "Scales and weight sources", "Visual direction" and "Proofs before building on top".

## Summary

An Android app in Kotlin that shows a coffee scale's weight and time in huge numbers and alerts,
by voice or by beeps, before the target is reached. It follows recipes in steps, keeps vessels and
their empty weights, and saves each brew on the device. Everything is in Brazilian Portuguese and
English, works offline and is designed from the first screen for blind and low-vision people.

The rules (calculations, the brew engine, alerts and scale protocols) live in a module that knows
nothing about Android and is tested on the computer with a simulated scale and a simulated clock.
The Android app adds the screens, Bluetooth, sound, a service that keeps the brew alive, and files.
Scale protocols come only from manufacturers' documents, permissive sources and our own recordings.
What depends on the real phone and the real scales is proven first, before the rest is built on top.

## Technical Context

**Language/Version**: Kotlin 2.5, built with JDK 21 or newer (R4). The system's own Python 3 for the
voice and packet scripts, with no version pinned.

**Primary Dependencies**: Jetpack Compose with Material 3; AndroidX Activity, Lifecycle, Navigation
and AppCompat; Kable (Bluetooth); SQLDelight; DataStore; kotlinx.coroutines and
kotlinx.serialization. Versions in [research.md](research.md), R3.

**Storage**: SQLite on the device, through SQLDelight; DataStore for the settings; one JSON file for
the copy ([backup-file.md](contracts/backup-file.md)).

**Testing**: `kotlin.test`, coroutines' simulated clock and Turbine for the rules; Robolectric with
Compose's test rule and Roborazzi for the screens, on the computer; instrumented tests on the phone
over USB. No emulator (R20).

**Target Platform**: Android 12 (API 31) or newer; built for API 37. Reference phone: the owner's
Motorola Signature. Floor phone: a Moto G32, which shipped with Android 12 and runs the automatic
tests on a phone (R20). iPhone later, with the door kept open (R1, R3).

**Project Type**: mobile app, with a platform-independent rules module.

**Performance Goals**:

- From a weight arriving to the number on screen or the alert starting: at most 0.1 s in 95% of
  cases (SC-006).
- The alert within 0.2 s of the computed moment, for every kind of pour and every driver (SC-007).
- A dropped scale told to the person within 2 s (SC-008).
- A goal of this plan: the first screen ready, with the last recipe, within 2 s of opening the app on
  the reference phone.

**Constraints**:

- Offline; no account, ads or tracking.
- GPL-3.0 with a store exception; only free, compatible licences built in; no code from GPL or AGPL
  projects.
- Text contrast of 7:1 in both themes; every function usable with the screen reader.
- Built from the command line on the owner's Precision (R4), without an emulator. The build's
  settings stay modest, so a smaller computer can build it too.
- No screen reader in the owner's desktop session.

**Scale/Scope**: one person per phone; some dozens of recipes and vessels and a few thousand brews;
about 18 screens; four protocol families in three brands; two languages; about 5,100 clips per voice.

**Languages**: documents, code, comments and commits in English. Everything the person sees or hears
in Brazilian Portuguese and English.

## Constitution Check

*GATE: must pass before Phase 0 research. Re-checked after Phase 1 design.*

- **I. Accessible from the first screen** ✅ Android's own components, themed; names, roles, order,
  sizes and contrast tested on every screen, on the computer and on the phone; a reviewer that edits
  no code (R17, R20, R21). See the note below.
- **II. Large numbers and text** ✅ The weight's size is fixed when the brew screen opens, with
  fixed-width digits; text follows the phone and the app's own control up to 300%; tests at 100%,
  200%, 300% and a narrow screen ([screens.md](contracts/screens.md)).
- **III. Clean interface, visible controls** ✅ One column, buttons with text, targets of 48 and 64,
  dark theme first with no text on a light background, all checked by tests.
- **IV. Beauty is a requirement** ✅ One set of tokens, one accent with one meaning, original
  illustrations in one style, and the owner choosing on a comparison page on their own phone (R17,
  R19).
- **V. Easy to use, no hand-holding** ✅ Everything that must be asked is asked before the brew; the
  alert mode is one touch away; double touches count as one; a tare at "Start", by the person's
  touch, and by itself only at a planned vessel change ([brew-engine.md](contracts/brew-engine.md)).
- **VI. Short, human, timely voice** ✅ Whole recorded phrases in both languages; "stop" cuts
  anything; a late number is dropped; the fallback is announced before the brew
  ([alerts-and-voice.md](contracts/alerts-and-voice.md)).
- **VII. Honest, real-time measurement** ✅ The screen shows what the scale sent; a damaged packet
  never becomes a weight; "No scale" replaces a stale number; the calculations are one module the
  compiler keeps apart (R2, R7, R8).
- **VIII. Portable and ready for the public** ✅ Rules, protocols and data are platform-independent;
  brands are drivers, and the camera will be one more weight source; two languages in resource
  files. See the note below.
- **IX. Works offline, loses nothing** ✅ No network at all in the app; deletions can be undone; a
  brew keeps its recipe as it was and what later calculations need; the copy never overwrites (R16).
- **X. Tests with every feature** ✅ A simulated scale for every driver, a simulated clock, both
  languages, accessibility and screenshots for every screen, and the real phone (R20).
- **Privacy, licences and rights** ✅ Nothing leaves the phone; no Bluetooth address in the copy, in
  logs or in recordings; every built-in licence recorded; each protocol's source recorded (R5, R6,
  R22).
- **Workflow and gates** ✅ Risks first, as proofs P1 to P7 (R23); nothing accepted with a failing
  test or an open finding; nothing pushed or published without the owner's yes.

**Note on principle I:** the official text of NBR 17060 has not been read. The checklist starts from
WCAG 2.2 and from the public checklist based on the ABNT committee's own, and is compared with the
official text before publication (R21). Until then the plan claims WCAG 2.2 AA, with AAA contrast,
and does not claim the norm.

**Note on principle VIII:** two decisions narrow the audience today, and each records its reason and
the cost of going back. The screens are written for Android only (R1): iPhone needs them again, in
Swift or moved to Compose Multiplatform, on top of the same rules. The minimum is Android 12 (R3):
lowering it costs one more permission path and a tester with an older phone.

No violations. Research can proceed.

## Project Structure

### Documentation (this feature)

```text
specs/001-brew-app/
├── spec.md
├── plan.md                  # this file
├── research.md              # decisions R1 to R27, proofs P1 to P7
├── data-model.md
├── quickstart.md            # validation from end to end
├── contracts/
│   ├── calculations.md      # flow, early alert, beeps, pace, equal pours, vessels
│   ├── brew-engine.md       # pours, steps, pauses, espresso, taring
│   ├── scale-driver.md      # weight sources, drivers, transport, recordings
│   ├── alerts-and-voice.md  # modes, phrases, priority, voice packs
│   ├── screens.md           # visual system, map, brew screen, rules tested
│   └── backup-file.md       # the copy in a file
├── checklists/              # requirements.md, and the ones the tasks create
├── proofs.md                # scripts and measurements of the proofs, created by the tasks
├── study-guide.md           # the commits by subject, updated at the end of each phase
└── tasks.md                 # created by /speckit-tasks
```

### Source Code (repository root)

```text
shared/                              # rules: no Android, no screen, no real clock
└── src/
    ├── commonMain/kotlin/…/
    │   ├── core/
    │   │   ├── measure/             # weight, samples, flow, stability, bumps
    │   │   ├── alert/               # early alert, spoken target, beeps, pace, priority
    │   │   ├── brew/                # brew engine, espresso, tare ledger
    │   │   ├── recipe/              # recipes, steps, equal pours, validation
    │   │   └── speech/              # phrase keys, numbers for the eye and the ear
    │   ├── scales/
    │   │   ├── api/                 # WeightSource, ScaleDriver, ScaleTransport, profiles
    │   │   ├── acaia/               # old and new families
    │   │   ├── bookoo/
    │   │   ├── timemore/
    │   │   └── sim/                 # simulated scale: replay and generated pours
    │   └── data/                    # repositories, the copy's format, settings model
    ├── commonMain/sqldelight/       # tables and queries
    └── commonTest/
        ├── kotlin/
        └── resources/packets/       # recorded packets, scrubbed, one folder per family
androidApp/
└── src/
    ├── main/
    │   ├── kotlin/…/
    │   │   ├── ui/theme/            # the single visual system
    │   │   ├── ui/components/
    │   │   ├── ui/screens/
    │   │   ├── ble/                 # Bluetooth transport and permissions
    │   │   ├── audio/               # sound engine, voice packs, phone-voice fallback
    │   │   ├── brew/                # foreground service, resuming
    │   │   ├── platform/            # brightness, screen on, language, vibration, files
    │   │   └── AppContainer.kt      # the wiring, by hand
    │   ├── res/values/              # every text, in English
    │   ├── res/values-pt-rBR/       # every text, in Brazilian Portuguese
    │   ├── res/font/                # Atkinson Hyperlegible Next
    │   ├── res/drawable/            # method illustrations
    │   └── assets/voices/           # one pack per voice
    ├── debug/                       # comparison page, packet recorder, delay meter
    ├── test/                        # screens on the computer: semantics and screenshots
    └── androidTest/                 # on the phone
tools/
├── voice/                           # phrase lists → clips → packs
└── packets/                         # scrub and check recordings
design/illustrations/                # SVG sources
docs/
├── building.md                      # what to install, and how to build and test
├── protocol-sources.md              # where every protocol message came from
└── licences.md                      # the licence of everything that comes from others
.claude/agents/accessibility-reviewer.md
LICENSE                              # GPL-3.0
LICENSE-EXCEPTION.md                 # additional permission for app stores
```

**Structure Decision**: two Gradle modules in one repository, plus scripts. `shared` is Kotlin
Multiplatform with common code only, so it cannot reach Android, and its tests need no phone.
`androidApp` depends on `shared` and never the other way. The two meet only through the interfaces
in the contracts. The camera, later, is one more implementation of `WeightSource`; iPhone, later, is
one more app on top of `shared`.

## Build order

1. **Proofs on the real phone** (R23, P1 to P7). Their results may change R2, R4, R6, R8 to R10,
   R12 to R15, R17 and R27, and are recorded in [research.md](research.md) before anything is built
   on top.
2. **Base**: the project skeleton, the visual system and the comparison page, the simulated scale,
   the calculations and the sound engine.
3. **Stories 1, 2, 3 and 8** (P1): see the weight, stop at the target, choose the alert, and do it
   all without seeing. Story 8 is not a step: its tests come with each screen.
4. **Stories 5, 4 and 6** (P2): register recipes, follow them, and weigh the drink.
5. **Stories 7 and 9** (P3): history with the graph, and the copy in a file.
6. **Real scales and people**: each brand on a real scale, the owner's low-vision test, a person who
   uses a screen reader every day, the licence check, and publication.

Story 5 comes before story 4 because following a recipe needs one to exist. After step 3 the app is
already useful for any weighing and any single target.

## Constitution Check, after design

Re-checked with the data model and the contracts written:

- **I to IV:** the rules the tests enforce on every screen are listed in
  [screens.md](contracts/screens.md), including contrast, the dark theme's rule and the tokens. ✅
- **V:** the engine tares in exactly two places, at "Start" by the person's touch and by itself at
  a planned vessel change, and every question has a place before the brew
  ([brew-engine.md](contracts/brew-engine.md)). ✅
- **VI:** priority and lateness are rules with tests, and a test fails if a phrase is missing from a
  voice pack ([alerts-and-voice.md](contracts/alerts-and-voice.md)). ✅
- **VII:** the formula of the alert is the spec's, with the spec's own numbers as test cases; bumps
  never reach a decision; a camera source fits the same interface
  ([calculations.md](contracts/calculations.md), [scale-driver.md](contracts/scale-driver.md)). ✅
- **VIII:** a profile becomes "tested" only with recordings and a written confirmation. ✅
- **IX:** every brew carries its own copies and the dose, water, target and drink weight
  ([data-model.md](data-model.md)); the copy keeps both versions on a conflict
  ([backup-file.md](contracts/backup-file.md)). ✅
- **X:** every contract ends with its required tests. ✅
- **Privacy:** the Bluetooth address exists in one field, which the copy, the logs and the recorder
  leave out, and a test refuses a recording that carries one. ✅

The one point the spec left open, how a weight with a decimal is spoken, was answered by the owner
on 2026-12-21. The answer is R25 in [research.md](research.md), and the spec and the contracts carry
it.

No violations after design.

Checked again on 2026-12-21, after `/speckit-analyze` and against constitution 1.1.1, which changed
principle V: the contracts and the tasks follow it.

## Complexity Tracking

No violation to justify. The choices that add complexity have their reason in the research: a rules
module apart from the app (R2), our own sound engine instead of a ready clip player (R12), recorded
voice packs instead of the phone's voice alone (R13), and a foreground service for the brew (R15).
