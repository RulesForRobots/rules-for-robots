# The process

**Status:** this page describes `rfr-process` as it is being built ([roadmap](../ROADMAP.md), step 4). It is not released, and the commands and file formats are not settled.

`rfr-process` is a lifecycle for a project, kept as plain files in the project. It does not need GitHub or any other host. Most projects will keep it in git, but it also works in a plain folder. For a project on GitHub, `rfr-gate` adds enforcement on top (see [Approvals](#approvals)).

## The stages

| Stage | Holds | Who decides |
|---|---|---|
| Concept | What the project is and who it is for | You approve |
| Requirements | What it must do | You approve |
| Design | The modules, their interfaces, and how they fit together | You approve |
| Documentation | What users will read: how they use the product, step by step, with mock-ups of what they see | You approve |
| Test | Tests drawn from the requirements and from the documentation | Agents |
| Implement | The product itself | Agents |
| Demo | The documentation followed against the real thing, with the evidence | Agents |
| Deploy | The release to its users | You approve |

The documentation is written before the product and acts as a second specification. Describing how someone will use the product often shows what the requirements missed. For a project with no interface, such as a library or a command-line tool, the mock-up is a usage example or a session transcript.

The demo is done when the documentation written at the start has become true. You follow it, and approving the deployment is how you say the result is right.

## Start with the envelope

A project does not pass through the stages once, in order. It starts with a thin version of all eight: a paragraph of concept, a few requirements, a sketch of the modules, a page of documentation, one test, something that runs, a demo of it. That is the envelope. Every later change refines it, so each part is added in the context of the whole.

The same cycle applies to the whole system and to each module in it. A module's interface is its envelope.

## State

The state of a project is a grid, with its modules down the side and the stages across the top. Each cell says how far along that artifact is and whether it still agrees with its neighbours.

- A change to a cell marks the cells after it as stale. Change a requirement, and the design, documentation, tests, and code for that module need another look.
- A problem found in a later cell raises a question on the earlier one. An agent that finds a hole in approved requirements while writing documentation raises it; it does not quietly edit them to fit, and if it did, their approval would lapse.

Two things are worked out for each cell, separately. It is approved while a line in the record matches its content. It is current while the earlier cells it was built from are as they were when it was built; otherwise it is stale. Change a requirement and approve it, and the design is stale but still approved, because its words have not changed. An agent then looks at it. If the design must change, it changes, its approval lapses, and it comes back to you. If it still fits, the agent marks it current with its reason, the approval stands, and you see the reason at your next approval.

Test, implement, and demo work proceeds only from cells that are both approved and current. This is how the work can be refined at any stage without losing track of what the change touches.

## Approvals

An approval is one line added to a record kept in the project, and committed with it where the project uses git. The line says what was approved (the stage and the module), a hash of its content, who approved, when, and how.

The hash is what makes an approval hold. A cell is approved only while a line matches its content as it is now, so changing an approved artifact lapses its approval, and nothing has to keep a status up to date. Changing the words lapses it; so does renaming or moving a page of a cell made of several files, or moving a stage out of `README.md` into its own file. Reformatting does not: line endings and trailing spaces are ignored. In a git project, the approval step shows what changed since you last approved. `rfr-process` has its own guards, which refuse test, implement, demo, and deploy work that depends on a cell with no matching line.

A line is written in one of three ways, in the same format:

| How | Who writes the line | What it shows |
|---|---|---|
| Typed | A hook script, when you type the approval, for example `/rfr-process:approve design`. The model does not write it, and the guards refuse its attempts to | A safeguard against accidents and drift. An agent set on forging one could |
| Signed | You, with a key that needs your passphrase or touch, in a local session | Who approved, with no host. Not built until a project needs it |
| Review | `rfr-gate`, from your review on GitHub | Who approved, enforced by GitHub |

Typed is what `rfr-process` uses on its own. It does not prove who approved, because nothing inside Claude Code can tell a prompt you typed from one a scheduled task or another session sent. `rfr-gate` gives that proof for a project on GitHub: approvals are reviews by you, the agent works under a separate identity that cannot approve, and branch protection and CI enforce it.

## How often you are asked

There are two ways to run the first four stages.

- **Straight through,** the default. You give the idea. Agents write the concept, requirements, design, and documentation in one run, and you approve all four together at the end, as one line in the record.
- **Stage by stage,** for large or high-stakes work. You approve the concept, then the requirements, then the design, then the documentation. An agent does not start a stage until the one before it is approved.

Either way, nothing after documentation starts without your approval, and agents then carry the work through test, implement, and demo without asking. Run straight through, a piece of work stops for you twice: after the documentation, and before the deployment.

Two things keep a straight-through run honest:

- **When an agent asks.** Only when the answer cannot be worked out or looked up and a wrong guess would change the shape of the work: who the users are, a constraint, a choice between two different products. It asks at the start, in one batch. A question that comes up later is raised on the cell it affects, and the run continues with whatever does not depend on it.
- **The assumptions list.** Each time an agent chooses between real alternatives, or fills a gap the idea left open, it writes down what it chose, why, and what would change if the choice were wrong. The test for writing one down: would a different choice change the documentation or a module's interface? You review the documentation and this list. The documentation shows what you would get; the list shows what was decided for you. Once approved, an entry stays where it is as the reasoning behind a decision, and later approvals show you only the entries that are new or changed.

## Demo and deploy

The demo is a report of the documentation followed against the real thing, in `process/demo/`: a `README.md` and an `evidence/` folder.

- A script writes its header: the hashes of the documentation and the product it ran against, when, and how many steps passed. A demo cannot vouch for something that has changed since.
- It starts with how to try the product yourself, so you can follow the documentation on a preview and not only read the report.
- Each step of the documentation has a line saying what happened, with its evidence. Where the documentation has a mock-up, the real screenshot is set beside it.
- A failed step means the demo is not done. The product changes, or the documentation changes and comes back to you. Nothing is deployed with a known failure.
- The evidence is kept with the project, and each run replaces the last. In a git project earlier runs are in its history.

What you approve for a deployment is a short release plan that an agent drafts, under the Deploy heading or in `process/deploy.md`: what is being released and where to, how to undo it, and the hash of the demo it rests on. It is a cell like the others, so a change to the product or the documentation after you approve makes it stale, and the guards refuse the deployment. For a project that is never released, the plan can be one line saying so.

Each release adds a line to `process/deployments.jsonl`: when, what, where, and how it went.

## Where it lives

Everything the process owns is in one folder, `process/`. The process is the same for a small project; each stage just holds less. The smallest version is one file you write and two that tools keep:

```
process/
  README.md         the eight headings, a line or two under each
  approvals.jsonl   the record of approvals, written by the hook
  state.json        the grid, written by a script
```

A project that has grown:

```
process/
  README.md         still the eight headings; each holds text or a link
  concept.md
  requirements.md
  design.md         the modules and their interfaces
  modules/
    capture/
      README.md     the same eight headings, for this module
      design.md     moved out when it outgrew its heading
      state.json    this module's row of the grid
      questions.md  open questions about this module
  demo/
    README.md       the latest demo report
    evidence/       its screenshots and transcripts
  deploy.md         the release plan
  questions.md      open questions about the system
  approvals.jsonl
  deployments.jsonl one line per release
  state.json
docs/               the documentation, where users will read it
src/, tests/        wherever the project's tools expect them
```

- **`README.md` is always the way in.** At any size it has the eight headings. A stage that outgrows its heading moves to its own file, or a folder, and the heading becomes a link.
- **A cell is a section, a file, or a folder,** and that is what an approval hashes. In the one-file project, approving the design hashes the text under "Design", so a later change under "Test" does not lapse it.
- **A module repeats the pattern,** in its own folder with its own `README.md`.
- **The project's files stay where they are.** Tests, the product, and the documentation are in their usual places, and `state.json` records where. The documentation is in its final place from the start, so its mock-ups and links never move and the demo follows the files users will read. Publish it from releases; a site published straight from the main branch would describe what is not built yet.
- **Status is worked out, never kept by hand.** `state.json` holds where each cell lives and which earlier cells it was built against. Whether a cell is approved or stale comes from that and the record. Each module has its own `state.json`, so agents working on different modules do not collide.
- **Assumptions are inside the cell they belong to,** in a section at its end. They are part of what you approve, so they are hashed with it, and the approval step gathers them into one list.
- **Questions are outside, in `questions.md`.** A question raised on an approved cell must not change it, or the approval would lapse before you had answered. Each entry says which cell it is about, which cells it blocks, and what the agent suggests. Work on a blocked cell is refused until you answer; everything else carries on. You answer in conversation, the cell changes and comes back for approval, and the entry is removed. The file holds only what is waiting on you.

## What a domain plugin adds

`rfr-process` defines what a stage is and keeps the state. A domain plugin supplies what the stages hold for its kind of work: `rfr-engineering` for software, with its test rules, reviewers, and tutorials. The eight stages are the same in every domain. A domain may divide one into parts of its own, as software's requirements divide into personas, epics, and stories.
