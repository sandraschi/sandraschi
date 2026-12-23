# Profile README Craft Pivot Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Make github.com/sandraschi lead with the craft apps (repos `*craft`) and demote the MCP wrapper fleet to a clearly linked second line, without losing any existing text.

**Architecture:** README.md becomes a short craft-first landing page. Craft detail goes into a new generated `CRAFT_CATALOG.md`; the MCP material that currently fills the README moves into `WHY_FLEET.md` (it is the natural home and is already linked). Three small PowerShell scripts keep the catalog and all links honest so the page cannot silently rot again.

**Tech Stack:** Markdown, Mermaid (GitHub-rendered), PowerShell 7, `gh` CLI. No new dependencies.

**Spec:** Sandra's request of 2026-12-07 ("we pivoted to craft apps, the readme is mostly about the mcp repos") plus the audit below. There is no separate spec doc; the audit section is the spec.

**Effort:** one agent session, roughly 2 to 3 hours including review. Not a multi-day job.

## Audit (state on 2026-12-07)

Measured with `gh repo list sandraschi --limit 500` and the working tree of the profile repo (clean, `main` = `origin/main`, last README commit effa4c8 of 2026-11-18).

| Fact | README says | Reality |
|---|---|---|
| Repo count | "190+ small repos" (twice) | 428 repos, 325 public |
| MCP repos | "126+ repos by category" | 240 repos with `mcp` in the name |
| Craft repos | one table row, 13 names | 108 repos with `craft` in the name, about 76 public and active, 18 archived |
| Title | "Sandra's Repo Fleet" | fine, but nothing in the first screen says craft |
| Hero paragraph | "I wrap everyday tools in a five-layer fleet pattern" | describes the MCP pattern only |
| Diagram | Wrapee -> MCP server -> Webapp / Tauri winapp | the craft shape is L1 core -> L2 CLI + MCP -> L3 egui |
| "The idea in 30 seconds" | 4 bullets, all wrapee / Tauri / webapp | zero craft content |
| "Where to go next" | 13 rows | zero rows point at a craft doc; only README.md and RUSTIFICATION.md mention craft at all |
| Flagships named | `lookcraft`, `homecraft`, `patterncraft` among them | lookcraft archived and private since 2026-11-28; homecraft and patterncraft private, so visitors cannot open them |
| Showcase links | two `goliath.tailfab45.ts.net:8443` URLs listed first | only reachable while Funnel and Goliath are up |
| Pinned repos | n/a | all six are MCP servers (calibremcp 54 stars, worldlabs-mcp 26, advanced-memory-mcp 22, yahboom-mcp 4, arxiv-mcp 3, xkcd-mcp 2) |
| Craft catalog | none | MCP_CATALOG.md exists (37 KB); no craft equivalent |
| Upstream apps | not distinguished | about 16 `*craft` repos last pushed in October (photocraft, soundcraft, solidcraft, wordcraft, gridcraft, filmcraft, cadcraft and others) look like upstream or community ArtCraft apps, not Sandra's own; not verified, the catalog must separate them by `isFork` |
| Backup files | gitignored today (339f2b0) | 22 `.bak` files are still tracked in the public profile repo, since gitignore does not untrack |

## Global Constraints

- Never remove or damage existing content. Text leaving README.md must land verbatim in another file in the same commit (the 2026-11-20 README sweep rule). Task 1 produces the proof.
- No em dash character in any file this plan writes or edits. Use a plain hyphen. Existing em dashes in lines that get moved are replaced with ` - `.
- LF line endings only.
- Single trunk: work on `main`, no agent branches left behind.
- Only public, non-archived repos may be linked from the README or the catalog.
- No machine-specific paths (`D:\Dev\repos`) in any published file. Scripts take the repo root from `$PSScriptRoot`.
- Commits carry a description body, name agent + model + surface, and a noreply co-author line.
- Counts in prose are generated values, not typed by hand (Task 2 emits them).

## Review Focus

