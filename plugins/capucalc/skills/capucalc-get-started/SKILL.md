---
name: capucalc-get-started
description: Use this skill whenever a person wants to sign in to, sign up for, accept an invitation to, or join a company on CapUCalc (app.capucalc.com). Trigger on phrases like "help me get into CapUCalc", "sign me up for CapUCalc", "I got a CapUCalc invitation", "join my team's company on CapUCalc", "start the CapUCalc free trial", or a pasted link to app.capucalc.com/login, /register, /accept-invitation, /accept-user-invitation or /company-invitations/. It routes the person to the right path (existing user, new user with no invitation, anyone with an invitation), drives the browser through each screen, and hands passwords, verification codes, terms acceptance and Google sign-in back to the person.
---

# capucalc-get-started

Helps a person get from "I heard about CapUCalc" to a working dashboard on **https://app.capucalc.com**, whichever AI agent and browser they use. CapUCalc is a capital-structure (cap table / waterfall) and valuation web app by Scientia Capital Solutions Inc.

The app is a JavaScript single-page app: a plain HTTP fetch of any app page returns an empty shell. **Use a real browser tool** (Claude in Chrome, the Claude desktop built-in browser, or your platform's equivalent) and read pages with an accessibility-tree / page-text reader, not raw HTML.

**Built-in browser pane (Claude desktop app).** It can be open but hidden behind other side-panel content. Before asking the person to do anything in it themselves (sign in, type a password or code, finish Google sign-in), check whether the pane is displayed (`tabs_context` says so). If it's hidden, ask them to show it in the Claude desktop app: Cmd+Shift+B (Mac) / Ctrl+Shift+B (Windows), or the globe icon in the side panel. If they're reading the chat on the web or a phone, they must open the conversation in the desktop app on that computer first.

## Ground rules (read first)

The person types their own secrets and makes their own commitments. You do the navigation, reading and routine typing.

| You do | The person does |
|---|---|
| Open pages, read them, explain what's on screen | Type passwords (sign-in, registration, invitation setup) |
| Fill First Name, Last Name, Email **after they confirm the values** | Type email verification / 2FA codes |
| Search for their company by name | Tick "I agree to the Terms of Service and Privacy Policy" |
| Fill company name, domains, country, currency, entity structure **after they confirm** | Complete "Sign in / Register / Continue with Google" in the Google window |
| Click Accept/Decline on an invitation **after they say which** | Decide whether to start the free trial, request access, or auto-join a company |

Ask before any click that creates something or can't be undone: **Create Account**, **Create Company / Start Trial & Create**, **Request Access**, **Join Company**, **Accept Invitation**, **Decline**. Never read passwords back, never put them in URLs, and treat invitation links as private (they contain a one-time token).

If the browser is already signed in to CapUCalc (visiting `/login` lands on `/dashboard`), say so, name the account shown (the welcome name, or the user name at the bottom of the sidebar), and skip to "After sign-in". If that isn't the account the person meant to use, ask before signing out.

**Sessions can expire between turns.** Being signed in at the start doesn't mean you still are later. Before each new phase (creating a company, opening an invitation, handing over to captable-import), re-check: if a page you open lands on the sign-in screen, say so and ask the person to sign in again (Path A), then continue where you left off.

## Step 0 — Route the person

Ask one question (use a multiple-choice question tool if you have one):

1. **I already have a CapUCalc account** → Path A
2. **I'm new and don't have an invitation** → Path B
3. **I received an invitation email** → Path C, whether or not they already have an account (ask them to paste the link, or, if you have a mail connector and they agree, search their inbox for the CapUCalc invitation)

Company invitations go to new and existing users alike, and the email doesn't say which the person is. Anyone with an invitation should take Path C; the invitation page itself offers the right way in. An existing user who picks option 1 instead still finds the invitation waiting on the dashboard after sign-in.

If they're unsure: an invitation exists if someone at their firm or a client said "I invited you to CapUCalc", or there's an email from CapUCalc with an invitation link. Also ask which email address they want to use — invitations and company auto-join are tied to the **exact email address / email domain**, so a personal Gmail won't match a work invitation.

## Path A — Existing user

1. Open `https://app.capucalc.com/login`. The page shows **Sign In with Google** and **Sign in with Email**, plus a **Create Account** link.
2. Ask which they used to register.
   - **Google**: click **Sign In with Google**; the person picks their account in the Google window.
   - **Email**: click **Sign in with Email**. Email + Password fields appear. You may type the email (confirm it first); the person types the password and clicks **Sign In**.
3. **Verification code**: only accounts with two-factor authentication turned on get an emailed code at sign-in (`/auth/verify-2fa`). The person can turn it on under their profile settings, and an administrator can require it. Password accounts set up through an administrator's account invitation are told that password login requires email verification every time. Google sign-ins never get a code. If a code is requested, the person enters it. If it doesn't arrive, look for a resend option on that page and remind them to check spam.
4. **Forgot password**: click **Forgot password?** (`/forgot-password`), enter their email (confirm first); they follow the reset email.
5. Go to "After sign-in".

## Path B — New user, no invitation

### B1. Create the account
1. Open `https://app.capucalc.com/register` ("Create your account").
2. Two options:
   - **Register with Google** — the person ticks the Terms/Privacy checkbox above that button, then clicks it and completes Google sign-in.
   - **Register with Email** — fields: First Name, Last Name, Email, Password (**at least 8 characters**), Confirm Password, Terms/Privacy checkbox, **Create Account**. You may fill name and email after confirming them; the person types both passwords and ticks the checkbox. Ask before clicking **Create Account** (or let them click it).
3. Email registration shows **Check Your Email**. The person opens the verification email and clicks the link (`/verify-email?token=…`). They land on the login page with "Email verified successfully!" → sign in per Path A.

Tip from CapUCalc: register with an email your colleagues and clients will recognize (usually your work address) — company auto-join and invitations match on it.

### B2. Join an existing company or create one
After sign-in, open `https://app.capucalc.com/companies/new` ("Create Company").

1. **Step 1: Company Name** — type the company name. After 3+ characters the app searches existing companies.
   - **If the company already exists**, the app offers one of:
     - **Join Company** — the company auto-approves users whose email domain matches. Joins immediately.
     - **Request Access** — sends a request; the company's admins are notified and assign a role (admin or participant). Tell the person to wait for approval (it shows under "Pending Access Requests" on the dashboard).
     Ask the person before clicking either.
   - **If it doesn't exist** ("No matching companies found" — try alternative or legal names first), click **Next**: a green **✓ Available** means the name is free (an **Edit** button lets you change it). If the app says "You must choose a different name", the name is taken; try a variant or check whether they should request access instead.
2. **Domains (optional)** — e.g. `example.com`. Adding the firm's domain lets colleagues with that domain get in faster.
3. **Step 3: Company Details** — Country of Domicile (defaults to United States), Currency (defaults to USD), Entity Structure (Corporation, or Pass Through (LLC / LP / S-Corp); defaults to Corporation), and the checkbox **Auto-approve users with matching domain emails**, which is **ticked by default**. It only matters once a domain is added, but tell the person it's on: anyone with an email at an added domain gets in automatically. Ask the person for each value; don't guess.
4. **Always confirm before clicking Create Company.** Show the person the values (name, domains, country, currency, entity structure, auto-approve) and get a yes first. What happens next depends on the account:
   - **No active plan:** a **Start your free trial** dialog appears (30-day trial, 1 company, no card required) with **Start Trial & Create**. This starts a trial — confirm again before clicking it.
   - **Active plan or trial:** there is **no dialog**. The company is created at once and you land on its page. It may use one of the plan's company slots (the sidebar shows e.g. "Companies 7 of 10"). So the confirmation before Create Company is the only one.
5. Go to "After sign-in".

## Path C — Invitation received by email

There is no "accept invite" button on capucalc.com or the login page. The invitation arrives by email from CapUCalc, and its button links to `https://app.capucalc.com/company-invitations/<token>`. Ask the person to **copy the link** (right-click the email button → Copy link) and paste it to you, so it opens in *your* browser rather than their default one. Treat the link as private.

Before starting, check whether your browser is already signed in to CapUCalc as someone else (open `/dashboard`). If it is, the invitation will show **Email Mismatch**. Ask the person before using **Log Out and Sign In**.

### C1. Open the invitation (signed out)
The page shows **Company Invitation**, "You've been invited to join <company>", plus the invited **Email**, **Role** (admin or participant) and **Expires** date. It has two ways forward, and both keep the invitation attached:
- **Login to Accept**: the invited email already has a CapUCalc account → Path A, then C4.
- **Don't have an account? Sign up**: the invited email is new to CapUCalc → C2.

The invitation doesn't say whether the invited address already has an account. Ask the person. If they aren't sure, try **Login to Accept** first; if sign-in fails and a password reset doesn't help, the address probably has no account yet: go back to the invitation link and use **Sign up**.

Either way, the person lands on the **dashboard**, not inside the company: new users after verifying their email and signing in (C3), existing users after signing in. The invitation is accepted there (C4).

### C2. Sign up (new user)
The registration page opens with the invitation attached (`/register?redirect=…`). The Email field is **not** pre-filled, so type the **exact invited address** shown on the invitation page (confirm it with the person). Fill First Name and Last Name after asking. The person types the password twice (at least 8 characters), ticks the Terms/Privacy box inside the **Register with Email** section, and clicks **Create Account**. Google registration works only if the invited address is a Google account.

The page changes to **Check Your Email** ("We've sent a verification link to <address>").

### C3. Verify the email
Ask the person to copy the **Verify Email Address** link from the new email and paste it to you. Opening it shows the sign-in page with "Email verified successfully! You can now sign in to your account.", with the email already filled in. **The invitation is no longer attached at this point.** That's expected, because the invitation waits on the dashboard. The person types the password and clicks **Sign In**. A sign-in code appears only if two-factor authentication is on for the account (see Path A, step 3). In testing, a new user who registered from a company invitation was not asked for one.

### C4. Accept on the dashboard
After sign-in, `/dashboard` shows a **Pending Invitations** card: "You have 1 pending invitation", the company, "Invited as <role> · Expires <date>", and **Decline** / **Accept**. Confirm with the person, then click **Accept**. The card disappears and the **Companies** count goes up by one.

**Accepting doesn't open the company.** The person stays on the dashboard. Open **Companies** (`/companies`, or **My Companies** in the sidebar) and click the company to reach it. Tell the person that's where to find it from now on.

(If an already-signed-in user opens the invitation link, the page may offer **Accept Invitation** / **Decline** directly. Either way, go to the Companies page afterwards to open the company.)

### Invitation errors
- **Email Mismatch**: signed in with a different address. Use **Log Out and Sign In** (ask first) and use the invited address.
- **Invitation Expired**: ask the company administrator for a new one. Admins can **Resend** invitations from the company page.
- **Invalid Invitation**: already used or mistyped. If the person already accepted, the company is in `/companies`.
- **Email not found**: check spam, or ask the inviter to resend it.

### Less common: admin-created accounts
A CapUCalc administrator can create the account directly. That email links to `/accept-invitation?token=…` or `/accept-user-invitation?token=…`, which shows **Choose how you'd like to sign in to your account**: **Continue with Google** (same email) or **Set Up Password** (the person types it). The app then opens `/dashboard`.

## After sign-in

On `/dashboard`, read the page and tell the person what's waiting: **Pending Invitations**, **Pending Access Requests**, **Access Requests to Review**, and project collaboration invitations. Then offer the next step:
- Open their company (`/companies` → the company) or create one (`/companies/new`).
- Start a project: a project needs a Cap Table first, then a Valuation Date and a Variant. Guides and videos: https://capucalc.com/tools/ and https://capucalc.com/getstarted/.
- If they have a cap table file (xlsx/pdf), offer the **captable-import** skill (download from https://capucalc.com/tools/#Claude-Skills) to load it into the Cap Table Editor.

## Troubleshooting

- **Blank page / no content when fetched** — you used an HTTP fetch; switch to a browser tool.
- **Google sign-in popup blocked** — ask the person to allow popups for app.capucalc.com or use email sign-in.
- **Signed out partway through** — the session expired. Ask the person to sign in again, then reopen the page you were on and check what already saved.
- **No verification email** — check spam/quarantine for mail from CapUCalc; corporate filters sometimes hold it. For invitations, an admin can resend.
- **Trial ended / company read-only** — a billing notice; the person (or their company's billing owner) chooses a plan at `/billing`. Don't enter payment details; hand that to the person.
- **Anything else** — https://capucalc.com/contact-us/ or the in-app `/contact` page.

## Quick reference — app routes

| Purpose | URL |
|---|---|
| Sign in | https://app.capucalc.com/login |
| Register | https://app.capucalc.com/register |
| Forgot password | https://app.capucalc.com/forgot-password |
| Email verification link | /verify-email?token=… |
| Login code | /auth/verify-2fa |
| Company invitation (from email) | /company-invitations/<token> |
| Admin-created account invitation | /accept-invitation?token=… , /accept-user-invitation?token=… |
| Dashboard | https://app.capucalc.com/dashboard |
| Companies / create or join | https://app.capucalc.com/companies , /companies/new |
| Billing | https://app.capucalc.com/billing |
| Terms / Privacy | /terms , /privacy |
