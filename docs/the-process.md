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
- A problem found in a later cell raises a question on the earlier one. An agent that finds a hole in the requirements while writing documentation asks; it does not edit an approved artifact to fit.

This is how the work can be refined at any stage without losing track of what the change touches.

## Approvals

An approval is a decision record committed to the project. The `rfr-core` guards refuse to let an agent write one, and refuse work that depends on a decision nobody has approved.

Approve the envelope once, and agents carry it through test, implement, and demo without asking. The next thing you see is the demo and the request to deploy.

Without the gate, the record is evidence and a safeguard against accidents and drift. It does not prove who approved. `rfr-gate` does that for a project on GitHub: approvals are reviews by you, the agent works under a separate identity that cannot approve, and branch protection and CI enforce it.

## Size

The process is the same for a small project; each stage just holds less. The smallest version is one file with the eight headings and a line or two under each. A stage moves to its own file when it outgrows that, and to a folder per module when the project has modules.

## What a domain plugin adds

`rfr-process` defines what a stage is and keeps the state. A domain plugin supplies what the stages hold for its kind of work: `rfr-engineering` for software, with its test rules, reviewers, and tutorials.
