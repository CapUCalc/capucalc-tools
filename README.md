# CapUCalc Tools

Official plugin marketplace for **CapUCalc**, the capital-structure and valuation platform at [app.capucalc.com](https://app.capucalc.com). It holds skills that let an AI agent work in CapUCalc for finance and accounting professionals.

## What's included

One plugin, `capucalc`, with these skills:

| Skill | What it does |
|---|---|
| `capucalc-get-started` | Gets you into CapUCalc: sign in, register a new account, or follow an emailed invitation, then join or create a company. The agent drives the browser and explains each screen. You type your own passwords and codes, accept the terms, and confirm anything that commits you. |
| `captable-import` | Reads a client's source cap table (xlsx or pdf) and fills the matching equity classes in the CapUCalc Capital Table Editor. Handles the millions conversion, per-share Face Value, profits-interest thresholds, and destination class and conversion price for convertibles. Can walk you through any missing fields. |

New skills are added to the same plugin, so one install covers them all.

## Using a different AI?

You don't need Claude or this plugin. Each skill's instructions are plain Markdown, so any AI agent with a browser tool can read and follow them:

- [capucalc-get-started/SKILL.md](plugins/capucalc/skills/capucalc-get-started/SKILL.md)
- [captable-import/SKILL.md](plugins/capucalc/skills/captable-import/SKILL.md)
- Site guide for AI agents: [capucalc.com/llms.txt](https://capucalc.com/llms.txt)
- Copy-and-paste prompt: [capucalc.com/tools](https://capucalc.com/tools/)

## Compatibility

**Runtime:** Cowork (the Claude desktop app) or Claude Code. These skills need a browser the agent can drive, so they don't work in a plain chat or direct API calls.

**Browser:** either one works:
- the **built-in browser** in the Claude desktop app, or
- **Chrome** with the [Claude in Chrome](https://claude.com/chrome) extension, signed in to the same Anthropic account.

**Model:** any current Claude model. Opus and Sonnet are both strong for finance work. Haiku handles the happy path but is less reliable on edge cases (toast collisions, silent date-field rejections, the "Face Value is $/share, not $M/share" convention). We recommend **Opus for client-facing cap tables** and **Sonnet for routine internal work**.

**Network:** nothing is downloaded while a skill runs, so the skills work even when your account blocks outside network access. `captable-import` reads Excel files with Python's `openpyxl`, which is normally preinstalled.

## Install

### Option 1: add the marketplace (gets future skills and updates)

In Claude Code:

```
/plugin marketplace add CapUCalc/capucalc-tools
/plugin install capucalc@capucalc-tools
```

In Cowork, add the marketplace `CapUCalc/capucalc-tools` from the app's plugin settings, then install **capucalc**.

### Option 2: single-file downloads

From the [latest release](https://github.com/CapUCalc/capucalc-tools/releases/latest), download `capucalc-get-started.skill` and/or `captable-import.skill` and import them into Claude. This is simpler for a one-time install, but you won't get updates automatically.

### Upgrading from `captable-import` (v0.3.0 or earlier)

The old standalone `captable-import` plugin has been replaced by `capucalc`, which includes it. Uninstall `captable-import`, then install `capucalc`.

## First run

**Getting in:** try a prompt like:

> "Help me sign in to CapUCalc." · "I got a CapUCalc invitation. Here's the link: …"

For invitations, copy the link from the email (right-click the button → Copy link) and paste it to the agent, so it opens in the agent's browser.

**Loading a cap table:** sign in first, then:

> "Pull the cap table from the xlsx in [folder path] and load it into the CapUCalc page I have open."

The skills trigger automatically. If they don't, mention "CapUCalc" or "app.capucalc.com" by name.

## Browser profiles and CapUCalc accounts (read this if you use more than one)

Every browser profile, and the Claude desktop built-in browser, keeps its own sign-ins. The agent acts as whichever CapUCalc account is signed in **in the browser it's driving**, and nothing in the URL shows which account that is.

- **Claude in Chrome** is installed and connected per Chrome profile. Whichever profile is paired with your session is the one the agent drives.
- **The built-in browser** is separate from Chrome. You may be signed in to CapUCalc in Chrome but not there, or the other way round.
- **Mistakes are silent.** The skill will happily fill in the wrong company if the wrong account is signed in.

Recommendations:

1. Pick one browser (or one Chrome profile) for CapUCalc work and use it consistently.
2. For high-stakes runs, ask the agent to "tell me which CapUCalc account is signed in" before it touches the form.
3. When testing invitations or a second account, use a different browser from your main account. For example, keep your main account in Chrome and use the built-in browser for the invitee.

## Layout

```
capucalc-tools/
├── .claude-plugin/
│   └── marketplace.json
├── plugins/
│   └── capucalc/
│       ├── .claude-plugin/
│       │   └── plugin.json
│       ├── README.md
│       └── skills/
│           ├── capucalc-get-started/
│           │   └── SKILL.md
│           └── captable-import/
│               ├── SKILL.md
│               ├── references/
│               │   ├── parsing.md
│               │   └── form_workflow.md
│               └── scripts/
│                   └── parse_captable_xlsx.py
├── LAUNCH.md
├── PUBLISH.md
├── LICENSE
└── README.md    ← you are here
```

## Maintaining this marketplace

- **Adding a skill:** add a folder at `plugins/capucalc/skills/<new-skill-name>/` with a `SKILL.md`. It's picked up automatically. Add it to the tables in this README, in `plugins/capucalc/README.md`, and in capucalc.com/llms.txt.
- **Bumping versions:** keep `version` the same in `marketplace.json` (the plugin entry and the top-level metadata) and in `plugins/capucalc/.claude-plugin/plugin.json`.
- **Releases:** attach **every** `.skill` file to every release, so the `releases/latest/download/...` links on capucalc.com keep working.
- **Self-contained skills:** put everything a skill needs (scripts, reference files, templates) inside its folder. Don't tell the agent to download or `pip install` anything while it runs.
- **Sensitive material:** never commit client names, client numbers, term sheets or real cap tables, including in worked examples. Use made-up round numbers. Skills read client files from the user's own computer when they run.

## Contact

Publisher: **CapUCalc** · [capucalc.com](https://capucalc.com) · [app.capucalc.com](https://app.capucalc.com) · [Contact us](https://capucalc.com/contact-us/)
