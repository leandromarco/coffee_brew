# Coffee Brew

A free, accessible app for brewing coffee with a scale. It is for everyone and designed from the start for
blind and low-vision people. "Coffee Brew" is a working name.

## Where things are

- **Constitution:** `.specify/memory/constitution.md` (principles, privacy, licences, quality gates).
- **Owner's original notes**, in Portuguese: `app-balanca-acaia.md`. Read only.
- **References, corrections and decisions:** `references.md`.
- **Current feature:** `specs/001-brew-app/`: `spec.md`, `checklists/` and, later, the plan, research,
  tasks and `study-guide.md`.
- **Commit review:** `prompts/review-commits.md`.

## Languages

- Talk to the owner in Brazilian Portuguese. They read with low vision, large text and a magnifier:
  - keep replies short, with no wide tables;
  - give your suggestion first;
  - ask one question at a time.
- Documents, code, comments, tests and commit messages are in English.
- Everything the person sees or hears in the app is in Brazilian Portuguese and English.

## Working rules

- Work on the feature branch (today, `001-brew-app`), never directly on `main`.
- **Ask before installing anything or asking for a new permission.**
- Write each step's tests with its code, without network and without real data.
- **NEVER start Orca, or any other screen reader, in the owner's desktop session.** On 2026-12-15 it
  crashed GNOME Shell. Screen-reader tests run on the phone.
- **Computers:**
  - **Building and testing** happen on the owner's Precision: a 12th-generation Intel Core i7, 64 GB of
    memory and an NVIDIA RTX A1000. Task T001 records its exact model, its system and what is installed.
  - **The older computer**, where the documents were written, has 7.7 GB of memory, a CPU without AVX2
    and no Android SDK. Do not build there, and check `free -h` before any heavy work on it.
  - Test on the real phone, not an emulator.
- **Secrets** never appear in the repository, logs, tool output, error messages or commits.
- **Recorded packets** carry no personal data, no keys and no Bluetooth addresses of scales.
- **Code from other projects:** never copy or translate code from pyacaia, Beanconqueror or any other
  GPL or AGPL project. Record where each scale protocol came from.
- **Commits:**
  - Small and local, one logical step each, with that step's code and its passing tests.
  - The message follows `type(area): summary`, with a short body that explains why and cites the task
    (`Task: T018`), so the history can be studied.
- **Never send anything to GitHub** (`git push`, pull request) without the owner's yes.
- **At the end of each phase, in this order:**
  1. review each commit as in `prompts/review-commits.md`;
  2. add the phase to `specs/001-brew-app/study-guide.md`, in English;
  3. stop and say what was done, what passed the tests and what is pending;
  4. ask the owner whether to send the phase to GitHub, and push only if they say yes.

## Commands

To be filled in after the plan.
