# References and corrections for the brew app

This file complements `app-balanca-acaia.md`, the owner's original notes in Portuguese, which stay as
they are. It was written on 2026-12-20 from two earlier projects by the owner (`../organizador_pessoal`
and `../gelato_app`) and from web research. Where this file and the notes disagree, this file wins.

## What changes in the original notes

### 1. Acaia scales speak in two families

The notes assume one implementation serves both scales. The message format is the same, but there are
**two connection families**, with different Bluetooth services and identification. pyacaia and
Beanconqueror handle them separately and find out which one at connection time.

- The newer family is the Pyxis one. Judging by the code, the Lunar 2021 belongs to it. **Confirm on the
  owner's scale.**
- The owner has a Lunar 2021 and a Pearl 2021. The app should also work with older Acaia scales.
- Older scales cannot be tested here. They stay on the simulated scale until a tester with one confirms.
- pyacaia warns that the Lunar 2021 needs **updated firmware** to accept tare and timer commands.

### 2. Porting pyacaia brings a licence obligation

pyacaia is **AGPL-3.0** and Beanconqueror is **GPL-3.0**. Translating their code into another language
makes a derived work. Since the app will be free software, that is allowed, but it binds the app to
their licence. The cost shows on iPhone: the GPL has clashed with Apple's App Store rules before, and
only the authors of that code could grant an exception.

Decision: write our own implementation from protocol descriptions, official documentation and packets
recorded from real scales. That is what makes the app-store exception possible. `btscale`, which
inspired pyacaia, is **ISC** licensed and may be used, but it dates from 2017 and only covers the older
family.

**Piper has the same issue:** its current version and espeak-ng, which it uses for pronunciation, are
believed to be GPL. Fine on Android; check in the plan before relying on it for iPhone. Pre-generated
clips do not carry the program with them, but each voice's own licence counts.

### 3. The right standard is the one for apps

The two earlier projects are web apps and follow ABNT NBR 17225. Mobile apps have **ABNT NBR
17060:2022**. Its official text has not been read here, only articles and news, so its requirements must
be checked before they become a checklist.

### 4. Minerals: 0.32 g needs more than 0.1 g

At 0.1 g resolution, rounding alone is off by up to 16% at 0.32 g. The Lunar 2021 page mentions an
optional 0.01 g mode; whether it comes through Bluetooth is untested. For the Pearl 2021, only 0.1 g was
found. The app uses the resolution the scale sends, never a fixed one.

### 5. With espresso, the weight keeps rising

The early alert accounts for reaction time, but espresso keeps dripping after the pump stops. That varies
by machine, and a lever machine such as the La Pavone is another case. Suggestion: keep, per method, how
much still falls, and let the app learn it from brews.

### 6. Not only Acaia

The notes were written for Acaia scales. The app is now meant for anyone who brews coffee, with other
brands and, later, scales without Bluetooth read by the camera (see "Scales and weight sources").

## Scales and weight sources

Researched on 2026-12-20. A brand is listed as supported only after a test on a real scale
(constitution, principle VIII).

**Official, open protocol**

- **Bookoo** (Themis Mini and Ultra): the manufacturer publishes the BLE protocol under MIT.
- **Decent** (Decent Scale and Half Decent): official API documentation. The scale's firmware is GPL-3.0,
  so the documentation is the source, not the firmware code.
- **DiFluid Microbalance:** official SDK demo under MIT. Catch: the encrypted channel is on by default,
  and the clear channel's availability must be checked.

**Found by the community, with free code**

- **Felicita Arc:** MIT code (a Python package and a Home Assistant integration). Incline and Parallel
  probably share the protocol; unconfirmed.
- **Timemore Black Mirror:** community code only, in at least three variants (basic, Dot and others).
  There is MIT code for the Dot.
- **Varia Aku:** a community description of the protocol, without a licence.

