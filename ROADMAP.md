# Roadmap

Work across the organization's repositories, and the handoff for a session that has none of the conversation behind it. Each repository's own open work is in its `ROADMAP.md`. The rebuild was planned and approved on 2026-11-15; the maintainer's decisions (D1 to D8) and those made since are in [docs/decisions.md](docs/decisions.md).

## The steps

| Step | What | State |
|---|---|---|
| 1 | Approve the rebuild plan | Done (archive pull request #279) |
| 2 | Scaffold the organization | The agent's part is in pull requests on each repository; the maintainer's part is in Settings (below) |
| 3 | Core, rules only: `rfr-core` with its guards, `setup`, and rules; tried on a throwaway repository, then one real project | Under way: the guards and five rules are in Core, at `rfr-core` 0.3.0, not released. `setup` is next |
| 4 | Core, the process: `rfr-process` (the lifecycle, tried first in a folder with no remote), `rfr-gate` (GitHub enforcement, tried on a throwaway repository first), and `rfr-engineering` as its first stages | |
| 5 | Move XR Studio In A Box, with `rfr-web`. The acceptance test: one approval, no interruptions, a preview and a tutorial at the end | |
| 6 | The other projects, one at a time (Kettlebird website; Open3DPuppet with `rfr-unreal`), then the first stable release | |
| 7 | Creation: `rfr-creation`, from the logo and intro-film trials | |
| 8 | Archive: the old repository moves here as `rules-for-robots-legacy` and is archived. Before that, nothing in these repositories sends a reader to it (below) | |

## Step 2, the maintainer's part

In Settings, not something an agent can do:

- Two-factor authentication required for members; base permission read.
- The Claude GitHub App on the organization (cloud sessions need it), and the `rfr-agent` App where projects use the gate.
- A branch ruleset on each repository's default branch: pull request required, no force push, no deletion, and the `verify` check required. Made once, then exported as JSON and imported on the others, because organization rulesets are not enforced on the Free plan.
- Default labels, including `feedback`.
- Each repository's social preview, from `brand/social/` in [RulesForRobots/.github](https://github.com/RulesForRobots/.github). The lines under the names on them have not been reviewed.
- The `latest` branch of this repository, made from `main` once the scaffolding merges: it is the latest channel, and lists the same (empty) marketplace until plugins arrive.

## The process, decided on 2026-11-30

The maintainer's decisions, made after the rebuild plan. [docs/the-process.md](docs/the-process.md) has them in full for adopters.

- `rfr-process` is a lifecycle that does not depend on GitHub or any host. Eight stages: concept, requirements, design, documentation, test, implement, demo, deploy.
- A project starts as a thin envelope of all eight and is refined from there. The same cycle applies to the system and to each module.
- State is a grid of modules by stages. A change marks later cells stale; a problem found later raises a question on the earlier cell.
- Documentation is user-facing, written before the product, with mock-ups and step-by-step instructions. It is a second specification, a source of tests, and what the demo follows.
- You approve concept, requirements, design, documentation, and deploy. Agents carry out test, implement, and demo.
- An approval is one line in a record committed to the project: what, a hash of its content, who, when, and how. A cell is approved only while a line matches its current content, so an edit lapses the approval.
- Three ways to write a line, one format: typed (a hook writes it when the person types the approval; the default, and a safeguard, not proof), signed (the person's key; allowed for by the format, not built until needed, and local sessions only), and review (written by `rfr-gate` from a GitHub review). Why typed is not proof: the prompt hook also fires for scheduled tasks, subagent reports, and messages from other sessions, with nothing to tell them apart.
- The guards that hold a project to the process ship in `rfr-process`, not `rfr-core`: they refuse test, implement, demo, and deploy work from a cell that is not approved and current, or that an open question blocks, and refuse an agent's writes to the record. A project on "rules only" has no use for them.
- Two ways to run the first four stages: straight through, the default, where agents write concept to documentation in one run and the person approves all four at once; or stage by stage, for large or high-stakes work. Straight through needs a rule for when an agent may ask (only what it cannot work out and cannot cheaply get wrong, in one batch at the start) and an assumptions list reviewed with the documentation.
- `rfr-gate` is its own plugin, in Core: approvals as GitHub reviews, the `rfr-agent` App, branch protection, the reusable workflow. The README now offers three setups.
- The smallest process is one file with eight headings.
- The layout: everything the process owns is in a visible `process/` folder. `README.md` always has the eight headings, each holding text or a link; a stage moves to its own file or folder when it outgrows its heading; a module repeats the pattern under `modules/<name>/`. `approvals.jsonl` is the record and `state.json` the grid, both written by tools. A cell is a section, a file, or a folder, and an approval hashes that.
- Tests, the product, and the documentation stay in the project's own places, with `state.json` pointing at them. Documentation is in its final place from the start, not in a drafts folder.
- Status is computed from `state.json` and the record. Assumptions are a section inside the cell they belong to, and are hashed with it; questions are in `process/questions.md`, outside the hashed content, so raising one does not lapse an approval.

The hashing rule, one implementation shared by the hook, the guards, the status script, and the gate:

- SHA-256, written `sha256:<hex>`. It never consults git, because some small projects are a plain folder. Git is expected in most projects, and needed only for the gate and for showing what changed since an approval.
- Text is tidied first: line endings to LF, trailing whitespace on each line dropped, blank lines at the start and end dropped. A file with a NUL byte near its start is binary and hashed as it is. The known gap: a change to only a Markdown two-space line break goes unseen.
- A section is the text under its heading up to the next heading of the same or a higher level, without the heading line and with deeper headings. Headings inside code fences do not count.
- A single file is its tidied content. Several files hash a sorted list of path (from the project root, forward slashes) and content hash, one line per file; the files are those the cell's patterns in `state.json` match, less a fixed list of junk such as `.DS_Store`.
- Hashed from the files on disk when the approval is typed. One hash per cell; a straight-through approval is one line listing four cells.

A line of `approvals.jsonl`:

- Fields: `v` (format version, 1), `at` (UTC time), `by` (a name; from git's configuration, or the computer's user name in a plain folder; no email address), `how` (`typed`, `signed`, or `review`), `said` (the line as typed), and `cells`, one entry per cell with `stage`, `hash`, and `module` when it is not the system row. A signed line adds `sig`; a review line adds the review's address.
- The file is only added to. Approving a cell again is a new line, and the latest line that matches counts. A refusal is not recorded: the person says what to change and the artifact comes back.

`state.json`:

- One per row: `process/state.json` for the system, `process/modules/<name>/state.json` for a module, so parallel work on modules does not conflict. Setup tells git to merge `approvals.jsonl` by keeping both sides' lines; their order does not matter.
- `v`, and `cells` keyed by stage. Each cell has `at`, in one of three shapes (`file` and `section`; `file`; `files`, a list of path patterns), and `from`, a map of the earlier cells it was built against (`system/design`, `capture/requirements`) to the hash each had then. A script writes `from`; which cells feed which is a default the plugins supply.
- Two things are computed, separately: approved (a record line matches the cell's hash) and current (every hash in `from` still matches). Guards allow test, implement, and demo only from cells that are both.
- An agent may mark a stale, approved cell current without changing it, with a reason. The reason is kept in `state.json`, not in the cell, because writing in the cell would lapse its approval. The next approval step lists these beside the assumptions.

The assumptions section:

- A list under the fixed heading "Assumptions", at the end of each of the four approved cells, one level below the cell's heading. Only the heading is read by tools, to gather the lists.
- Each entry, in prose: the choice in bold, stated as a fact about the product; why it was open and why this way; what changes if it is wrong.
- The test for an entry: would a different choice change the documentation or a module's interface? Test and implement cells have no assumptions; a choice there that passes the test is raised as a question on the design or documentation.
- Approved entries stay in place. The approval step shows only entries new or changed since the last approval (all of them in a plain folder). Disagreeing with one means the cell changes and comes back; entries are not approved one at a time.

`questions.md`:

- One per row, beside `state.json`; a question is filed under the row it is about. (This replaces the single `process/questions.md` of the first layout.)
- Each entry: a heading that is the question; the lines `About:` (the cell that would change), `Raised from:` (the cell and date), and `Blocks:` (cells that cannot proceed); what was found; and a suggested answer with what it would change.
- Tools read only `About` and `Blocks`. Guards refuse test, implement, and demo work on a cell an open question blocks.
- The person answers in conversation; the agent changes the cell, which lapses its approval and brings it back. Once that is approved the entry is deleted, so the file holds only open questions.

Demo and deploy:

- The demo is `process/demo/README.md` with `process/demo/evidence/` (under `modules/<name>/` for a module). A script writes the header: the hashes of the documentation and the product it ran against, the date, steps run and passed, and how to try the product. Each documentation step has a line with its result and evidence; a real screenshot is set beside each mock-up.
- A failed step means the demo is not done, and blocks the deployment. The remedy is to change the product, or the documentation through approval.
- Evidence is committed, and each run replaces the folder. Earlier runs are in git's history; a plain folder keeps only the latest. A project that finds the images heavy can move them to Git's large-file storage.
- The deploy cell is a release plan the agent drafts and the person approves, under the Deploy heading or in `process/deploy.md`: what and where, how to undo it, and the demo's hash. It is built from the demo, so the usual staleness blocks a deployment after any later change.
- `process/deployments.jsonl` gets a line per release, written by a script: when, what (the product's hash, and the commit or version where there is one), where, and how it went. It keeps everything.

Checked against the rebuild plan and the archive's process specs on 2026-11-30:

- A packet is the cells one approval line covers for one feature, in whichever rows it touches. In the archive it was one feature's story, design, and user documentation in one pull request (stages 5 to 7), which is the same thing by feature; the grid's rows are modules, and a feature can touch several.
- The eight stages are fixed in `rfr-process`. A domain plugin may divide a stage into parts of its own; it does not declare stages of its own. This narrows decision D4, where domains declare the stages: the archive's thirteen fit inside the eight.
- Much of today's design was already in the archive under other names, so there is code to carry over: `[assumed]` markers (the assumptions section), `[open]` markers (`questions.md`), the batched interview with a proposed answer for each question, the review packet at the top of a pull request (what the approval step shows), and `derived-from` links (`from` in `state.json`).
- One real difference for the carried code: the archive keeps `status: approved` and its hashes in each artifact's front matter, and the rewrite plan says to keep that. Here they are in `approvals.jsonl`.
- The archive's decisions file is the delivery run's log, one per branch, of steps done, left for later, or set aside. `approvals.jsonl` does not replace it; both are kept.

Still open, for step 4:

- To try on the throwaway: that the prompt hook sees a plugin command such as `/rfr-process:approve` as typed, and whether the sandbox can make the record read-only to the agent's shell while the hook still writes it.

## Cloud sessions

Found on 2026-11-30, from Claude Code's documentation: a cloud session that Anthropic hosts does not add the marketplaces a repository lists, and gets plugins only from the person's claude.ai account or from an organization's managed settings. [docs/channels.md](docs/channels.md) says so. The maintainer works in both local and cloud sessions, so before step 3's trial:

- Try adding the `rfr` marketplace to a personal account at claude.ai/customize/plugins, and see whether a branch can be chosen there. If not, the `latest` channel cannot be used from a cloud session on a personal account, and the maintainer's own projects need another way to try unreleased plugins there.
- Try `claude plugin list --json` inside a cloud session: `setup` uses it to find the installed rfr plugins, and the documentation does not say it behaves the same there.
- Decide what a project does about the guards in a cloud session that has the rules, which are committed, and not the plugin.

## Standing on its own

Once the old repository is archived, a reader finds everything in these repositories and never needs it. Until step 8:

- A README, a page in `docs/`, or a spec does not link to the old repository or tell a reader to look there. What it would have pointed at is brought here first: the decisions are in `docs/decisions.md`, and the process specs arrive in Core's `docs/specs/` at step 4.
- Three references remain, each temporary: the README's status paragraph, which says where the plugins in use are until the new ones are listed; `docs/moving-from-the-old-marketplace.md`; and the roadmaps' notes on what to carry over. The first two go when no project uses the old marketplace, and the third as each item is carried over.
- A commit that carries a file over still names its source, as provenance. That is a record, not a place a reader is sent.
- At step 8, search every repository for the old repository's name, and add that search to the checks if anything was found.

## Handoff

- **State on 2026-11-15:** the six repositories are scaffolded, each in one pull request: this front door with an empty `rfr` marketplace; `.github` with the profile, brand, and community files; Core and Engineering with CI and the release workflow working on an empty plugin (`rfr-core`, `rfr-engineering`, both 0.1.0 and not for release); Creation and Research with their scope and no plugin.
- **The old repository** (`lifelike-and-believable/rules-for-robots`) is frozen for features and is still what projects use. It is retired once the new plugins are ready (step 8). The rebuild plan is not on its `main`; it is on the branch `claude/bold-tesla-umfbvm`. What still matters from it is now in `docs/decisions.md` and this roadmap, so nothing here links to it. Merging the branch before archiving keeps the archive complete. Its `docs/handoff.md` has the full history up to the rebuild.
- **CI in every domain repository** is a copy of Core's (`.github/scripts/`, `ci.yml`, `release.yml`); change it in Core first. Why: Core's ADR 0001.
- **Releases** are the maintainer's decision: Actions, Release, Run workflow, in the repository that holds the plugin. Dry run by default.
- **State on 2026-11-30:** the process was redefined (section above) and the front door's README and docs changed to match. No plugin code changed.
- **State on 2026-11-30, later:** step 3 is under way in Core. The rules are five, written new (CORE-001 to CORE-005), not the earlier nine; Core's roadmap has the reasons and the gate each must pass before 1.0.0.
- **Next:** `setup`, in Core. Core's roadmap has the build order for the rest of step 3.