1. A link to a private or archived repo slips in (homecraft, patterncraft, lookcraft today). Expected: `check_links.ps1` fails with the repo name. Owned by Task 3.
2. A paragraph is dropped while moving MCP text out of the README. Expected: every pre-change README sentence is found in the repo after the change. Owned by Task 1, re-run in Task 4.
3. Upstream or forked craft repos get listed as Sandra's own work. Expected: catalog puts `isFork = true` repos in a separate "Upstream ArtCraft apps" section with the parent named. Owned by Task 2.
4. Repo descriptions that are empty (regexcraft, packetcraft, logiccraft, lifeboatcraft, lenscraft, culturecraft, chronocraft) render as blank catalog cells. Expected: cell reads `(no description yet)` and the script prints the list so the descriptions can be fixed at the source. Owned by Task 2.
5. The Mermaid block fails to render on github.com (there is no local preview). Expected: after push, the profile page shows a diagram and not a code block. Owned by Task 5.

## File Structure

| File | Action | Responsibility |
|---|---|---|
| `README.md` | rewrite | craft-first landing page, about 80 lines, links out for everything else |
| `CRAFT_CATALOG.md` | create (generated) | every public active craft repo by family, plus the upstream section |
| `WHY_FLEET.md` | append | receives the wrapee diagram and the "30 seconds" bullets verbatim |
| `scripts/gen_craft_catalog.ps1` | create | builds CRAFT_CATALOG.md and a counts line from `gh` |
| `scripts/craft_families.json` | create | hand-kept map of repo name -> family; the only curated input |
| `scripts/check_links.ps1` | create | fails on dead relative links and on links to non-public or archived repos |
| `scripts/check_no_loss.ps1` | create | fails if a sentence from the baseline README is missing from the repo |
| `CHANGELOG.md` | append | one entry for the pivot |

---

### Task 1: Baseline, no-loss guard, untrack backups

**Files:**
- Create: `scripts/check_no_loss.ps1`
- Create (untracked, under `.backups/`): `.backups/README_baseline_20261207.md`

**Interfaces:**
- Produces: `scripts/check_no_loss.ps1 -Baseline <path>`; exit 0 when every baseline sentence of 40+ characters occurs in some tracked `*.md` file (comparison ignores em dash vs hyphen, runs of whitespace, and table pipes); exit 1 and one line per missing sentence otherwise.

- [ ] **Step 1:** Copy the current `README.md` to `.backups/README_baseline_20261207.md`. Confirm `.backups/` is gitignored; add it if not.
- [ ] **Step 2:** Write `scripts/check_no_loss.ps1` per the interface above.
- [ ] **Step 3:** Run `pwsh scripts/check_no_loss.ps1 -Baseline .backups/README_baseline_20261207.md`. Expected: exit 0 (nothing moved yet).
- [ ] **Step 4:** Prove it can fail: copy the tree's `*.md` files to a scratch folder under `$env:TEMP`, delete one README line there, run the script against that folder. Expected: exit 1 naming the line.
- [ ] **Step 5:** Untrack the 22 backup files without touching them on disk: `git ls-files | Select-String '\.bak' | ForEach-Object { git rm --cached --quiet -- $_.Line }`. Verify: `git ls-files | Select-String '\.bak'` returns nothing and `Get-ChildItem -Filter *.bak*` still lists them.
- [ ] **Step 6:** Commit `chore: add no-loss guard, untrack backup files`.

### Task 2: Craft catalog generator

**Files:**
- Create: `scripts/craft_families.json`
- Create: `scripts/gen_craft_catalog.ps1`
- Create: `CRAFT_CATALOG.md` (output)

**Interfaces:**
- Consumes: `gh repo list sandraschi --limit 500 --json name,description,visibility,isArchived,isFork,parent,stargazerCount,pushedAt,latestRelease`
- Produces: `CRAFT_CATALOG.md`, and on stdout exactly one line `COUNTS total=<n> public=<n> mcp=<n> craft_public_active=<n> craft_own=<n> craft_upstream=<n>` that Task 4 copies into the README.

Selection rule: name matches `craft`, visibility PUBLIC, not archived. `isFork = false` goes to the family sections, `isFork = true` to "Upstream ArtCraft apps" with the parent `owner/name`.

Families (keys of `craft_families.json`; any selected own repo missing from the map lands in "Unsorted" and the script exits 1 so nothing is silently dropped):

