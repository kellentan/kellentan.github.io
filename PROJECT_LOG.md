# kellentan.github.io — Project Log

This file records dated work sessions, decisions, validation, and outcomes.
The authoritative current project state is maintained in `PROJECT_CONTEXT.md`.

## 2026-12-23 — Site redesigned, merged via PR #1, and live on GitHub Pages

Session window: 2026-12-23T00:41Z – 08:46Z (2026-12-22 16:41 – 2026-12-23 00:46 America/Los_Angeles). Copilot CLI session `ed9889ba-181b-4ed9-a536-3aa3733ef15a`.

### Objective
Clone the site, set up a local visualizer, and redesign and improve the homepage and Publications page on a separate branch.

### Scope and Constraints
These are the user's rules:
- Work on a branch.
- Do not merge to `master` without permission.
- Make no changes outside the repo folder.
- Set up the visualizer before making any edits.
- Consult the user when something is unclear.

### Work Completed
1. **Setup**
   - Cloned to `/Users/kellentan/GitHub/kellentan.github.io` and created branch `redesign`.
   - Built a repo-local Ruby 3.3 toolchain (conda) plus the `github-pages` gem (Jekyll 3.10.0) under `.preview/`, git-ignored via `.git/info/exclude`.
   - Wrote `.preview/serve.sh`, which serves the branch on :4000 with live reload, a `master` baseline from a git worktree on :4001, and a dashboard on :4100.
   - Fixed two setup problems: the baseline build produced empty HTML when run with `-s`, so it now builds from the worktree directory; and the watcher was crawling `.preview/`, so the dev config overlay now excludes it.
2. **Layout**
   - Removed the author sidebar site-wide.
   - Switched to a single 900px column shared by the masthead and content.
   - Added a homepage profile header.
   - Renamed "Biography" to "About".
   - Several layouts were tried and rejected before the final one:

     | Attempt | Rejected because |
     |---|---|
     | Larger photo in the sidebar | The sidebar limited how big it could get |
     | Shadow card | The photo sat indented relative to the text |
     | Card extending past the column | It visibly overhung the sections below |
     | Media card with a flush photo | The user preferred the indented look |
     | Indenting the sections below | Didn't fix the overall look |
     | Tapered bottom shadow | Narrower than the sections below |

     **Final:** no card, with a full-width gradient shadow under the header.
3. **Theme**
   - Introduced `$accent-color` with derived tint and dark shades.
   - Tried `#66FFBF` (mint) and `#DA291C` (red); the user chose `#006FB9` (blue).
   - Toned the design down to outline-only: accent photo border, outlined chips and buttons, accent underlines under page titles and h2s.
4. **Profile header content**
   - Name with the Chinese name (程凱倫), added via `author.name_native`.
   - Position · location on one line.
   - `author.education` blocks for Princeton and UCLA.
   - Icon-only quick links, adding X (`kellentan00`) and CV (`/files/cv.pdf`).
   - Removed the placeholder blurb.
   - Changed the masthead and site title to "Kellen Tan Cheng" and removed the CV menu item.
5. **News**
   - Added 15 items, newest first. Paper titles are linked rather than quoted.
   - **Boxes:** each item is an outlined box.
   - **Dates:** no brackets; bold, accent-colored, vertically centered, in a 6em column with the text hanging-indented.
   - **Scrolling:** `_includes/news-scroll.html` shows 5 items with a fade.
6. **Publications**
   - Moved the data to `_data/publications.yml`: 6 papers with official BibTeX from the ACL Anthology and arXiv.
   - Year sections, newest first.
   - Shadowed cards with Paper and copy-BibTeX buttons.
   - Title "Publications" without an underline, plus a Google Scholar intro sentence.
   - Larger year headings and accent-colored venues.
   - Deleted the duplicate `_pages/publications.html` template and renamed `_pages/publications.md` to `.html`.
   - Fixed the EACL 2026 link, which had pointed at the site itself, to `https://aclanthology.org/2026.eacl-long.105/`.
