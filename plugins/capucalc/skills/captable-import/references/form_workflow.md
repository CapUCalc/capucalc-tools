# CapUCalc Capital Table Editor — browser workflow

Detailed step-through for the form-fill phase, after the cap table has been parsed and converted to millions. SKILL.md has the rules; this file has the mechanics and the JavaScript.

## Connect and navigate

CapUCalc is a JavaScript single-page app behind a sign-in. Use a real browser tool. Never fall back to an HTTP fetch, curl or scraping: they return an empty shell.

Use whichever browser the session has. If it names a preferred browser, use that one.

| Action | Claude in Chrome | Built-in browser (Claude desktop app) |
|---|---|---|
| Tool prefix | `mcp__claude-in-chrome__` | `mcp__Claude_Browser__` (desktop session) or `mcp__remote-devices__Claude_Browser__` (cloud session linked to the computer) |
| Check it's there | `list_connected_browsers`, then `select_browser(deviceId)` if more than one | `tabs_context` (says whether the pane is open, hidden or displayed) |
| Open a page | `tabs_context_mcp(createIfEmpty: true)`, then `navigate(url, tabId)` | `preview_start(url)` returns a `tabId`; or `navigate(url, tabId)` |
| Read | `get_page_text`, `read_page`, `find` | same names |
| Act | `computer`, `form_input`, `javascript_tool` | same names (pass `tabId`) |
| Several steps in one call | `browser_batch` | `browser_batch` |

If the tools are deferred, load the whole set in one ToolSearch call (for example the query `mcp__remote-devices__Claude_Browser__` with a high `max_results`).

If one browser isn't available, use the other. Only if neither is: Chrome needs the Claude in Chrome extension installed, signed in and connected; the built-in browser needs the Claude desktop app open and online. Other agents and platforms: use your own browser tool with an accessibility-tree or page-text reader and in-page JavaScript.

**Signing in.** If the page shows the sign-in screen, the person signs in themselves; never type credentials. In the built-in browser the pane may be hidden: ask them to show it (Cmd+Shift+B on Mac, Ctrl+Shift+B on Windows, or the globe icon) before they sign in. Sessions can expire between turns, so re-check for the sign-in page before each new phase.

Company URL format: `https://app.capucalc.com/companies/<uuid>`. If the person gives only a name, open `https://app.capucalc.com/companies` and click the company.

## Open or create the cap table

The company page has a **Cap Tables** card listing each table with its As Of date and an **Open** control, plus a **New** link (`/companies/<uuid>/cap-tables/new`).

**Open an existing table:** click **Open**. It is not a `<button>` element, so `querySelector('button')` misses it; use `find` for "Open" and click the returned ref. The editor opens as an overlay on the company page.

**Create a new table:**

