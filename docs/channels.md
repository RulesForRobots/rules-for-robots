# Channels

The `rfr` marketplace has two channels, one per branch of this repository.

| Channel | Branch | Lists each plugin at | For |
|---|---|---|---|
| Stable | `main` | Its latest release, pinned to the tag `<plugin>--v<version>` | Everyone, by default |
| Latest | `latest` | Its repository's `main` | The maintainer's own projects, and anyone trying a change before it is released |

## Picking a channel

How a project picks a channel depends on where its sessions run.

### On your own computer

A project names the marketplace, and the channel as its `ref`, in its `.claude/settings.json`:

```json
{
  "extraKnownMarketplaces": {
    "rfr": {
      "source": { "source": "github", "repo": "RulesForRobots/rules-for-robots", "ref": "latest" }
    }
  }
}
```

Leave out `ref` for the stable channel.

Two things to know:

- Claude Code adds the marketplace only once you have accepted the trust prompt for the folder. In a folder you have not trusted it ignores the entry, without saying so.
- Naming the marketplace does not install a plugin. Each person installs the plugins the project uses, for example `claude plugin install rfr-core@rfr --scope project`.

### In a cloud session

A cloud session that Anthropic hosts does not read the marketplaces a repository lists, because it never shows the trust prompt. The setting above does nothing there, and plugins installed on your computer do not reach it either.

Plugins reach a cloud session from your account:

- **Your own account.** Add the plugin at [claude.ai/customize/plugins](https://claude.ai/customize/plugins), then start a new session. That page lets you pick a listed plugin, add a marketplace, or upload a plugin.
- **A Team or Enterprise organization.** An owner can turn plugins on for members, or set the same `extraKnownMarketplaces` entry in the organization's managed settings for Claude Code, which a cloud session reads before it installs plugins. That entry takes a `ref`, so an organization can choose a channel.

Not yet confirmed here, and on the [roadmap](../ROADMAP.md) to try: that the `rfr` marketplace can be added to a personal account, and whether a channel can be chosen there. Until it is tried, expect a cloud session on a personal account to follow the stable channel, if it gets the plugins at all.

What a cloud session does read from the repository is its committed files: `CLAUDE.md`, `.claude/rules/`, `.claude/skills/`, and, in a session with one repository, the hooks in `.claude/settings.json`. So the rules that `/rfr-core:setup` writes into a project load in every session. The guards do not: they are part of the plugin, and run only where the plugin is installed. A cloud session without the plugin reads the rule that says guards refuse certain actions, with no guard there to refuse them.

An environment you host yourself follows its own rules for which repository's settings apply; see Claude Code's documentation for it.

## Releases

A release is the maintainer's decision, made at a pace adopters can follow. Each plugin has its own version and changelog, in the repository that holds it, and its releases are listed there.

Reusable workflows that a project calls from its own CI are called by the same tag as the plugin they belong to, for example `uses: RulesForRobots/rules-for-robots-core/.github/workflows/gate.yml@rfr-gate--v1.0.0`. The plugin's setup writes that line, and warns when the two drift apart.
