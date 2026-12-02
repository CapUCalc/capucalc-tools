# Launch kit — LinkedIn posts and demo plan

Two launches live here:

- **v0.4.0 — "Bring your own AI"** (current): the `capucalc-get-started` skill, the copy-and-paste prompt on capucalc.com/tools, and capucalc.com/llms.txt.
- **v0.3.0 — `captable-import`** (original launch, kept below for follow-up posts).

Before posting anything, check that:

- the latest release has **both** `.skill` files attached
- the download buttons on capucalc.com/tools work
- capucalc.com/llms.txt lists both skills

---

## v0.4.0 — "Bring your own AI"

### 45-second demo — script and shot list

**Setup:**

- **Inviter:** your main CapUCalc account, signed in to Chrome.
- **Invitee:** a test email address that isn't a CapUCalc user yet, opened in the Claude desktop app's built-in browser (signed out of CapUCalc).
- **Data:** use a demo company ("Example Company"), never a client.
- Close everything else and turn off notifications.

**[00:00 – 00:05] Hook — talking head**
"Most people already have an AI assistant they trust. So we taught it how to get you into CapUCalc."

**[00:05 – 00:12] Paste the prompt**
Copy the "Bring your own AI" text from capucalc.com/tools and paste it into Claude.

**[00:12 – 00:35] Invitation flow, sped up 2–3x**
- The agent asks which situation applies; choose "I got an invitation."
- Paste the invitation link. The page shows the company, role and expiry.
- Sign up, verify the email, and accept on the dashboard.
- Blur or cut wherever you type the password.

**[00:35 – 00:45] Call to action — talking head**
"Works with Claude today, and any AI agent can read our guide. Link in the comments."

### LinkedIn post — personal (from Cary Potter)

> Your AI, your choice. We're making CapUCalc easier for it to work with.
>
> More valuation and finance professionals now have an AI assistant that can work in a browser for them. When that assistant lands on a new web app, though, it's starting from zero.
>
> So we wrote CapUCalc instructions for AI agents:
>
> 🔹 A free Claude skill, capucalc-get-started, that walks you into app.capucalc.com whether you already have an account, are brand new, or got an invitation from a colleague or client
> 🔹 A short prompt on our Tools page you can paste into your own AI assistant
> 🔹 capucalc.com/llms.txt, a plain-text guide AI agents can read before they start
>
> Your AI handles the navigation and explains each screen. You keep control of your password, the terms you agree to, and anything that commits you.
>
> It joins our captable-import skill, which loads a cap table from Excel or PDF straight into the CapUCalc Capital Table Editor. Both are in one free plugin.
>
> Try CapUCalc free for 30 days, no credit card needed.
>
> #Valuation #CapTable #AIAgents #ClaudeAI #FinTech

### Company reshare (about 2 hours later)

> New from CapUCalc: bring your own AI. Paste one prompt from capucalc.com/tools into your AI assistant, and it walks you through signing in, registering or accepting a team invitation. Claude users can install our free plugin, which includes cap-table import.

### First comment (pin it)

> **Copy-and-paste prompt + downloads:** https://capucalc.com/tools/
> **Install in Claude Code:** `/plugin marketplace add CapUCalc/capucalc-tools` then `/plugin install capucalc@capucalc-tools`
> **Guide for any AI agent:** https://capucalc.com/llms.txt
> **Repo:** https://github.com/CapUCalc/capucalc-tools

---

## v0.3.0 — `captable-import` (original launch)

### 60-second demo — script and shot list

**Setup:** a demo cap table in Excel (made-up company name and round numbers, never client data), Chrome open to an empty CapUCalc cap table, and a fresh Cowork chat. Turn on a small talking-head camera bubble.

**[00:00 – 00:05] Hook — talking head:** "If you build cap tables in CapUCalc, this saves you an hour every time."
**[00:05 – 00:15] Problem — the Excel file, then the empty form:** "Copy-paste, one class at a time, converting units. Ten preferred series takes forever."
**[00:15 – 00:25] Solution — type the prompt live:** "Load this cap table into the CapUCalc page I have open."
**[00:25 – 00:50] Show it working, sped up 2–3x:** the agent parses the classes, fills each column, and sets the destination class and conversion price.
**[00:50 – 00:60] Call to action — talking head:** "Free and open source. Install link in the comments."

### LinkedIn post — personal

> Every quarter I load client cap tables into CapUCalc: ten preferred classes, unit conversions, convertible destinations, exercise prices. It used to eat most of a morning.
>
> Now a Claude skill does it in about a minute.
>
> Drop in the xlsx from Carta or a term sheet and say "load this into the cap table I have open." It parses the source, converts to millions, computes per-share face values, adds each column with the right type, and fills in the destination class and conversion price for convertibles. Anything the source doesn't cover, it flags and asks you about. No invented values.
>
> Free and open source, in the capucalc plugin: github.com/CapUCalc/capucalc-tools
>
> #CapTable #Valuation #Finance #Accounting #Claude #Automation

---

## Posting tips (both launches)

- Post between 8 and 10am on a **Tuesday or Wednesday** for the best B2B reach. Avoid Fridays and weekends.
- Upload video natively to LinkedIn rather than linking to Loom or YouTube; native video reaches more people.
- Put links in the first comment, not the post body.
- Tag CapUCalc's LinkedIn page, and Anthropic's if you mention Claude, in the first comment.
- Reply to every comment for the first 2 hours.
- Keep client data out of every demo, screenshot and worked example.

## Follow-up post ideas

- **"What we learned watching AI agents sign up":** the invitation flow, what tripped agents up, and what we changed in the app.
- **"3 CapUCalc quirks the cap-table skill catches":** the As-Of-Date max, the Face Value units convention, the calc-driven Aggregate.
- **Each new skill:** announce it the same way, and point to the one plugin that includes it.
