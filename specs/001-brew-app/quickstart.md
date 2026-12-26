# Validation guide: Coffee Brew, first version

**Plan**: [plan.md](plan.md) | **Contracts**: [contracts/](contracts/) | **Data**:
[data-model.md](data-model.md)

It shows that the first version works from end to end. The commands start to exist with the tasks,
and the project-skeleton task copies them into `CLAUDE.md`.

## Before starting

- A JDK, 21 or newer, and Android's SDK with `platform-tools`, the API 37 platform and the build
  tools ([research.md](research.md), R4). Android Studio brings both and is optional: the commands
  below need only the terminal, with `JAVA_HOME` and `ANDROID_HOME` set as `docs/building.md` says.
  No emulator.
- The floor phone connected by USB, with USB debugging on ([research.md](research.md), R20). The
  owner's own phone is connected only for the proofs and the sessions that need it.
- No account and no internet, after the first download of the dependencies.
- On a computer with little memory, look at `free -h` before a build, and stop the build daemons
  after it. The owner's build machine needs neither (R4).

```bash
./gradlew --version        # the wrapper downloads Gradle the first time
```

## Automatic checks, on the computer

- **Rules, drivers and simulated scale**: `./gradlew :shared:jvmTest --offline`. Expected: every
  case of the contracts passes, with the simulated clock.
- **Screens**: `./gradlew :androidApp:testDebugUnitTest --offline`. Expected: names, roles and order;
  text at 100%, 200% and 300%; touch targets; 7:1 contrast; both languages with nothing missing.
- **Screenshots**: `./gradlew :androidApp:verifyRoborazziDebug --offline`. Expected: no difference
  from the approved ones. An intended change is recorded with `recordRoborazziDebug` and shown to
  the owner.
- **Recordings**: part of the first command. Expected: no Bluetooth address in any file.
- **Everything quick at once**: `./gradlew check --offline`.

## On the phone

```bash
./gradlew :androidApp:installDebug
./gradlew :androidApp:connectedDebugAndroidTest
```

Expected from the second command: the delay goals met with the simulated scale on the phone
(SC-006), brightness set and restored, the brew carrying on under another app, and the automatic
accessibility checks with no finding.

## Scenarios by hand

Each one is done in English and in Portuguese, with real scales unless it says otherwise.

1. **See the weight (story 1).** First use: the app explains the permission, finds the scale and
   shows the weight. Close and reopen: it connects by itself. Put 36.4 g on it: "36.4 g", or
   "36,4 g" in Portuguese. Turn the scale off: "No scale" on screen and by sound within 2 seconds.
2. **Stop at the target (story 2).** Pour water to 160 g at about 6 g/s, ten times. Expected: within
   3 g in nine of them, after adjusting the reaction time (SC-004).
3. **Espresso (story 2).** Three shots with a 36 g target on the same method, accepting the value the
   app proposes. Expected: the next five end within 2 g in four of them (SC-005).
4. **Alert modes (story 3).** The same pour in spoken and in sensor mode, with eyes closed, switching
   halfway with one touch. Then with the volume at minimum: the app says so before the brew.
5. **Recipes (story 4).** The OXO recipe, 160 g then 140 g in another vessel, and the V60 recipe with
   50 g, 45 s and five pours, each from start to end without touching the phone. Answer a call in
   the middle: the time and the step carry on.
6. **Registration (story 5).** With text at 200%, register the V60 recipe in under 2 minutes
   (SC-010). Ask for three equal pours: 133.3 g, 216.7 g and 300 g. Delete it and undo.
7. **Drink weight (story 6).** Register a carafe with "Save weight". Brew, place the carafe with the
   drink: the app says the drink's weight with one touch. Tare with the carafe on and repeat: nothing
   is subtracted twice. Then weigh a dose of about 18 g and touch "Listen": the voice gives the
   tenth, as in "eighteen point three grams". A drink above 100 g is said in whole grams (R25).
8. **History (story 7).** Two brews; open each; read the summary in words; delete one and undo; turn
   the history off and brew: nothing is saved.
9. **Without seeing (story 8).** With TalkBack on and the screen covered, do scenarios 1 to 7. The
   weight is not announced on its own, and "stop" is heard on time.
10. **Copy (story 9).** Save a copy, delete everything, bring it back and compare. Bring back a damaged
    file: nothing changes, and the app says why.
11. **Experimental scale (FR-002).** With the simulated scale of an untested brand: not listed; with
    the setting on, listed, marked and with a warning.

## Before publishing

- The proofs P1 to P7 of [research.md](research.md), R23, with their results recorded.
- Every brand listed as supported has passed stories 1 to 4 on a real scale (SC-017).
- The owner's low-vision test with real coffee, and every screen approved on their phone (SC-015).
- One whole session on the floor phone: a brew from start to end, with the largest text and with
  TalkBack (R20).
- A person who uses a screen reader every day connects, registers a recipe and makes a coffee without
  help (SC-011).
- The Portuguese voice heard blind by the owner, and the English one by a native speaker (SC-013).
- The accessibility reviewer with no open finding.
- The checklist compared with the official text of NBR 17060 (R21).
- `docs/licences.md` and `docs/protocol-sources.md` complete, and the wording of the store exception
  reviewed (R22).
- The owner's yes.
