# How to publish updates to CapUCalc Tools

The one-time GitHub setup (account, the `CapUCalc` organization, this public repo) is done. This guide covers what to do each time you add or change a skill. Everything happens in the GitHub website, with no command line needed.

## 1. Prepare the files

1. Make the change in your local copy of the repo, laid out exactly like the repo (see the Layout section in README.md).
   - **New skill:** add a folder at `plugins/capucalc/skills/<skill-name>/` with its `SKILL.md`, plus any `scripts/` or `references/` it needs.
   - **Changed skill:** edit the files in that skill's folder.
2. **Bump the version** (e.g. `0.4.0` → `0.5.0`) in three places, keeping them identical:
   - `.claude-plugin/marketplace.json`: the top-level `metadata.version`
   - `.claude-plugin/marketplace.json`: the `version` in the `capucalc` plugin entry
   - `plugins/capucalc/.claude-plugin/plugin.json`: `version`
3. **Check for client data.** Search the changed files for client names, real share counts, dates and file paths. Worked examples must use made-up companies and round numbers. Anything committed stays in the repo's history even after you delete it.
4. **Repackage each `.skill` file.** A `.skill` file is a zip of the skill's folder, with the folder itself at the top level (e.g. `captable-import/SKILL.md`). Claude can do this for you.

## 2. Upload to the repo

1. On the repo page, choose **Add file → Upload files**.
2. Drag in the changed files or folders, keeping the same folder structure. Files with the same path are replaced; new paths are added.
3. Commit with a short message, e.g. "capucalc 0.5.0: add <skill-name>".

**Watch out:** the web uploader can silently skip folders whose names start with a dot (such as `.claude-plugin`). After uploading, check that `plugins/capucalc/.claude-plugin/plugin.json` is still there. If a file is missing, open its folder and use **Add file → Create new file**. Typing `.claude-plugin/plugin.json` as the name creates the folder too.

**Deleting a folder:** press **.** on the repo page to open GitHub's web editor, right-click the folder → **Delete**, then commit from the Source Control panel.

## 3. Publish a release

1. Go to **Releases** (right sidebar) → **Draft a new release**.
2. **Tag:** `v0.5.0`, matching the new version.
3. **Title:** e.g. `capucalc v0.5.0 — <what's new>`.
4. **Description:** a short changelog. Include upgrade notes if anything was renamed.
5. Under **Attach binaries**, drag in **every** `.skill` file, not just the changed one. The website's download buttons use `releases/latest/download/<name>.skill`, which only works if the newest release has that file.
6. Click **Publish release**.

## 4. Update the website

- **capucalc.com/tools:** add a download button for any new skill, using `https://github.com/CapUCalc/capucalc-tools/releases/latest/download/<skill-name>.skill`. Check each link for typos (watch for `hhttps` and `.skil`).
- **capucalc.com/llms.txt:** list the new skill under "Agent skills", with a link to its `SKILL.md` on GitHub so any AI can read it. Re-upload the file to `public_html`.
- **README.md** and **plugins/capucalc/README.md:** add the skill to the tables.

## 5. Test

- Open each download link from the website and confirm the file downloads.
- In Claude Code: `/plugin marketplace update capucalc-tools`, then confirm the new version installs. In Cowork, refresh the marketplace from the plugin settings.
- Run the new skill once in a fresh session.

## Repo settings (already done; for reference)

- **Visibility:** Public. Settings → General → "Change repository visibility".
- **Topics:** `capucalc`, `cap-table`, `valuation`, `finance`, `accounting`, `claude`, `cowork`, `claude-in-chrome`, `skill`, `llms-txt`. Click the ⚙ next to **About** on the repo page.

## Troubleshooting

- **"Repository not found" on install:** the repo must be Public. Users add it as `CapUCalc/capucalc-tools`.
- **New skill doesn't appear after install:** check that `plugin.json` exists and that the skill folder has a `SKILL.md` with `name:` and `description:` at the top. Then bump the version and update the marketplace.
- **Website download gives a 404:** the newest release is missing that `.skill` file, or the link has a typo.
- **Some files didn't upload:** the web uploader limits batch size and may skip dot-folders. Upload the missing files in a second pass.
