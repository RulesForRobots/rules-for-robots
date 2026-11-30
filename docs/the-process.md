# The process

**Status:** this page describes `rfr-process` as it is being built ([roadmap](../ROADMAP.md), step 4). It is not released, and the file names and commands are not settled.

`rfr-process` is a lifecycle for a project, kept as plain files in the project. It does not need GitHub or any other host; it works in a folder with no remote. For a project on GitHub, `rfr-gate` adds enforcement on top (see [Approvals](#approvals)).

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

This is how the work can be refined at any stage without losing track of what the change touches.

## Approvals

An approval is one line added to a record committed to the project. The line says what was approved (the stage and the module), a hash of its content, who approved, when, and how.

The hash is what makes an approval hold. A cell is approved only while a line matches its content as it is now, so changing an approved artifact lapses its approval, and nothing has to keep a status up to date. The `rfr-core` guards refuse test, implement, demo, and deploy work that depends on a cell with no matching line.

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
- **The assumptions list.** Each time an agent chooses between real alternatives, or fills a gap the idea left open, it writes down what it chose and why. You review the documentation and this list. The documentation shows what you would get; the list shows what was decided for you.

## Size

The process is the same for a small project; each stage just holds less. The smallest version is one file with the eight headings and a line or two under each. A stage moves to its own file when it outgrows that, and to a folder per module when the project has modules.

## What a domain plugin adds

`rfr-process` defines what a stage is and keeps the state. A domain plugin supplies what the stages hold for its kind of work: `rfr-engineering` for software, with its test rules, reviewers, and tutorials.
