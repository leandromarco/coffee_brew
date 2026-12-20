# Reviewing a phase's commits

Do this review at the end of each phase, before the study guide and before anything is sent to GitHub. It
only reads. Change no file or commit without the owner's approval, except mechanical fixes that exist
only on this computer.

## What to review

The branch's commits that have not been pushed yet, oldest first:
`git log --reverse origin/001-brew-app..001-brew-app`. Before the first push, review the whole branch.

## What to check in each commit

1. **Size:** one logical step only, with no unrelated changes.
2. **Tests:** the code and the tests for that step come together and pass in that commit.
   - Check this in a temporary copy outside the repository (`git worktree`).
   - Build the copy and run the fast tests for the part the commit changes.
   - Remove the copy at the end.
   - Mind the memory: check `free -h` first and run one build at a time.
3. **Message:** in English, `type(area): summary`, with a short body that explains why and cites the
   task.
4. **Languages:** names, comments and tests are in English. What the person reads or hears is in both
   Brazilian Portuguese and English, with nothing missing in either.
5. **Licences:** nothing copied or translated from GPL or AGPL code. Every new dependency, voice, font
   or illustration has a compatible free licence, recorded in the repository.
6. **Privacy:** no personal data, phone number, email, key, password or scale Bluetooth address, recorded
   packets included.
7. **Tasks:** each task marked [X] has at least one commit that cites it. A half-done task is annotated
   with what is missing.

## What to check across the whole phase

- Read in order, the history tells how the app was built. Each step depends only on the earlier ones.
- The full test suite passes at the tip of the branch.
- The accessibility reviewer has run on every new or changed screen, with no open finding.

## How to answer

- Start with one sentence saying whether the history is good for study.
- List the problems, each with the short hash, what is wrong and the suggested fix.
- If a fix needs history to be rewritten, show the plan and wait for approval. Never rewrite what was
  already pushed.
- Then add the phase to `specs/001-brew-app/study-guide.md`, in English: the commits grouped by subject,
  with what each one teaches.
