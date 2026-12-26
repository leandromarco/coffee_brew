# Study guide: Coffee Brew

The commits on branch `001-brew-app` tell how the app was built, one step at a time. This guide groups
them by subject, in the order worth reading. Each step depends only on the earlier ones.

To read a commit, run `git show <hash>`. It shows the message, the reason and the code. To see only the
files, run `git show --stat <hash>`. Other documents help along the way:

- the tasks (T001 and others) are in `tasks.md`;
- the decisions are in `research.md`;
- the principles are in `.specify/memory/constitution.md`.

A phase is added here at its end, after the commit review in `prompts/review-commits.md` and before
anything is pushed. Each entry gives the short hash and what the commit teaches. They are written as
lists, not tables, so they read well with a magnifier and a screen reader.

## Before the code: the documents

Read these first. They say what the app is, for whom, and how it will be built. No code exists yet.

**Tools and rules**

- `ed00eab` Spec Kit is set up: the commands that lead from the constitution to the tasks.
- `f5d826f` The working rules in `CLAUDE.md`, the commit review and this guide.
- `5bcff38` The licence, added the day the repository became public: the text of GPL-3.0, the permission
  for app stores and the notice of other people's files. It shows a task done ahead of its phase and
  marked as done in the task list.

**What the app is**

- `490a257` The owner's original notes, in Portuguese, kept as written.
- `301a789` The references: what the notes got wrong, the research on other scale brands, and the owner's
  decisions.
- `1743ab4` The constitution: the ten principles every later decision is checked against.
- `9c5b8bd` The specification: nine stories, 66 requirements and 19 goals, with no technology in it.
- `8cb6f71` A clarification that came after the plan had started: decimals in speech. It shows how an
  answer enters the spec.

**How it will be built**

- `6537af5` The plan, the research with a reason for each decision, the data model and the contracts. Each
  contract ends with the tests it requires.
- `4c7a03a` A decision taken after the plan: what is heard when the app tares by itself. The same answer is
  written in the spec, the research and two contracts, so none of them contradicts another.
- `57e0597` The build machine changes. It shows which documents a fact like this touches.
- `2fd33ac` The tasks: 146 steps in 11 phases, with the proofs on the real phone first and the accessibility
  tests inside each feature.

**What the analysis changed**

`/speckit-analyze` compares the spec, the plan, the contracts and the tasks with the constitution, and
changes nothing by itself. These commits are what came out of it, one decision in each.

- `6358c5a` The corrections that needed no decision, and the languages: a new language enters with its
  texts, without changing the code. Compare `Settings.language` before and after in `data-model.md`.
- `b039e1e` An amendment to the constitution, from 1.1.0 to 1.1.1. A fact about a real scale, which tares
  by itself, showed that a principle said more than was meant. The principle changes first, with its
  reason, and then every document that depends on it. Research R26 holds what the makers' manuals say.
- `f04315b` Trouble in sensor mode: a rule with an exception, and why the exception is the simpler thing for
  the person. One new phrase and one sound renamed, followed through the contracts and the tasks.
- `fa85fcd` Every permission in one list, approved once. It shows how an open doubt is kept honest: the
  list says what a proof on the phone still has to confirm.
- `1a7d1c7` A principle that had no place where it applied gets two, each with its test.
- `7235e50` The application identifier, chosen before the first build because it cannot change later.

**What waits for later**

- `24b0390` A document of new ideas arrives after the plan is closed: commands by voice and local AI. Each
  idea gets a place, in this feature, in the next one or in a second version, and what was already
  approved does not move. The commit also names the phones of the tests and what each one is for.
- `f332ac8` The build machine and its tools change before any code exists. It shows the rule for versions: a
  version is pinned only with a written reason, and a reason that was only read second-hand is given to a
  proof to confirm.
