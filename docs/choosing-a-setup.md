# Choosing a setup

Rules for Robots is one way of working. A small project uses less of it, not a different version of it.

## Rules only

For a script, a prototype, or work where you sit with the agent.

1. Install `rfr-core` and the plugin for your domain, for example `rfr-web` for a website.
2. Run `/rfr-core:setup`. It writes the rules of every installed rfr plugin into `.claude/rules/rfr/` and a marked block in `AGENTS.md`, so they reach every session, and the next time you run it, it updates them.

You get the rules, the guards that refuse what must never happen, the reviewers, and your domain's skills. Nothing changes in how you merge or approve.

## Process

For a project built in stages, whatever its size, wherever it is kept. It needs no GitHub repository; a folder with no remote will do.

1. Everything in "Rules only".
2. Install `rfr-process` and run `/rfr-process:setup`.

You approve the concept, the requirements, the design, and the documentation users will read, all together after agents have drafted them in one run, or one at a time if you prefer, and later each deployment. Agents write the tests, build what you approved, and prepare a demo without asking. Following the documentation against the result is how you validate it. Your approvals are records in the project that agents cannot write. [The process](the-process.md) describes the stages, and how a small project keeps all of it in one file.

## Process with the gate

For a product on GitHub, and agents that run without you watching.

1. Everything in "Process".
2. Install `rfr-gate` and run `/rfr-gate:setup`.
3. Install the `rfr-agent` GitHub App on the repository, and protect its default branch as setup describes.

The same approvals become reviews in GitHub. Agents work under a separate identity that cannot approve, and branch protection and CI refuse a change nobody approved. Without the gate, an approval record guards against accidents but does not prove who approved; with it, GitHub does.

## Moving up

Install the next plugin and run its setup. Nothing installed earlier changes.

## Which domain plugin

| Your project | Install |
|---|---|
| Any software | `rfr-engineering` |
| A website or web app | `rfr-engineering` and `rfr-web` |
| An Unreal Engine plugin | `rfr-engineering` and `rfr-unreal` |
| An Android app | `rfr-engineering` and `rfr-android` |
| Pictures, video, or games | `rfr-creation`, when it is released |

A plugin declares the plugins it depends on, and Claude Code installs them with it.