7. **Release**
   - Committed `228838a` "Redesign homepage and publications" (28 files changed: +606 / −122 lines).
   - Pushed `redesign`; the user created and merged PR #1.

### Files Changed
| Path | Change |
|---|---|
| `_config.yml` | Updated: title/name; `name_native`, `education`, `twitter`, `cv`; `author_profile: false` defaults |
| `_data/navigation.yml` | Updated: removed CV |
| `_data/publications.yml` | Created |
| `_includes/profile-header.html`, `_includes/news-scroll.html` | Created |
| `_layouts/single.html` | Updated: `profile_header`, `plain_title` |
| `_pages/about.md` | Updated: title, profile header flag, News |
| `_pages/publications.html` | Replaced (formerly `publications.md`); old template deleted |
| 12 other `_pages/*` files (archives, cv, markdown, portfolio, sitemap, talks, teaching, etc.) | Updated: removed `author_profile: true` |
| `_sass/_profile-header.scss`, `_sass/_publications.scss` | Created |
| `_sass/_variables.scss`, `_page.scss`, `_masthead.scss`, `_archive.scss`, `assets/css/main.scss` | Updated |

### Decisions
- **Decision:** `#006FB9` accent with an outline-only, minimal style.
  **Rationale:** the user's preference; readable 5.28:1 contrast on white.
- **Decision:** profile header separated by a full-width bottom shadow, with no card.
  **Rationale:** keeps the photo, text and section edges aligned.
- **Decision:** commit as the `kellentan` noreply address in the repo-local git config.
  **Rationale:** matches the repo history and keeps the work email out of a public repo.
- **Decision:** News newest first, 5 visible.
  **Rationale:** keeps the homepage short.

### Validation
- Production builds (`JEKYLL_ENV=production`) succeeded with no errors.
- **Browser measurements** (headless Edge):
  - No horizontal overflow at 360–1440 px.
  - The photo lines up with the body text.
  - All 6 quick links sit on one row.
  - News shows exactly 5 items with matching text indents, and every date is centered (0 px offset).
  - Copying BibTeX produced the exact entries, and the minified script still works.
