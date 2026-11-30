# Decisions

The standing decisions behind how Rules for Robots is organized, each made by the maintainer. A repository's own decisions are in its `docs/decisions/`.

## The organization, 2026-11-15

| | Decision | Why |
|---|---|---|
| D1 | The charter at the top of the [README](../README.md), approved as written | It is the test every later choice is judged against |
| D2 | The front door is `rules-for-robots`, and each domain's repository is `rules-for-robots-<domain>` | Full names keep clones and forks recognizable outside the organization |
| D3 | The marketplace is named `rfr`, so a plugin is installed as `rfr-core@rfr` | Short to type, and a different name from the marketplace it replaced, so a project could have both installed while it moved |
| D4 | The process engine is `rfr-process`, in Core, and belongs to no domain. Domains say what the stages hold | Engineering is its first user and Creation its second, so the engine is tested by two real domains and not guessed at |
| D5 | Plugin versions start at 1.0.0 | New repositories, a new marketplace, a new history |
| D6 | Git history starts fresh. A file carried over from the earlier repository arrives in a commit that names where it came from | Importing the old history would have been complete, and brought its clutter along |
| D7 | Rules for Robots is developed through its own process, with the gate, in Core and Engineering | It is the best test of the product |
| D8 | The Creation and Research repositories exist from the start, before either has a plugin | The maintainer's choice, over waiting for a first plugin |

## The process, 2026-11-30

- `rfr-process` is a lifecycle that depends on no host, and works in a plain folder. The GitHub enforcement is a separate plugin, `rfr-gate`.
- One clause of the charter changed to match: who approved what is recorded with the work, and enforced by GitHub for a project that uses the gate.
- The eight stages are the same in every domain; a domain may divide one into parts of its own. This narrows D4.
- A run goes straight through the first four stages to one approval unless a project chooses to approve stage by stage.
- An approval typed in a session is a safeguard and not proof of who approved. The gate gives proof.
- `rfr-process` ships its own guards. `rfr-core` has only the guards every project needs.
- The documentation here stands on its own. Nothing a reader needs is only in the earlier repository, which is archived once every project has moved.

[The process](the-process.md) describes the result, and the [roadmap](../ROADMAP.md) has the detail for building it.
