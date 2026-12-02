# CapUCalc plugin

Skills that help an AI agent work in [CapUCalc](https://app.capucalc.com) on your behalf.

| Skill | What it does |
|---|---|
| `capucalc-get-started` | Signs you in, registers a new account, or walks through an emailed invitation, then joins or creates a company. You type your own passwords and codes. |
| `captable-import` | Reads a client cap table (xlsx or pdf) and fills the CapUCalc Capital Table Editor. |

Requirements: a browser the agent can drive (Claude in Chrome or the Claude desktop built-in browser). `captable-import` uses Python with `openpyxl` (normally preinstalled).

Each skill's instructions are plain Markdown in `skills/<name>/SKILL.md`, so any AI agent can read and follow them without installing anything.

More: https://capucalc.com/tools/ · https://capucalc.com/llms.txt