| Family | Repos |
|---|---|
| Back office | buchcraft, billcraft, spendcraft, assetcraft, stockcraft, teamcraft, hirecraft, taskcraft, wikicraft, dealcraft, deskcraft, formcraft, contractcraft, gaincraft, helmcraft, shopcraft, smbcraft, moneycraft |
| Studio and media | celcraft, djcraft, synthcraft, organcraft, musiccraft, shadercraft, studiocraft, splatcraft, xrcraft, gamecraft, writercraft, bookcraft, magpiecraft |
| Maker and field | boardcraft, makercraft, robotcraft, sdrcraft, giscraft, lenscraft, travelcraft, sportscraft |
| Dev and system | devcraft, codercraft, databasecraft, regexcraft, packetcraft, logiccraft, wincraft, vmcraft, tethercraft, lifeboatcraft, commscraft |
| AI and agents | aicraft, rsicraft, proofcraft, appcraft, sleepcraft, sanctuarycraft, auditcraft, springboardcraft, agtravelcraft, speechcraft, graphcraft |
| Everyday | puppycraft, kittycraft, culturecraft, chronocraft |
| Shared plumbing | craft-biz, craft-launcher, craft-showcase, craft-sandbox-vbox, democraft-mcp, craft-anything, on-metacraft |

Columns per row: repo link, one-line description (strip a leading `[ALPHA] `, cut a trailing "Implements the Storytold ..." clause), status (`alpha` when the description starts with `[ALPHA]`, else `beta`), latest release tag or `-`, last push date.

- [ ] **Step 1:** Write `craft_families.json` from the table above.
- [ ] **Step 2:** Write `gen_craft_catalog.ps1`. Empty description renders `(no description yet)` and is echoed in a `MISSING_DESCRIPTION:` list.
- [ ] **Step 3:** Run it. Expected: exit 0, a COUNTS line, and no "Unsorted" section. If repos land in Unsorted, add them to the JSON (this is the one place the family table above may be corrected) and re-run.
- [ ] **Step 4:** Verify no private repo leaked: `Select-String -Path CRAFT_CATALOG.md -Pattern 'homecraft|patterncraft|moltcraft|dshcraft|lookcraft'`. Expected: no matches.
- [ ] **Step 5:** Commit `docs: add generated craft catalog`.

### Task 3: Link checker

**Files:**
- Create: `scripts/check_links.ps1`

**Interfaces:**
- Produces: `scripts/check_links.ps1 [-Files <paths>] [-Mentions]`, default files `README.md, CRAFT_CATALOG.md`. Exit 1 with one line per problem: `DEAD_RELATIVE <file> <target>`, `NOT_PUBLIC <repo>`, `ARCHIVED <repo>`, `UNKNOWN_REPO <repo>`. With `-Mentions`, backticked names containing `craft` are checked like links. Repo state comes from one `gh repo list` call, not one call per link.

- [ ] **Step 1:** Write the script.
- [ ] **Step 2:** Run `check_links.ps1 -Files README.md -Mentions` against the current README. Expected: exit 1 listing exactly `NOT_PUBLIC homecraft`, `NOT_PUBLIC patterncraft`, `NOT_PUBLIC lookcraft` (private wins over archived when both apply).
- [ ] **Step 3:** Run it against `CRAFT_CATALOG.md`. Expected: exit 0.
- [ ] **Step 4:** Commit `chore: add link and repo-visibility checker`.

### Task 4: Rewrite README.md

**Files:**
- Modify: `README.md` (whole file)
- Modify: `WHY_FLEET.md` (append a section)
- Modify: `CHANGELOG.md` (append)

**Interfaces:**
- Consumes: the COUNTS line from Task 2; `check_no_loss.ps1`; `check_links.ps1 -Mentions`.

Target section order for README.md, top to bottom:

