<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://github.com/RulesForRobots/.github/raw/main/brand/lockups/rules-for-robots-dark.svg">
  <img src="https://github.com/RulesForRobots/.github/raw/main/brand/lockups/rules-for-robots-light.svg" alt="Rules for Robots" height="72">
</picture>

> Rules for Robots lets one person direct agents through a whole project by approving decisions, never commands. The person approves what the work should be (a brief, a design, the documentation users will read) and whether the result is right. Agents do everything in between without asking. What must never happen is made impossible, not asked about; what must be true is checked by CI; who approved what is recorded with the work, and enforced by GitHub for a project that uses the gate. It works for a weekend script and for a product with many features, and the same approach applies to software, to pictures and film, and to research.

Rules for Robots is a set of plugins for [Claude Code](https://code.claude.com), published in one marketplace named `rfr`.

**Status:** being rebuilt in this organization. The marketplace lists no plugins yet; they arrive one at a time, starting with `rfr-core`. Until then, the plugins in use are in [lifelike-and-believable/rules-for-robots](https://github.com/lifelike-and-believable/rules-for-robots), whose marketplace is named `rules-for-robots`, so both can be installed at once. The plan is the [rebuild plan](https://github.com/lifelike-and-believable/rules-for-robots/blob/3f422311c6c331689ea69a3d94e41e3dd052cb07/docs/rebuild-plan.md); the steps and their state are in [ROADMAP.md](ROADMAP.md).

## How it works

1. **Approve decisions, never commands.** You review artifacts: a concept, a design, the documentation users will read. A permission prompt or a question during a run is a fault.
2. **Each control sits where it cannot be argued with.** Who approved: a record in the project that agents cannot write, and with the gate, GitHub reviews and branch protection. What is true: CI. What can be damaged: the environment, and guards that refuse.
3. **Only what earns its place.** A rule ships when it has a mechanical check or evidence that it changes what agents do.
4. **Tried on a throwaway repository, then on a real project,** before anything is called done.

## Choose how much

One way of working, used in part or in full. [Choosing a setup](docs/choosing-a-setup.md) explains each.

| | Rules only | Process | Process with the gate |
|---|---|---|---|
| For | A script, a prototype, agent-assisted work | A project built in stages, small or large, hosted anywhere or nowhere | A product on GitHub, agents running unattended |
| Installs | `rfr-core` and a domain plugin, then `/rfr-core:setup` | The same, plus `rfr-process`, then `/rfr-process:setup` | The same, plus `rfr-gate`, then `/rfr-gate:setup`, the `rfr-agent` App, and branch protection |
| Gets | Rules, guards, reviewers, the domain's skills | The eight stages from concept to deploy, approvals recorded in the project, delivery runs, lasting tutorials | Approvals as GitHub reviews that an agent cannot give itself, checked by CI |

Moving up later is installing the next plugin and running its setup; nothing installed earlier changes. [The process](docs/the-process.md) describes the stages.

## Getting started

When the first plugins are listed:

```
/plugin marketplace add RulesForRobots/rules-for-robots
/plugin install rfr-core@rfr
```

then a domain plugin, such as `rfr-web@rfr`, and `/rfr-core:setup`. [Channels](docs/channels.md) explains how to follow pinned releases or the latest changes.

## The plugins

| Plugin | For | Repository |
|---|---|---|
| `rfr-core` | Every project: guards, setup, the working-agreement rules | [rules-for-robots-core](https://github.com/RulesForRobots/rules-for-robots-core) |
| `rfr-process` | The process: the stages, their state, approval records, delivery runs. Needs no host | [rules-for-robots-core](https://github.com/RulesForRobots/rules-for-robots-core) |
| `rfr-gate` | A project on GitHub that uses the process: approvals as reviews, branch protection, the CI check | [rules-for-robots-core](https://github.com/RulesForRobots/rules-for-robots-core) |
| `rfr-feedback` | Optional: report what you find, as an issue | [rules-for-robots-core](https://github.com/RulesForRobots/rules-for-robots-core) |
| `rfr-engineering` | Any software: its stages, test rules, reviewers, tutorials | [rules-for-robots-engineering](https://github.com/RulesForRobots/rules-for-robots-engineering) |
| `rfr-web`, `rfr-unreal`, `rfr-android` | Websites and web apps; Unreal Engine plugins; Android apps | [rules-for-robots-engineering](https://github.com/RulesForRobots/rules-for-robots-engineering) |
| `rfr-creation` | Pictures, video, and games | [rules-for-robots-creation](https://github.com/RulesForRobots/rules-for-robots-creation) |
| | Research: scope to come | [rules-for-robots-research](https://github.com/RulesForRobots/rules-for-robots-research) |

Where a plugin lives does not matter to you: you install it from the `rfr` marketplace, and if it moves to another repository, only its line in the marketplace changes.

## Contributing

See the organization's [CONTRIBUTING.md](https://github.com/RulesForRobots/.github/blob/main/CONTRIBUTING.md). Feedback from a project goes in an issue on the repository of the plugin concerned, or here if you are not sure.

## Licence

[MIT](LICENSE).
