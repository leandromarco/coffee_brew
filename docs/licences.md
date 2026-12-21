# Licences of what comes from others

Coffee Brew is free software under GPL-3.0-or-later, with an additional permission for app stores. See
[LICENSE](../LICENSE) and [LICENSE-EXCEPTION.md](../LICENSE-EXCEPTION.md).

This file records the licence of everything that was not written for this project: what is built into the
app, and the files of other projects kept in this repository. Only free licences compatible with the app's
are accepted ([research.md](../specs/001-brew-app/research.md), R22).

## Built into the app

Nothing yet. Each library, typeface, voice and illustration is added here by the task that brings it in,
with its licence and where it came from.

## Files of other projects kept in this repository

These files are tools for writing the documents. They are not part of the app.

### Spec Kit 1.5.0

- **What it is**: the commands, scripts and templates that lead from the constitution to the tasks.
- **Where it came from**: <https://github.com/github/spec-kit>
- **Licence**: MIT.
- **Its files here**:
  - `.claude/skills/speckit-*/SKILL.md`
  - `.specify/scripts/`, `.specify/templates/`, `.specify/workflows/` and `.specify/integrations/`
  - `.specify/.gitignore`, `.specify/init-options.json`, `.specify/integration.json` and
    `.specify/memory/.constitution-template.json`
- **Ours, not Spec Kit's**: the documents written with those templates, such as
  `.specify/memory/constitution.md` and everything under `specs/`.

```text
MIT License

Copyright GitHub, Inc.

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
```