1. **Title and tagline.** Title `Sandra's Craft Apps and MCP Fleet`. Keep the "Human-architected, AI-implemented" line and the Discussions line unchanged.
2. **Hero, 3 sentences.** What a craft app is: a local-first pure-Rust desktop app that ships as one egui window, one CLI and one MCP server from the same core, no cloud account needed. Then one sentence that the MCP wrapper fleet came first and is still maintained, with the generated counts.
3. **Craft diagram.** Mermaid, left to right: `L1 core crate` -> `L2 CLI` and `L2 MCP server` -> `L3 egui window`, with `agents` attached to MCP and `you` attached to egui and CLI.
4. **Try one.** Three rows: Craft Launcher (repo), craft-showcase (repo first, the Goliath URLs second and labelled "live when Goliath is up"), and "Releases ship plain .exe files plus a small per-user setup.exe".
5. **Craft families.** Seven rows matching Task 2, two to four names each, last column links to the family anchor in `CRAFT_CATALOG.md`. Picks: Back office (buchcraft, billcraft, wikicraft, taskcraft); Studio and media (celcraft, djcraft, synthcraft, organcraft); Maker and field (boardcraft, giscraft, robotcraft); Dev and system (devcraft, tethercraft, wincraft); AI and agents (aicraft, rsicraft, proofcraft); Everyday (puppycraft, kittycraft); Shared plumbing (craft-biz, craft-launcher).
6. **Active priorities.** The existing six-row table, kept, with three edits: flagship list in row 1 replaced by the family picks above (drops lookcraft, homecraft, patterncraft); "190+" replaced by the generated count; row 5 retitled "MCP fleet (Python, being rustified)".
7. **The MCP fleet.** One paragraph plus links to WHY_FLEET.md, MCP_CATALOG.md, FLEET_CROSSCONNECTS.md, RUSTIFICATION.md.
8. **Where to go next.** Existing table, all 13 rows kept, two new rows on top (Craft Catalog; the "On MetaCraft" book repo), "126+" replaced by the generated MCP count.

Moved out, verbatim, into a new `## The wrapee pattern (moved from the profile README, 2026-12-07)` section at the end of WHY_FLEET.md: the old hero paragraph, the wrapee Mermaid block, the "Each repo ships four layers" paragraph, and all four "The idea in 30 seconds" bullets.

- [ ] **Step 1:** Append the moved block to WHY_FLEET.md.
- [ ] **Step 2:** Write the new README.md per the section order.
- [ ] **Step 3:** Run `check_no_loss.ps1 -Baseline .backups/README_baseline_20261207.md`. Expected: exit 0, or misses confined to the three edited cells of section 6 and the two count phrases. List every miss in the commit body.
- [ ] **Step 4:** Run `check_links.ps1 -Mentions`. Expected: exit 0.
- [ ] **Step 5:** Run `Select-String -Path README.md,CRAFT_CATALOG.md -Pattern ([string][char]0x2014) -SimpleMatch`. Expected: no matches. Check the appended WHY_FLEET.md section by eye for the same.
- [ ] **Step 6:** Confirm LF: `(Get-Content README.md -Raw).Contains([string][char]13)` returns False.
- [ ] **Step 7:** Append the CHANGELOG.md entry and commit `docs: lead profile README with craft apps, move wrapee pattern to WHY_FLEET`.

### Task 5: Publish and verify on github.com

- [ ] **Step 1:** `git push origin main`.
- [ ] **Step 2:** Open https://github.com/sandraschi and confirm: craft diagram renders as a diagram, family table renders, first screen mentions craft apps.
- [ ] **Step 3:** Open every link in sections 4 and 5 once (about 25 links). Expected: no 404.
- [ ] **Step 4:** Re-run both check scripts on the pushed tree. Expected: exit 0.

### Task 6: Follow-ups outside the repo

These cannot be done from git and are listed so they are not forgotten.

- [ ] **Pins.** Pinning is done in the "Customize your pins" dialog on the profile page. Proposal: keep calibremcp and worldlabs-mcp (the two repos with real stars), replace the other four with devcraft, bookcraft, craft-launcher and one studio app (djcraft or celcraft).
- [ ] **Profile bio line** to mention craft apps.
- [ ] **Empty repo descriptions** from the `MISSING_DESCRIPTION:` list (regexcraft, packetcraft, logiccraft, lifeboatcraft, lenscraft, culturecraft, chronocraft). An agent can set these with `gh repo edit --description` once Sandra approves the wording.
- [ ] **homecraft and patterncraft visibility.** Both are named as flagships today but are private. Either make them public and add them to the families JSON, or leave them out of the profile.

## Open decisions for Sandra before execution

1. Title: `Sandra's Craft Apps and MCP Fleet` (proposed) or keep `Sandra's Repo Fleet`.
2. The family picks in Task 4 section 5: which names represent each family.
3. Whether the Goliath showcase URLs stay on the profile at all, given they are down whenever Goliath is.
4. Whether upstream ArtCraft apps get a section in the catalog or are left out entirely.