**Only in GPL code** (Beanconqueror): Hiroia Jimmy, Skale, Eureka Precisa and others. Our code must come
from other sources: documentation, permissive code or our own recordings.

**Brewista**

- **X Series:** has Bluetooth. At launch the button did nothing because the app was not ready; today the
  Profitec Move espresso machine (September 2026) lists it as compatible. The protocol is not public,
  and no free code implements it. One Apache-2.0 firmware only guesses that it uses the Bluetooth
  standard weight-scale service.
- **Smart Scale II and III:** no sign of Bluetooth was found. Good for camera tests.
- **Paths:** ask Brewista for the protocol (they shared it with Profitec, and Bookoo publishes theirs), or
  a tester with an X records the phone's Bluetooth traffic while using the official app.

**Testers and hardware**

- The owner knows many people in the coffee community who can test brands on real scales.
- The owner has a Timemore Black Mirror (faulty, exact model to confirm) and a Hario scale without
  Bluetooth, good for the camera.
- The owner is willing to buy a scale to test and resell. Suggestion: a **Bookoo Themis Mini**, because
  its protocol is official and open, it is popular for espresso, and it is cheaper. Ask friends first.
- Testers' recorded packets MUST NOT carry the scale's Bluetooth address.

**Camera (a later version)**

The camera is one of the weight sources during a brew, an alternative to Bluetooth, for scales without
it.

- **Building blocks:** no app does this yet, but there are pieces. OpenCV and segodec are Apache-2.0 and
  can be used. ssocr is GPL-3.0, for study only.
- **Risks:** misreading 6, 8 and 0; glare, steam and displays without a backlight; the delay, which makes
  the stop alert less precise.
- **Framing:** a study found that over 82% of photos taken by blind people had framing, blur or lighting
  problems. A voice assistant to position the phone, held or on a tripod, is necessary, not an extra.
- **Measuring it:** the Lunar can be the yardstick. Read the same pour by camera and by Bluetooth at the
  same time, and measure the camera's real errors and delay.
- **Vessels:**
  - The camera recognises the owner's own vessels by comparing them with photos taken when each was
    registered. It does not need to know brands, only tell the person's vessels apart, on the device and
    without internet.
  - It can also read a vessel's empty weight on a scale's display.
- **Confirmation:**
  - A camera reading that will be stored, such as a vessel's empty weight, is shown as a big number and
    spoken, and is stored only after the person confirms it.
  - Live readings during a brew are not confirmed one by one, but they are marked as camera readings.
- **Taring:** the camera cannot tare the scale, so the app subtracts the weight itself and says so before
  the brew.

## PWA or app?

Partly a prejudice: the two earlier projects are web apps and show that the web can be beautiful and
accessible. But the conclusion is right, for other reasons:

- **Safari on iPhone has no Web Bluetooth**, and Apple does not plan it. A PWA could not talk to the scale
  there.
- A web page cannot control screen brightness, and it has less control over sound delay.

Paths for the plan to decide:

1. **Kotlin, with the rules in a module shared by both systems** (suggested). It starts on Android, with
   access to everything: TalkBack, brightness, HDR and fast sound. On iPhone, the screens can use Compose
   Multiplatform, stable on iOS since 05/2025, or be written in Apple's language on top of the same
   rules. **To prove:** VoiceOver and large text on iPhone with Compose; no recent confirmation was found.
2. **Flutter:** one codebase for both, with TalkBack and VoiceOver support. Brightness and HDR would need
   native parts.
3. **Web inside an app**, like Beanconqueror: reuses components from the earlier projects. Sound delay
   and HDR are its weak points.

Whatever the path, building for iPhone needs a Mac (owned or rented) and Apple's paid developer account.
Hence Android first, without closing the door.

## What to reuse from the earlier projects

These are decisions the owner already tested on their phone. The code is web and is not reused on path 1.

**From the personal organiser**

