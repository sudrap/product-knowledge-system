<!-- PKS:START -->
## Product knowledge (PKS)

Know-how lives in `docs/`. At the start of every conversation, read `docs/PROJECT.md` unless it is already loaded, and list `.pks/notes/`. If notes are there, say so in one line. Ask whether to continue from them, move them to `docs/`, or delete them only when they concern the task or the user asks. Beyond that, read only what the task needs, never all of it:

- `docs/PROJECT.md`: purpose, current state, releases, unknowns, other locations
- `docs/product.md`: vision, users, strategy
- `docs/business.md`: pricing, competitors, metrics
- `docs/architecture.md`: structure, tech stack and code conventions
- `docs/roadmap.md`: what is planned and why
- `docs/development.md`: build, run, test, debug, solved problems
- `docs/changelog.md`: what is merged and what is released, unless `docs/PROJECT.md` names another file
- `docs/decisions/`: valid decisions; `proposed/` await confirmation, `superseded/` were replaced
- `docs/discovery/`: ideas under consideration; `inbox/` unprocessed, `rejected/` rejected
- `docs/features/`: feature specifications

Some of these appear only once they hold content. List a folder and open records by name. On questions and before any work, check the related records: the feature the work touches and decisions on that area. Before writing or changing code, read `docs/architecture.md` and `docs/development.md`; read `docs/development.md` also before building, running or debugging. Say when something applies or conflicts.

While you work, keep notes on your own in `.pks/notes/YYYY-MM-DD-topic.md`: decisions and why, open questions, where you stopped, the next step. A new topic gets a new file, so parallel conversations do not mix. Start the file at the first change, decision or finding, even in a short task, so nothing is lost if the conversation ends. Git ignores the folder. After changing behaviour, structure or how the project is built and run, check the records that describe it.

When told to write or remember something, write it to `docs/`, never to tool memory, and show where. Apart from that and the changelog, do not write to `docs/` or interrupt while you work. At the end of a block of work, write on your own everything the work needs: the current state in `docs/PROJECT.md` when it changed, records the work made untrue, and new knowledge that matters. Commit it without asking, then say in your final message what changed where, at most one line per file. Ask first, in one question, only before recording a decision the user did not make, deleting or replacing a valid record, or settling records that contradict each other. The `pks-capture` skill has the details.

Keep the changelog of what is merged into the main branch and what is released, following the `pks-capture` skill, whenever you merge a branch, prepare one for a pull request, or a release goes out, whichever skill, script or instruction does it. "Releases" in `docs/PROJECT.md` says where it is, what counts as a release, and whether you write it on your own or only propose it. If it does not say, keep `docs/changelog.md` on your own anyway, creating it if needed, and ask once to record "Releases".

When asked to brainstorm, follow the `pks-brainstorm` skill. Do not start one on your own: if a longer product, business or architecture discussion has no conclusion, offer it once.

The project's rules for every agent live in `AGENTS.md`. `CLAUDE.md` imports it and holds only what is for Claude alone. Never copy a rule between them. What an agent needs to know about the code, such as conventions, layers, naming and how to test, lives in `docs/architecture.md` and `docs/development.md`, not in `AGENTS.md`. Change either file only when the user asks, show the exact change first, and never edit inside this PKS block.

Write records in the language stated in `docs/PROJECT.md`. Never change locations listed as read-only there.
<!-- PKS:END -->
