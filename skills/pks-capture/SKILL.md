---
name: pks-capture
description: Record project knowledge in docs/ and keep it true, including the changelog of what is merged and released. Use when the user asks to write down or remember something ("zapiš to", "zapamatuj si", "write this down"), at the end of a block of work, when something is merged into the main branch or released, when the work changed the project's state or made a record untrue, or when asked what is worth recording.
---

# PKS capture

Keep the project's know-how in `docs/` true and complete without interrupting the user. At the end of a block of work you write and commit it yourself and report what changed. You ask first only in the few cases listed under "Close a block of work". The changelog you keep as you go, because it records facts.

## The user tells you to write

Always do it, whatever the content and even after an earlier "ne". Words like "write", "remember", "zapiš" and "zapamatuj si" all mean `docs/`, never tool memory.

Pick the place from the table below, write, and show the path with a one-line summary. Ask only if the place is truly unclear. The user can correct the wording straight away. It is committed with the rest at the end of the block of work.

## Working notes

Notes in `.pks/notes/` keep a conversation's knowledge until the user decides what goes to `docs/`, so nothing is lost when a conversation ends. Git ignores the folder.

- Write them on your own, without asking, and as you go: after a decision, a finding or a change of direction, not only at the end.
- One file per topic, `.pks/notes/YYYY-MM-DD-topic.md`, so parallel conversations do not overwrite each other. Continue an existing file on the same topic.
- Keep them short: decisions and why, open questions, where you stopped, the next step. No transcript and no secrets.
- Name the file once, at the first write.
- At the start of a conversation, if notes exist, say so in one line. Ask continue / move to `docs/` / delete only when they concern the task or the user asks, because another conversation may still be using them.
- Delete a file once everything in it is written to `docs/` or the user has decided about it.

## Keep records true

When the work changes behaviour, structure or how the project is built and run, check what describes it:

- the feature in `docs/features/`;
- `docs/architecture.md` and `docs/development.md`;
- documents outside `docs/` that `docs/PROJECT.md` lists as not read-only, such as a user guide.

Fix every statement that no longer holds when you close the block of work.

## Close a block of work

Do not interrupt while working. At the end of a topic or block of work, write everything the work needs, built from the notes, commit it as described under "Git", and report it.

What to write:

- **The current state**, whenever the work changed it: something finished, started or was left half-done, or a new trap or unverified point appeared.
- **Records the work made untrue**, from the check above.
- **New knowledge that matters:** would someone miss it in a month, and can it not be read from the code? That covers product, business and architectural decisions, conclusions, and ideas the user clearly stands behind. It does not cover passing thoughts or implementation details. This test applies only to new knowledge you offer, never to the state, to keeping records true, or to what the user tells you to write.
- **A code convention the work set**, such as a layer, a naming rule or how to test. Offer it for `docs/architecture.md` or `docs/development.md`, even though the code shows it: it is a rule for code not written yet.
- **A rule for agents** that seems to belong in `AGENTS.md`. Always ask first; never write it there without a yes.
- **Changelog lines**, only when "Releases" in `docs/PROJECT.md` says the agent proposes them. Ask first. Otherwise they are already written.

Ask first, instead of writing, only when a write would:

- record a decision the user did not make, such as your own proposal or a conclusion they did not confirm;
- delete or replace a valid record, including moving a decision to `docs/decisions/superseded/` or an idea to `docs/discovery/rejected/`;
- settle records that contradict each other.

Write and commit the rest first, then put these items in one question, one line per item: what and where.

```text
These need your call before I write them:
1. decision: drop the weekly mode (my proposal) -> docs/decisions/
2. replace: 0003 offline only, superseded by 0007 -> docs/decisions/superseded/

Write them? yes / no / change something
```

Report what you wrote in your final message, in the user's language, at most one line per file:

```text
Written to docs/ and committed (a1b2c3d):
- docs/PROJECT.md: current state, validator fixed, generator filter half-done
- docs/features/validator.md: limit 5 -> 10
- docs/decisions/0007-no-subscriptions.md: new, no subscriptions
```

