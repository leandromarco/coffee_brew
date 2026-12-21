# Contract: the copy in a file

**Code**: `shared/…/data` (format and rules) and `androidApp/…/platform` (choosing the file) |
**Research**: R16 | **Principle**: IX of the [constitution](../../../.specify/memory/constitution.md)

The copy is how a person protects their methods, recipes, vessels and history without an account or
internet (story 9, FR-065). It is the only interface this version offers to the outside.

## The file

- One JSON file in UTF-8, named `coffee-brew-2026-12-20.json` with the day it was saved.
- Saved and opened through the system's file picker. The app asks for no storage permission.
- It is not encrypted, and the screen says so before saving.

```json
{
  "format": "coffee-brew-copy",
  "version": 1,
  "createdAt": "2026-12-20T18:30:00Z",
  "appVersion": "0.1.0",
  "methods": [],
  "recipes": [],
  "vessels": [],
  "brews": []
}
```

- Each item has the fields of [data-model.md](../data-model.md), with the same names.
- A recipe carries its steps in order.
- A brew carries its three snapshots, its step log and its samples, as two lists of the same length:
  milliseconds since the start and milligrams.
- Deleted items are not included.

## What never goes into the file

- Known scales and their Bluetooth addresses.
- Settings.
- Anything about the phone or the person.

## Bringing a copy back

1. The whole file is read and checked first. If anything is wrong, **nothing changes**, and the app
   says why in plain words: not a copy from this app, damaged, or from a newer version.
2. The screen says what the file has (how many methods, recipes, vessels and brews) and waits for the
   person's choice.
3. Then, item by item:
   - The same identifier and the same content: skipped, counted as "already here".
   - A new identifier and a name nobody uses: added.
   - **A different content under the same identifier or the same name: both stay.** The one from the
     file gets a label with the copy's date after its name. Nothing is overwritten (story 9,
     scenario 2).
4. The result says how many were added, how many were already here and how many were kept beside an
   existing one.

A recipe from the file keeps pointing to its method and its vessel from the file. If one of them was
kept beside an existing one, the recipe points to the labelled one.

## Versions

- `version` is a whole number. This version writes 1.
- The app reads every version up to its own. A newer one is refused, with the advice to update the
  app.
- A field the app does not know is ignored. A required field that is missing makes the file damaged.

## Limits

- Names up to 60 characters; weights within the scale's capacity; the same rules as registration.
- A file above 100 MB is refused before it is read.

## Required tests

- Save, delete everything, bring back: every recipe, vessel and brew returns the same (SC-014).
- A recipe that differs from one in the app under the same name: both stay, labelled.
- Bringing the same copy back twice adds nothing the second time.
- A damaged file, an empty file, a file from another app and one from a newer version: nothing
  changes, and each gets its own reason.
- No Bluetooth address and no setting in a saved file.
- A copy made on one language setting opens the same on the other.