1. **Ask the person first** for the cap table name (suggest "<Company> Cap Table") and the **As Of date** (offer the source's valuation date if it has one, the latest quarter-end, and today). Ask these together with the class-color and RSU questions in one batch. Do not default to today.
2. Click **New**. The form has: name (`placeholder="e.g., Series B Cap Table"`), **As Of Date** (`input[type=date]`), Shares/Units (Actual / Thousands / Millions / Billions) and Currency (Thousands / Millions / Billions). Keep both at **Millions**.
3. Type the name, set the date with `form_input` (YYYY-MM-DD), read the inputs back, then click **Create Cap Table**.
4. You land back on the company page, usually with the editor already open. If it isn't, click **Open** on the new row.

The new table starts with one Common column named "Common Stock" with shares "100". Overwrite it with the first Common class rather than deleting it.

## Editor layout and controls

Useful elements, all findable by `title`:

| Element | Selector |
|---|---|
| Enter fullscreen | `button[title="Enter fullscreen"]` |
| Close editor | `button[title="Close"]` |
| Add column (+) | `button[title="Add column"]` |
| Delete a column | `button[title="Delete column"]` (one per column) |
| As Of date | the topmost visible `input[type=date]` in the editor header |
| Class color | `input[type=color]`, one per column, hidden (width 0) |

The header shows a status badge: **Complete** when every required field is filled, otherwise "X missing fields".

**Click Enter fullscreen before filling.** It gives the columns room and makes the layout settle; without it, the narrow overlay re-flows as you type.

## Columns move while you type

Writing a value can re-render the editor and shift every column's x-position. Refs from `read_page`/`find` and x-positions captured before a write can then point at the wrong column or at nothing. This caused a missed write in testing (the shares and destination of a new Options column were skipped).

Rules:

1. **Enter fullscreen first** (above).
2. **Never cache positions or refs across writes.** Re-find the target column immediately before every write.
3. Identify the column by **index** (group visible inputs by x at that moment and take the k-th group, left to right) or by the **name value** just set, never by a remembered pixel position.
4. Match a field's row by the **label's vertical center**, choosing the nearest input in that column, not a fixed pixel tolerance. Rows below the destination selector move down when a destination is chosen.
5. **Wait** ~300 ms after each write and ~800 ms after choosing a destination class, so the dependent row appears.
6. **Read the column back** after filling it, and fix any gap before adding the next column.

## Helpers (paste once per page load)

The helpers live on `window`, so they survive between `javascript_tool` calls but not a page reload or navigation.

```javascript
// Set a value the way React expects, so autosave fires.
window.__setV = (el, v) => {
  const s = Object.getOwnPropertyDescriptor(Object.getPrototypeOf(el), 'value').set;
  el.focus(); s.call(el, v);
  ['input', 'change', 'blur'].forEach(e => el.dispatchEvent(new Event(e, { bubbles: true })));
  el.blur();
};
window.__sleep = ms => new Promise(r => setTimeout(r, ms));
window.__vis = () => [...document.querySelectorAll('input,select')]
  .filter(i => i.getBoundingClientRect().width > 0);

// Columns, left to right, computed fresh on every call.
window.__cols = () => {
  const g = {};
  __vis().filter(i => i.getBoundingClientRect().y > 60)            // skip the header's As Of date
    .forEach(i => { const x = Math.round(i.getBoundingClientRect().x / 5) * 5; (g[x] = g[x] || []).push(i); });
  return Object.keys(g).map(Number).sort((a, b) => a - b).map(x => g[x]);
};
window.__lastCol = () => { const c = __cols(); return c[c.length - 1]; };

// The input or select in a column that sits on the row with this label.
window.__field = (col, label, tag) => {
  const e = [...document.querySelectorAll('*')]
    .find(el => !el.children.length && el.textContent.trim() === label);
  if (!e) return null;
  const r = e.getBoundingClientRect(), cy = r.y + r.height / 2;
  const d = i => { const q = i.getBoundingClientRect(); return Math.abs(q.y + q.height / 2 - cy); };
  return col().filter(i => i.tagName === tag).sort((a, b) => d(a) - d(b))[0] || null;
};
```

`__field` takes a **function** that returns the column (for example `__lastCol`), so the column is recomputed at the moment of the lookup.

Row labels used below (exact text):

- `Name of class`
- `Shares Outstanding (millions)`
- `Face Value or Original Price per unit at Issuance`
- `Aggregate Funding at Date of Issuance ($ in millions)` (editable for Notes only)
- `If convertible or exercisable, select destination class`
- `Conversion or Exercise Price Per Share`
- `Date of Original Issuance`

## Fill the first Common column

```javascript
const col = () => __cols()[0];
__setV(__field(col, 'Name of class', 'INPUT'), 'Common (CS) Stock'); await __sleep(300);
__setV(__field(col, 'Shares Outstanding (millions)', 'INPUT'), '12.823779'); await __sleep(300);
col().map(i => i.value);
```

## Add a column

```javascript
document.querySelectorAll('[aria-label*="Close toast"]').forEach(b => b.click());   // toasts can cover "+"
document.querySelector('button[title="Add column"]').click();
await __sleep(700);
// Exact text: 'Common', 'Preferred', 'Notes' or 'Options'. The per-column "Notes" links at the
// bottom share the text "Notes", so for Notes pick the match nearest the top of the page.
const opts = [...document.querySelectorAll('button')].filter(b => b.textContent.trim() === 'Options')
  .sort((a, b) => a.getBoundingClientRect().y - b.getBoundingClientRect().y);
opts[0].click();
await __sleep(1200);
```

The "+" button toggles its menu: a second click closes it. If the menu button isn't found, wait, dismiss toasts and try once more.

## Fill the newest column

One helper for Common, Preferred, Notes and Options. Pass `null` for anything the source doesn't have.

```javascript
window.__fillLast = async ({ name, shares, face, aggregate, dest, price }) => {
  const f = (label, tag) => __field(__lastCol, label, tag);
  if (name != null)      { __setV(f('Name of class', 'INPUT'), name); await __sleep(300); }
  if (shares != null)    { __setV(f('Shares Outstanding (millions)', 'INPUT'), shares); await __sleep(300); }
  if (face != null)      { __setV(f('Face Value or Original Price per unit at Issuance', 'INPUT'), face); await __sleep(300); }
  if (aggregate != null) { __setV(f('Aggregate Funding at Date of Issuance ($ in millions)', 'INPUT'), aggregate); await __sleep(300); }
  if (dest != null) {
    const sel = f('If convertible or exercisable, select destination class', 'SELECT');
    const o = [...sel.options].find(o => o.textContent.trim() === dest);   // option values are UUIDs
    __setV(sel, o.value); await __sleep(800);
  }
  if (price != null)     { __setV(f('Conversion or Exercise Price Per Share', 'INPUT'), price); await __sleep(500); }
  return __lastCol().map(i => i.tagName === 'SELECT' ? (i.selectedOptions[0]?.textContent || '') : i.value);
};
```

Example loop for option classes (add a column, fill it, check it):

```javascript
const data = [['Options @ 0.670', '0.031887', '0.67'], ['Options @ 1.820', '0.266935', '1.82']];
const out = [];
for (const [n, s, p] of data) {
  document.querySelectorAll('[aria-label*="Close toast"]').forEach(b => b.click());
  document.querySelector('button[title="Add column"]').click(); await __sleep(700);
  const b = [...document.querySelectorAll('button')].find(b => b.textContent.trim() === 'Options');
  if (!b) { out.push(n + ': menu not found'); break; }
  b.click(); await __sleep(1200);
  out.push(n + ' -> ' + (await __fillLast({ name: n, shares: s, dest: 'Common (CS) Stock', price: p })).join(' | '));
}
out;
```

Check each returned line: name, shares, destination and price must all be there. If one is blank, fill it before going on.

## Type-specific input rules

**Common**
- Name and Shares Outstanding (millions) from the source.
- Everything else blank unless the source carries it.

**Preferred**
- Name and Shares Outstanding (millions).
- Face Value or Original Price per unit at Issuance, in **actual dollars per actual share** (source PPS, or cash raised ÷ shares using actual numbers). The read-only `(calc)` Aggregate then shows Face Value × Shares (M).
- Destination class: the Common class (usually the first one entered).
- Conversion or Exercise Price Per Share: the same Face Value, unless the source gives a different conversion price.
- Priority Level, Date of Original Issuance, Additional Liquidation Preferences, Dividend Rate and vesting: blank unless supplied.

**Notes** (convertible notes)
- Name, and Aggregate Funding at Date of Issuance (cash raised ÷ 1,000,000). This row is directly editable for Notes.
- No Shares Outstanding or Face Value rows.
- Destination class: the Common class. Conversion price: the stated one if known; otherwise blank, and tell the person.
- Date of Original Issuance, Maturity Date, Interest Rate: blank unless supplied.

**Options** (option pools, option tranches by strike, RSUs, profits interests)
- Name and Shares Outstanding (millions).
- Destination class: the Common class the awards exercise or convert into.
- Conversion or Exercise Price Per Share: the strike price from the source (for example "Options @ 1.820" → `1.82`). Leave blank only if the source has none, and tell the person.
- **RSUs:** an Options column with exercise price **0**, which displays as `$0.00`. If the source shows a 0 price for them, or the person said how to treat them, enter them that way. Otherwise confirm first. Ask the same for other zero-strike awards such as SARs.
- **Profits interests:** the per-unit threshold computed on a pre-dilution basis (see SKILL.md) goes in the exercise price.

Enter prices as plain numbers (`0.67`, `21.40`); the form reformats them as `$0.67`, `$21.40`.

## Class colors

Each column has a color that carries through to charts and outputs. Defaults are by type, so every class of one type looks alike (seen: Common `#25a72b` green, Options `#ea971a` orange).

Ask the person whether to keep the defaults or set colors per class: keep defaults, distinct shades per class (for example lighter to darker by strike price), or colors they name.

The color inputs are hidden (width 0), so `__vis()` skips them. Select them by x-position instead; there is one per column, left to right:

```javascript
const colors = ['#25a72b', '#fde0b5', '#f9c47a', '#f5a640', '#ea971a', '#c97a0c', '#a35f06', '#7d4703', '#573101'];
const inputs = [...document.querySelectorAll('input[type=color]')]
  .sort((a, b) => a.getBoundingClientRect().x - b.getBoundingClientRect().x);
inputs.forEach((c, i) => { if (colors[i]) __setV(c, colors[i]); });
inputs.map(c => c.value);
```

Only change colors the person asked for. Close and reopen the editor to confirm they stuck.

## The As Of date

- All Date of Original Issuance inputs have a `max` equal to the As Of date. A later date fails silently (the field stays empty).
- To change the As Of date on an existing table, set the header date input:

```javascript
const d = [...document.querySelectorAll('input[type=date]')]
  .filter(i => i.getBoundingClientRect().width > 0)
  .sort((a, b) => a.getBoundingClientRect().y - b.getBoundingClientRect().y)[0];
__setV(d, '2026-09-30'); await __sleep(1500);
d.value;
```

It autosaves; the Cap Tables card on the company page then shows "As of Sep 30, 2026". Change the As Of date before entering any issuance dates later than the old one.

## Set issuance dates

```javascript
const label = [...document.querySelectorAll('*')]
  .find(el => !el.children.length && el.textContent.trim() === 'Date of Original Issuance');
const r = label.getBoundingClientRect(), cy = r.y + r.height / 2;
const dates = [...document.querySelectorAll('input[type=date]')]
  .filter(i => { const q = i.getBoundingClientRect(); return q.width > 0 && Math.abs(q.y + q.height / 2 - cy) < 20; })
  .sort((a, b) => a.getBoundingClientRect().x - b.getBoundingClientRect().x);
// dates[i] is the i-th column that has this row (Common columns don't).
dates.map(d => d.max);
```

Set each one with `__setV(dates[i], 'YYYY-MM-DD')`. If a value doesn't stick, check `max` against the As Of date.

## Verify

Autosave has no Save button: values persist once the input/change/blur events fire. To confirm:

1. Close the editor (`button[title="Close"]`), reload the page, and click **Open** again (by `find` ref).
2. Click **Enter fullscreen**.
3. Dump every column and the status badge:

```javascript
const vis = [...document.querySelectorAll('input,select')].filter(i => i.getBoundingClientRect().width > 0);
const g = {};
vis.forEach(i => { const x = Math.round(i.getBoundingClientRect().x / 5) * 5; (g[x] = g[x] || []).push(i); });
const cols = Object.keys(g).map(Number).sort((a, b) => a - b).map(x =>
  g[x].sort((a, b) => a.getBoundingClientRect().y - b.getBoundingClientRect().y)
    .map(i => i.tagName === 'SELECT' ? (i.selectedOptions[0]?.textContent || '') : i.value)
    .filter(v => v && v !== '-Select-').join(' | '));
const badge = [...document.querySelectorAll('span,div,button')]
  .map(e => (e.textContent || '').trim())
  .find(t => /^(complete|\d+\s*missing)/i.test(t) && t.length < 40);
[badge, ...cols];
```

The dump can include a few header controls (the As Of date, the Units and Currency selects) as their own short "columns"; ignore those.

Report back as a small table: Type, Name, Shares (M), Face Value/sh, Aggregate (M, calc), destination, conversion/exercise price, plus the badge text and the As Of date.

## Common failure modes

- **A field in the new column stayed blank.** The layout moved between finding the field and writing to it. Re-run `__fillLast` for that column with just the missing values; it re-finds everything.
- **The "+" click does nothing.** A toast is covering it, or the menu was already open and the click closed it. Dismiss toasts, wait ~1 s, click once.
- **`form_input` reports a previous value from another column.** The ref was taken before a column was added. Re-run `read_page`/`find`, or use the JS helpers.
- **The Open control can't be clicked via `querySelector('button')`.** It isn't a button. Use `find` for "Open" and click the ref.
- **Aggregate Funding is wrong for Preferred.** Face Value was entered per million shares. It must be actual dollars per actual share.
- **Date inputs won't take a value.** The date is later than the As Of date (`max`). Change the As Of date first.
- **A class is the wrong type.** Type can't be changed. Delete the column (`button[title="Delete column"]`) and add it again with the right type.
- **The page shows the sign-in screen mid-task.** The session expired. Ask the person to sign in again, then reopen the editor and check what already saved before continuing.