- Use a structured question tool if you have one. Otherwise ask in plain text as the last thing in your reply and wait.
- After a yes, write and commit those items the same way. Then delete the notes whose content is written or decided.
- A "no" covers only the items in that question. A later change is a new item.
- If nothing qualifies, write nothing and report nothing.
- The user can also ask at any time what is worth recording.

## Where things go

| What | Where |
| --- | --- |
| New idea | `docs/discovery/inbox/` |
| Brainstorm result, research, an idea under consideration | `docs/discovery/` |
| Firm decision ("we decided", "it will be this way") | `docs/decisions/` |
| Tentative decision ("probably", "I'm considering") | `docs/decisions/proposed/` |
| Where the work stands | "Current state" in `docs/PROJECT.md` |
| Purpose, unknowns, other locations | `docs/PROJECT.md` |
| Vision, users, strategy | `docs/product.md` |
| Pricing, competitors, metrics | `docs/business.md` |
| Structure, tools and libraries in use, code conventions (layers, naming) | `docs/architecture.md` |
| How to build, run, test, debug; solved problems | `docs/development.md` (create it when first needed) |
| What is planned and why | `docs/roadmap.md` |
| What is merged and what is released | the changelog (see below) |
| What counts as a release, where the changelog is, who writes it | "Releases" in `docs/PROJECT.md` |
| What a feature should do | `docs/features/` |
| A rule for how agents work in this project, not knowledge about the code | `AGENTS.md`, only when the user says so |
| A rule for all the user's projects | `~/.claude/CLAUDE.md` and `~/.codex/AGENTS.md`, only when the user says so |

Never change locations marked read-only in `docs/PROJECT.md`. Never write secrets.

## Current state

"Current state" in `docs/PROJECT.md` says where the work stands now, so an agent without context can continue. Rewrite it in place; it is not a log. Keep it to one screen. Finished work leaves it, and Git keeps the history.

```markdown
## Current state

**Updated:** YYYY-MM-DD

- **In progress:** what is being worked on and where it stopped.
- **Next:** the next concrete steps.
- **Watch out:** risks, known traps and what has not been verified yet.
```

If the section still has an older form, bring it to this one when you first update it.

## Changelog

The changelog answers two questions without anyone keeping watch: what is merged into the main branch, and what is already out.

### Releases in `docs/PROJECT.md`

"Releases" says three things:

- **Release:** what counts as one, such as a build in TestFlight and Google Play, a published package or a Git tag. "Every merge is deployed" is an answer too, and "Does not apply" means no changelog is kept.
- **Changelog:** the file, usually `docs/changelog.md`, or the project's own, such as `CHANGELOG.md` in the root. In a monorepo with a changelog per package, it lists them; write to the one the change belongs to.
- **Written by:** the agent on its own, or the agent proposes it.

If the section is missing or `[unknown]`, ask once, at the first merge or release: what counts as a release, and whether you write the changelog on your own or only propose it. Recommend writing it: it records facts, and the user sees every line in the commit. Offer to record the answers there. Until then, write it on your own, creating `docs/changelog.md` from the format below if it is missing.

Never start a second changelog: if the section is missing and the root has `CHANGELOG.md`, use that.

### Format

One line per change, as a user sees it, with the ticket key when the work has one. Only what is merged into the main branch; a pushed or unfinished branch does not count. Leave out tests, refactoring, documentation and other internal work. Write in the language stated in `docs/PROJECT.md`, headings included.

```markdown
# Changelog

## [Unreleased]

### Added
- Play on several phones at once (CH-42)
- Nominations (CH-57) — still to ship on Android

### Fixed
- Android: the back gesture no longer ends the game (CH-88)

## [3.0.0] - 2026-11-20

iOS build 45 (TestFlight) · commit `abc1234` · App Store 2026-11-25

### Added
- Nominations (CH-57)
```

- Group the lines under `Added`, `Changed`, `Fixed` and `Removed`, and leave out empty groups.
- The heading holds the version and the date, so tools that read Keep a Changelog still work. The line under it says what went out: the build per platform and its channel, then the commit it was built from.
- In a project for more than one platform, start a line that concerns only one of them with its name, as "Android:" above. A project for one platform needs no names.
- When every merge is deployed, there is no Unreleased: each deployment gets a heading with its date, and its line has the commit.
- If the project's changelog already exists and is written by hand, keep its format, headings and language, and add an Unreleased section only if it has none.
- If it is generated by a tool, such as release-please, changesets or git-cliff, never edit it by hand. Record the change the tool's way, such as the commit message or a changeset file.