- The Atkinson Hyperlegible Next typeface.
- A main button without fill, with a thick border and bold text. Light blue passed the contrast check but
  dazzled.
- In the dark theme, no text on a light background.
- The name on a card is what opens it, and the whole card responds to touch.
- Registration in steps, a numeric keyboard, and hint and error above the field.
- Each action's result right below where it was done.
- Choosing the look on a **comparison page**, on the phone, with the magnifier.

**From the gelato app, when weighing**

- The weight is the largest text and stops growing where the largest value still fits on one line.
- Buttons do not move: the space for the largest text is reserved.
- Two touches less than 0.4 seconds apart count as one.
- "Previous" on the first step is not greyed out: it says it is the first.
- The screen does not turn off, and the app says so if it cannot keep it on.
- Say **before** that a voice is missing, not when the person is already waiting for it.
- "75 g" for the eye, "75 grams" for the ear.
- Round only for display: calculations use the exact value.
- Focus read a value and an announcement repeated it. The risk is greater here: app voice, screen reader
  and beeps together.

## Visual direction

A starting point for the comparison page, not a decision.

**Colours on pure black** (contrast calculated)

- Numbers: white `#ffffff`, 21:1.
- Text: `#f3f4f6`, 19.1:1.
- Supporting text: `#c6cbd4`, 12.9:1.
- Accent, only for the target: amber `#ffc94d`, 13.7:1. It recalls crema and is already the focus colour
  in the earlier projects.
- Error: `#ffb3ab`, 12.3:1, always with the word.
- Borders: `#8b929f`, 6.7:1. Not for text.

**Light theme, on white** (contrast calculated)

- Numbers and text: `#111318`, 18.6:1. Supporting text: `#3a404c`, 10.4:1.
- Accent: the dark theme's amber disappears on white (1.5:1). Instead, a burnt orange, `#8f3400`, 7.9:1.
- Error: `#8a1414`, 9.6:1. Borders: `#5c6370`, 6.0:1.

**Numbers**

- Atkinson Hyperlegible Next has fixed-width digits as an option (`tnum`). Without it, the "1" is much
  narrower than the "0", and the weight would jump.
- Compare on the phone, at full brightness: three font weights and the slashed zero, which from afar may
  look like an 8.

**Brew screen, top to bottom**

1. Step and target, on one line: "Step 2 of 6, up to 100 g".
2. Weight, huge.
3. Time, large.
4. A thick bar up to the target, with a mark at the alert point.
5. Buttons always in the same place: "Stop", "Tare" and the alert mode.

Flow and the graph stay off this screen, behind "Show graph", or appear at the end. In landscape the
weight takes almost the whole width, which may be best for reading from afar. An option to compare.

**On-screen equivalents for each sound**

- "You can stop": the word **STOP** in place of the step line.
- Sensor-mode beeps: the bar filling.
- "Slower" and "faster": the word on the step line.
- Scale disconnected: "No scale" in place of the weight, never the last number frozen.

## Suggested goals

Confirmed as they are in clarification, on 2026-12-20. They are success criteria in the spec.

1. From opening the app to starting the last recipe: at most 2 touches.
2. From a weight arriving to the number on screen or the start of the alert: up to 100 milliseconds.
3. With a 160 g target and a 6 g/s pour, stopping within 3 g of the target in 9 of 10 pours.
4. Reading the weight without a magnifier, with the phone on the counter, at the usual brewing distance.
5. Changing the alert mode mid-brew: 1 touch.
6. Noticing that the scale dropped within 2 seconds.

## Decisions of 2026-12-20

They prevail over the original notes wherever the two disagree.

1. **Step change in spoken mode:** the word "troca" in Portuguese, without a beep. In the OXO: "para",
   "troca", and "vai" once the scale is tared with the new vessel. In sensor mode, a sound of its own. The
   English words are written natively and confirmed by a native speaker (suggestion: "stop", "switch",
   "go").