- **Post-merge:** `origin/master` = `38c999c` (Merge pull request #1). https://kellentan.github.io returns `<title>About - Kellen Tan Cheng</title>` with the new profile header.

### Outcome
The redesign is live. `redesign` was fast-forwarded to `38c999c` and is the working branch. The handoff docs were added on `redesign` only and not merged, per the user.

### Issues and Follow-Ups
- Pushing needed a per-command override of the shell's non-interactive credential settings, with the user's approval.
- See the optional next steps in `PROJECT_CONTEXT.md`.

### References
- PR: https://github.com/kellentan/kellentan.github.io/pull/1 (created 2026-12-23T08:45Z, merged)
- Commits: `228838a` (redesign), `38c999c` (merge on `master`)

## 2026-12-23 — News emojis and logos, About text, and a stale-CSS fix merged to master

Session window: about 2026-12-23T09:10Z – 09:30Z. Same Copilot CLI session `ed9889ba-181b-4ed9-a536-3aa3733ef15a`.

### Objective
Apply small content and visual updates on `redesign`, record them in these handoff docs, and merge them into `master`. The user approved merging into `master` and keeping `redesign`.

### Work Completed
1. **About:** the first paragraph now ends "…artifact generation and editing in PowerPoint scenarios." In the second paragraph, "usage of language/foundation models" became "use of foundation models".
2. **News:** each item's final period was replaced by the emoji or logo the user chose:

   | Item | Ending |
   |---|---|
   | Nov. 2026, Sept. 2026, Nov. 2024, May 2024 | 🥳 |
   | Mar. 2026, Dec. 2025 | 🇲🇦 |
   | Oct. 2025 (IJCNLP-AACL) | 🇮🇳 |
   | Oct. 2024 | 🏝️ |
   | Mar. 2024 | 🇲🇽 |
   | Oct. 2023 | 🇸🇬 |
   | Oct. 2025 (Microsoft) | Microsoft logo |
   | May 2025, Jun. 2024 | IBM logo |
   | Jan. 2025 | Samsung logo |
   | Aug. 2022 | Princeton logo |

3. **Logos:** Unicode has no characters for these brands, so they are SVG files in `images/logos/`, shown inline with `.news-logo` styles.
   - **Princeton:** the official shield, from Wikimedia Commons "File:Princeton seal.svg" (public domain).
   - **IBM:** Simple Icons v12.0.0 (CC0). IBM was removed from Simple Icons in v13, and the `@latest` CDN path served a stale copy, so the last version that included it was pinned.
   - **Samsung:** Simple Icons v16.41.0 (CC0).
   - **Microsoft:** the four squares in official colors, built by hand because Microsoft was also removed in v13.
   - **Sizing:** the wide wordmarks have tightened view boxes and are rendered shorter.
4. **First merge:** committed `7535928`, merged `redesign` into `master` as `4634561` (`--no-ff`) and pushed. GitHub Pages run #359 succeeded at 09:17:10Z.
5. **Stale-CSS fix:** after the deploy, the user's normal browser window showed the logos very large; a private window looked fine.
   - **Cause:** `main.css` has a fixed URL and is cached for 10 minutes (`max-age=600`). A browser holding the old CSS drew the new SVGs at their default size, measured at about 829px wide.
   - **Fix** (commit `4e5307b`): the stylesheet link in `_includes/head.html` now ends in `?v={{ site.time | date: '%s' }}`, and each logo `<svg>` has an emoji-sized built-in `width`/`height`.
6. **Docs:** updated both handoff docs and fast-forwarded `master` to `redesign` so the two branches point at the same commit. `redesign` was kept.

### Files Changed
| Path | Change |
|---|---|
| `_pages/about.md` | Updated: About paragraphs 1–2; News item endings |
| `_sass/_profile-header.scss` | Updated: `.news-logo` styles |
| `images/logos/princeton.svg`, `ibm.svg`, `samsung.svg`, `microsoft.svg` | Created; later updated with built-in sizes |
| `_includes/head.html` | Updated: versioned stylesheet URL |
| `PROJECT_CONTEXT.md`, `PROJECT_LOG.md` | Updated |

### Decisions
- **Decision:** keep flags as Unicode emoji.
  **Rationale:** the user's choice after being told that Chrome and Edge on Windows show letter pairs instead of flags.
- **Decision:** bust caches with a per-build query string, and give the SVGs built-in sizes.
  **Rationale:** stops cached old CSS from breaking new markup after a deploy.

### Validation
- **Production builds** (`JEKYLL_ENV=production`): succeeded, with all 4 logos copied to `images/logos/`.
- **Local preview checks:**
  - All logos load.
  - News still shows exactly 5 items at 1192px and 492px wide, with no horizontal overflow.
  - Rendered logo sizes: Microsoft 19×19, IBM 38×14, Samsung 73×11, Princeton 15×19 px.
- **Live site after `4634561`:**
  - Pages run #359 concluded `success`.
  - The live HTML includes the logos and the new About text.
  - The live CSS contains the `.news-logo` rules.
  - A fresh browser profile rendered the logos at the expected sizes. Without CSS they rendered about 829px wide, which reproduced the bug.
- **After the fix:**
  - The local stylesheet link is `main.css?v=<digits>` and returns 200.
  - Without CSS, the logos render 20×20, 37×14, 72×11 and 16×20 px. With CSS the sizes are unchanged.
- **Not yet verified:** the deploy of the final fast-forwarded `master` commit. See Follow-Ups.

### Outcome
`master` and `redesign` both point at the commit that adds this entry. It contains `7535928`, `4634561`, `4e5307b` and the docs update. Branch `redesign` is kept.

### Issues and Follow-Ups
- Confirm that the Pages run for the final `master` commit succeeds and that a normal browser window shows correctly sized logos.
- The handoff docs are now publicly served at the site root. Ask the user whether to add them to `exclude` in `_config.yml`.

### References
- Commits: `7535928`, `4634561` (merge), `4e5307b`
- GitHub Pages run #359: https://github.com/kellentan/kellentan.github.io/actions/runs/51295725103