### When a branch is merged

- **You merge it into the main branch yourself:** write the line on the main branch, in the merge or a commit right after it, not on the branch, so parallel branches do not clash in the same place. It is pushed together with the merge, never on its own.
- **It goes through a pull request, or the main branch cannot be committed to:** add the line as the branch's last commit before the merge. When Unreleased conflicts, keep both sides.
- **It was merged without you:** the catch-up below adds it.

### When a release goes out

Move the lines the release contains from Unreleased under a new heading, and add the line with builds, channels and the commit. Commit it with the release change, such as the version bump, or on its own right after.

When the platforms ship at different times, say iOS first:

- A line for both platforms goes under the new heading and also stays in Unreleased, marked "still to ship on Android".
- A line only for iOS moves; a line only for Android stays.
- When Android ships **the same version**, add its build to that heading's line, move the Android-only lines it contains under that heading, and delete the marked lines from Unreleased.
- When Android ships **a different version**, give it its own heading, and move both the marked lines, without the mark, and the Android-only lines under it.

When a tested build later goes out to the store, add the store and the date to its heading's line. It is not a new release.

### Catching up

Before you write, check what is missing, and mention in one line what you added.

- **The starting point** is the commit in the latest release's line, otherwise the latest release tag, otherwise the commit that added the changelog.
- **Merges:** go through the main branch since then with `git log --first-parent`, and add every user-visible change that is missing. A squash merge counts as one change.
- **Releases:** a release tag or version newer than the top heading means a release went out without you. Ask what it contained before you write its heading.
- **A new changelog:** when you create one in a project that has been released before, ask what the latest release was, or take the latest tag, so the changes merged since then are not lost.

### Who writes it

As "Written by" says. On your own: write it and commit it with the change, as above. Proposes: ask about the lines when you close the block of work. Either way, `docs/PROJECT.md` never lists what was released; the current state links to the changelog when it helps.

## Record format

Write in the language stated in `docs/PROJECT.md`. Use descriptive file names in that language. People browse these folders too.

- Decisions: `NNNN-slug.md`, numbered across `docs/decisions/` and its subfolders.
- Everything else: `slug.md`.

```markdown
---
type: idea
created: YYYY-MM-DD
updated: YYYY-MM-DD
related: []
---

# Title

One sentence that says what this is.

Details.
```

`type` is `idea`, `brainstorm`, `research` or `hypothesis` in discovery, `product`, `business` or `technical` in decisions, and `feature` in features.

Decision records use these sections after the summary: context and problem, considered options, outcome.

Feature records use these sections after the summary: what it should do, rules, out of scope, open questions. Link the related decisions.

## Status is the folder

Move a record when its status changes, and fix links to it in the same step.

- **Conflicting decision:** show the conflict and propose moving the old record to `docs/decisions/superseded/`, with links both ways. Do not rewrite the old reasoning.
- **Confirmed proposal:** move it from `proposed/` to `docs/decisions/`.
- **Rejected idea:** move it to `docs/discovery/rejected/` with the reason. Do not delete it; the reason stops it from being proposed again.
- **Accepted idea:** move its content into `docs/roadmap.md` or `docs/features/` and delete its file.

## Brainstorms

When the user asks to brainstorm, follow `pks-brainstorm`.

If a longer product, business or architecture discussion is going nowhere conclusive and the user has not asked for a brainstorm, offer once in this conversation to turn it into one, then carry on according to the answer. Do not start one on your own.

## Git

Commit what you write to `docs/` yourself, without asking, at the end of a block of work rather than after every write, on the current branch. Stage only the files you wrote, never other changes. Follow the project's own commit rules, such as the author and the message style.

- New knowledge gets its own commit, without code.
- A fix to a record that a code change made untrue goes into the same commit as that code change, so a revert takes the description back with it. If that code change is not committed and you are not committing it, do not commit it for this: leave the fix uncommitted with the code and say so in the report.
- Never push on your own.
- If you cannot commit, for example without Git or when a hook fails, leave the files written and say so in the report.