2. **Speaking the flow:** off by default. Whoever turns it on chooses between hearing it once per pour and
   repeating it every few seconds. The stop alert interrupts the flow speech.
3. **Spoken numbers in espresso:** only the target alert. Whoever turns numbers on chooses weight (every
   10 g), time (every 10 s) or both, with an adjustable interval. At the end, when the coffee stops
   dripping, the app says the final weight and time.
4. **First version:**
   - In:
     - Scales: Acaia, Timemore and Bookoo, plus brands a tester confirms on a real scale.
     - Huge weight and time, at full brightness.
     - Early alert of the target, in spoken and sensor modes.
     - A natural voice with recorded clips, in **Brazilian Portuguese and English**.
     - Recipes in steps, with automatic pauses, entered on screen.
     - **Vessels with their empty weight.**
     - A weight and flow graph, off the main screen.
     - Brew history, on the device only.
     - Screen reader, large text, and **dark and light themes**, both accessible. The theme follows the
       phone's and can be changed in the app.
   - Later:
     - Recipe entry by voice, HDR on the numbers only, minerals, an MCP server and iPhone.
     - **The camera as a weight source** and vessel recognition.
     - Extraction yield.
     - Brands without a real-scale test.
5. **Pearl:** it is the 2021 model. The app should work with every Acaia scale it can, old and new.
6. **Phone:** Motorola Edge 60 Pro with Android 17, the reference device for tests. The app should also
   serve other models, with different screens and versions. HDR is an extra; without it, full brightness
   applies. The minimum Android version is for the plan. *Changed on 2026-12-26: the phones are in the
   decisions of that day.*
7. **Licence:** GPL-3.0, with a written exception for app stores. The goal is to help the visually
   impaired community, and this way distributed modified versions stay free. For the exception to hold,
   the app's code must be ours: nothing copied or translated from pyacaia or Beanconqueror.
8. **Brew history:** yes, in the first version and only on the device. It saves the date, recipe, weight,
   time and graph on its own. The person can delete one, delete all or turn it off.
9. **Link with the organiser's coffee module:** out of the first version, with the door open. The app
   works alone, and the link comes later as an optional extra.
10. **Languages of the project:** documents, code, comments and commits in English. The app, its screens
    and its voice, in Brazilian Portuguese and English from the first version. Conversation with the owner
    may stay in Portuguese.
11. **Audience:** the app is for everyone who brews coffee and is designed from the start for blind and
    low-vision people.
12. **Weight sources:** a Bluetooth scale or, later, the camera reading a scale's display. A brew works
    the same with either.
13. **Vessels:** each vessel is registered once with its empty weight, by placing it empty and dry on the
    scale and touching "Save weight". After a brew, the app subtracts it and gives the weight of the
    drink. A recipe can name its vessel. If the scale was tared with the vessel, the app does not subtract
    twice. The app can suggest a vessel by its weight but never switches on its own. Water drops weigh
    0.1 to 0.5 g, which barely changes the extraction.
14. **Second version: extraction yield.** Extraction % = drink weight × TDS ÷ dose (36 g of drink at 9% TDS
    with 18 g of coffee gives 18%). TDS comes from a **refractometer** (the owner has a cheap one from
    AliExpress, probably without Bluetooth), typed on the numeric keyboard or, later, read by the camera.
    The app can guide the measurement by voice, including zeroing with distilled water and letting the
    sample cool. From the first version on, each brew keeps the dose, water, target and drink weight, so
    the second version can compute past brews too.

## Decisions of 2026-12-26

They come from the owner's document "Coffee Brew: voz e IA local (V2)", of 2026-12-25, compared with the
specification. The document is the owner's own and is not kept in this repository.

1. **Commands by voice** are the next feature, 002, after 001. A short, closed list, such as "start",
   "tare" and "repeat". They are optional and stay off until the person turns them on, and every command
   has its touch. 001 stays without the microphone.
