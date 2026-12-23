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