2. **The interface for a local AI engine** is born with 002, where the closed list of commands is its
   first implementation, the one without AI. In 001 nothing would call it. What 001 already gives a
   later engine: the rules apart from the screens, and one entry for each action.
3. **Whole sentences during a brew**, such as "pour up to 50 grams", stay out of 001, which keeps short
   words and recorded clips. They are judged in 002, as a choice for whoever wants more words.
4. **A second version** brings:
   - the camera as a weight source, for a scale without Bluetooth. It is what the owner asks of that
     version, and it was already in the list of 2026-12-20;
   - local AI on the phone, for requests in free language. No essential feature may depend on it. The
     document's order of engines is: one tuned for the phone's own chip, Gemini Nano, a generic model
     shipped by the app, and none.
5. **Proprietary parts:** Gemini Nano and Google's ML Kit only enter as an extra the person turns on, as
   the constitution says, and stay out of a build for F-Droid. For commands by voice, 002 looks first for
   a recogniser with a free licence.
6. **Phones for the tests.** Each one's Android version is read on the phone itself.
   - **Motorola Signature:** the owner's own phone from the end of December 2026, and the reference.
     What depends on the owner's eyes and ears is done on it.
   - **Moto G32:** the floor, a weaker phone that shipped with Android 12. It stays connected to the build
     machine for the automatic tests on a phone, repeats the delay proof, and has one whole session
     before publication.
   - **A borrowed Motorola Edge 60 Pro:** one check before publication, at most. No task depends on it.
7. **Android 11:** the minimum stays Android 12. Whether to support Android 11 too is an investigation
   for the research of 002, since most of it is about voice, and it blocks nothing. It answers:
   - which share of the active phones in Brazil still runs Android 11;
   - whether the system's own speech recogniser understands Portuguese without the internet on a phone
     with Android 11, and with a grinder and a machine running. A Moto G 5G of 2020 is at hand for it;
   - which libraries of the app need Android 12, and whether they can be set apart without two versions
     of the app;
   - how much more code and how many more tests a second path for voice costs.
8. **Already answered** among the document's open questions: when the microphone listens (only after the
   person chooses it, and the screen shows it: principle VI), and which methods come ready (FR-038).

## Before the repository goes public

The git history goes with it, so decide before the first commit:

- The author's email appears in every commit. *Decided on 2026-12-20: keep the one already set in git.*
- `app-balanca-acaia.md` carries the owner's name and equipment. It can stay if the owner wants.
- F-Droid, the free-software store, does not accept proprietary parts. Gemini Nano would have to stay out
  of that build.

## Proofs before building on top

1. Connect to each scale at hand (Lunar, Pearl, Black Mirror) and record packets: weight, timer, tare and
   how many arrive per second.
2. Measure the delay from the scale to the screen and to the sound, through the speaker and through
   Bluetooth earphones, which usually lag more.
3. See full brightness, and HDR on the numbers only.
4. Listen to 3 or 4 voices in Portuguese and in English, and check each one's licence for a public app.

**This computer** has 7.7 GB of memory; Android Studio asks for 8 GB, or 16 GB with the emulator.
Suggestion: no emulator, testing directly on the phone. The Android tools are not installed yet, and the
owner is asked before anything is installed.

*Decided on 2026-12-21: the app is built and tested on the owner's Precision, with a 12th-generation Intel
Core i7, 64 GB of memory and an NVIDIA RTX A1000. The limits above belong to the older computer, where the
documents were written.*

## Commands for the next stages

Spec Kit is already set up in this folder. Paste one at a time.

**Specification (rewrite in English)**

```text
/speckit-specify Rewrite specs/001 in English. Read @app-balanca-acaia.md (Portuguese) and @references.md. From the first, use Objetivo, Princípio de design, Hardware, Funcionalidades principais, Aviso antecipado, Responsividade and Métodos e receitas. From the second, use "What changes in the original notes", "Scales and weight sources", "Suggested goals" and "Decisions of 2026-12-20", which say what enters the first version. Describe what the app does and for whom, without technology.
```

**Clarification**

```text
/speckit-clarify The "Decisions of 2026-12-20" in @references.md are already answered. Confirm the "Suggested goals" and ask about whatever else is ambiguous. One short question at a time, in Portuguese, with your suggestion first.
```

**Plan** (in a new session, on Fable: `/model`)

```text
/speckit-plan Use the technical sections of @app-balanca-acaia.md as suggestions and, from @references.md, "PWA or app?", "Scales and weight sources", "Visual direction" and "Proofs before building on top". Check each risk in research before deciding. See ../gelato_app and ../organizador_pessoal as references and change nothing there.
```

**Tasks**

```text
/speckit-tasks Put the real-device proofs in the first phase and the accessibility tests with each feature, not at the end.
```

## Sources

- Acaia protocol: [pyacaia](https://github.com/lucapinello/pyacaia),
  [Beanconqueror](https://github.com/graphefruit/Beanconqueror), [btscale](https://github.com/bpowers/btscale),
  [AcaiaArduinoBLE (MIT)](https://github.com/tatemazer/AcaiaArduinoBLE)
- Acaia scales: [Lunar 2021](https://acaia.co/products/lunar_2021),
  [Pearl 2021](https://help.acaia.co/hc/en-us/articles/4404058137620)
- Other brands: [BooKoo OpenSource](https://github.com/BooKooCode/OpenSource),
  [Decent Scale API](https://decentespresso.com/decentscale_api),
  [Half Decent Scale guide](https://decentespresso.com/docs/programmers_guide_to_the_half_decent_scale),
  [DiFluid SDK demo](https://github.com/DiFluid/difluid-sdk-demo),
  [pyfelicita](https://github.com/kevinstampe/pyfelicita),
  [Felicita for Home Assistant](https://github.com/miguelangel-nubla/homeassistant_felicita_scale),
  [Varia Aku notes](https://github.com/Bacon0033/Varia-AKU-bluetooth-doc)
- Brewista: [Profitec Move compatible scales](https://www.profitec-espresso.com/en/blog/profitec-move-dualboiler-with-app-brew-by-weight),
  [X Series](https://www.wholelattelove.com/products/brewista-x-series-scale),
  [BrewOS firmware](https://github.com/brewos-io/firmware)
- Camera: [ssocr](https://www.unix-ag.uni-kl.de/~auerswal/ssocr/), [segodec](https://github.com/scottmudge/segodec),
  [OpenCV](https://github.com/opencv/opencv),
  [supporting blind photography](https://cs.rochester.edu/hci/pubs/pdfs/supporting-blind-photography.pdf)
- NBR 17060: [SBC article](https://sol.sbc.org.br/index.php/webmedia/article/view/46076),
  [Mobile Time](https://www.mobiletime.com.br/noticias/26/10/2022/apps-ganham-norma-tecnica-de-acessibilidade-da-abnt/)
- Web Bluetooth: [caniuse](https://caniuse.com/web-bluetooth),
  [WebKit](https://bugs.webkit.org/show_bug.cgi?id=101034)
- Compose on iPhone: [stable release](https://blog.jetbrains.com/kotlin/2025/05/compose-multiplatform-1-8-0-released-compose-multiplatform-for-ios-is-stable-and-production-ready/),
  [accessibility](https://kotlinlang.org/docs/multiplatform/compose-ios-accessibility.html)
- Flutter: [screen readers](https://docs.flutter.dev/ui/accessibility/assistive-technologies)
- GPL and Apple's store: [the VLC case](https://www.computerworld.com/article/1347653/gplv2-blocks-vlc-from-apple-s-app-store.html)
- Android Studio: [requirements](https://developer.android.com/studio/install)
