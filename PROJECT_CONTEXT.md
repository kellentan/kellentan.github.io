# kellentan.github.io — Project Context

Last updated: 2026-12-23
Status: Maintenance (redesign live; content edits on request)
Latest log entry: `PROJECT_LOG.md` — 2026-12-23, "News emojis and logos, About text, and a stale-CSS fix merged to master"

## 1. Resume Here
- **Current objective:** Keep refining Kellen Tan Cheng's personal academic/professional website on request (design and content).
- **Current state (as of 2026-12-23):** The redesign (single-column layout, profile header, News with emojis and logos, card-based Publications, `#006FB9` accent) is live at https://kellentan.github.io. `master` and `redesign` point at the same commit (this docs update). `redesign` is the working branch; keep it, never delete it.
- **Next action:** Ask the user for the next change, start the local preview (Section 8), and make the edit on `redesign`. Do not merge to `master` unless the user asks.
- **Read first:** this file, then the latest entry in `PROJECT_LOG.md`, then `_config.yml` (`author:` block), `_pages/about.md`, and `_data/publications.yml`.
- **Run from:** the repository root (`kellentan.github.io/`).
- **Baseline check:** `source .preview/env.sh && bundle exec jekyll build --config _config.yml,.preview/_config.dev.yml -d .preview/_site` → ends with `done in N seconds.` and no errors. (Requires the local toolchain in Section 8.)
- **Do not modify:** `master` (no merges or pushes without explicit user approval); do not delete branch `redesign`; nothing outside the repo folder.
- **Required access:** Git push to `github.com/kellentan/kellentan.github.io` needs a sign-in as the `kellentan` GitHub account, or another account with write access.
- **Blockers:** None.

## 2. Overview
A personal website built with Jekyll and the academicpages / Minimal Mistakes template, hosted by GitHub Pages. GitHub Pages rebuilds automatically from `master` on every push, and there is no Actions workflow. Pages:

- **Home (`/`):** profile header, About, and News.
- **Publications (`/publications/`):** papers grouped by year.
- **CV:** a PDF at `/files/cv.pdf`.

Other template pages (talks, teaching, portfolio, blog archives) exist but are not in the top menu.

## 3. Objectives and Non-Goals
- **Goals:** a clean, minimal look with one accent color; easy content upkeep through config and data files; correct display on desktop and phones.
- **Non-goals (for now):** a blog, the talks/teaching/portfolio sections, analytics, comments.

## 4. Current State (as of 2026-12-23)
- **Top bar:** "Kellen Tan Cheng" plus a single menu item, Publications. The CV is reached via the quick-link icon instead.
- **Home profile header** (`_includes/profile-header.html`):
  - **Photo:** 3:4 ratio with a 2px accent border and rounded corners.
  - **Name:** "Kellen Tan Cheng (程凱倫)".
  - **Position and location:** "Member of Technical Staff @ Microsoft · Mountain View, CA". On phones the location moves to its own line.
  - **Education:** two blocks, Princeton (PhD candidate, on leave) and UCLA (B.S.).
  - **Quick links:** 6 icon-only buttons in this order: Google Scholar, GitHub, LinkedIn, Bluesky, X, CV.
  - **Separator:** a soft full-width bottom shadow below the header. There is no card border.
- **About:** three paragraphs in `_pages/about.md`. The first mentions "artifact generation and editing in PowerPoint scenarios".
- **News:**
  - **Items:** 15, newest first, from Nov. 2026 back to Aug. 2022. Each is an outlined box.
  - **Dates:** bold, accent-colored and vertically centered, in a fixed 6em column. Wrapped text lines share one indent.
  - **Endings:** each item ends with an emoji (🥳 🏝️ 🇲🇦 🇮🇳 🇲🇽 🇸🇬) or an inline brand logo (Princeton, IBM ×2, Samsung, Microsoft) instead of a period.
  - **Scrolling:** the list scrolls internally with 5 items visible, and the bottom edge fades while more remain.
- **Publications:**
  - **Header:** title "Publications" with no underline, then an intro sentence linking to Google Scholar.
  - **Sections:** one per year (2026, 2025, 2024, 2023) holding 6 papers in total.
  - **Cards:** each paper is a shadowed card showing the title (slightly larger than the authors), the authors (own name bold), the venue (accent color, italic), and outlined **Paper** and **BibTeX** buttons. BibTeX copies the citation to the clipboard.
- **Sidebar:** disabled on all pages (`author_profile: false` in `_config.yml` defaults).

## 5. Project Layout
| Path | Role | Notes |
|---|---|---|
| `_config.yml` | Site settings and the `author:` profile data | Jekyll only reads it at startup. Restart `jekyll serve` after editing. |
| `_data/navigation.yml` | Top-bar menu items | Currently only Publications. |
| `_data/publications.yml` | **Source of truth for publications** | Schema in Section 7. |
| `_pages/about.md` | Homepage content (About + News) | The front matter turns on the profile header. |
| `_pages/publications.html` | Publications page template | Renders `_data/publications.yml`; contains the copy-BibTeX script. |
| `_includes/profile-header.html` | Homepage header markup | Reads `site.author`. |
| `_includes/news-scroll.html` | Script that makes `.news-list` scroll with N items visible | Used as `{% include news-scroll.html visible=5 %}`. |
| `_layouts/single.html` | Main page layout | Adds `profile_header` and `plain_title` support. |
| `_sass/_variables.scss` | Theme variables | `$accent-color`, `$accent-tint`, `$accent-dark`, `$content-max-width`. |
| `_sass/_profile-header.scss` | Styles for the profile header and News list | |
| `_sass/_publications.scss` | Styles for publication cards and buttons | |
| `_sass/_page.scss`, `_masthead.scss`, `_archive.scss` | Single-column layout and the title/h2 accent underline | |
| `assets/css/main.scss` | Sass entry point | Imports `profile-header` and `publications`. |
| `files/cv.pdf` | CV PDF | Linked from the CV quick link (`author.cv`). |
| `images/profile_picture.JPG` | Profile photo | 1330×1773 px. |
| `images/logos/*.svg` | Inline News logos: `princeton.svg` (Wikimedia Commons "Princeton seal.svg", public domain), `ibm.svg` (Simple Icons v12.0.0, CC0), `samsung.svg` (Simple Icons v16.41.0, CC0), `microsoft.svg` (four squares in official colors) | Each file notes its source in a comment and has an emoji-sized built-in `width`/`height`. Logos are their owners' trademarks. IBM and Microsoft were removed from Simple Icons in v13. |
| `_includes/head.html` | Page `<head>` | The stylesheet link is `main.css?v=<build time>` so each deploy busts browser caches. |
| `_publications/` | Template sample publication collection | Not used by the Publications page, but still builds pages under `/publication/...`. |
| `.preview/` | **Local-only** preview toolchain | Ignored via `.git/info/exclude`, never committed (Section 8). |

## 6. Sources of Truth and Key Artifacts
| Artifact | Authority | Consumers |
|---|---|---|
| `_config.yml` `author:` block | Source | Profile header, SEO meta, top bar (`title`) |
| `_data/publications.yml` | Source | `_pages/publications.html` |
| News list in `_pages/about.md` | Source | Homepage |
| `_sass/_variables.scss` `$accent-color` | Source | Every accent-colored element |
| `.preview/_site/`, `.preview/_site_baseline/` | Generated | Local preview only |
| Live site | Generated by GitHub Pages from `master` | Public |

## 7. Content Formats

**Profile fields** (`_config.yml` → `author:`):
- `name`: plain name, also used in alt text and SEO.
- `name_native: "程凱倫"`: shown in parentheses after the name.
- `bio`: the position line.
- `location`.
- `education`: a list of blocks, each a list of lines, e.g. `- ["B.S. in Electrical Engineering", "University of California, Los Angeles (UCLA)"]`.
- Link fields: `googlescholar`, `github`, `linkedin`, `bluesky`, `twitter: "kellentan00"` (rendered as a link to `https://x.com/kellentan00`), and `cv: "/files/cv.pdf"`.
- A quick-link icon appears only when its field is set.

**Publication entry** (`_data/publications.yml`; years sort newest first, and file order is kept within a year):
```yaml
- title: "Paper title"
  authors: ["Kellen Tan Cheng", "Coauthor"]   # names listed in highlight_authors (front matter of publications.html) are bolded
  venue: "EACL 2026 Main Conference Proceedings (Oral)"
  year: 2026
  url: "https://aclanthology.org/..."
  bibtex: |
    @inproceedings{...}
```

**News item** (in `_pages/about.md`, newest at the top, above the `{: .news-list}` line):
```markdown
- **Nov. 2026** Text with optional [linked title](https://...).
```
Rules:
- The leading bold date is required. The date column assumes labels no wider than "Sept. 2026"; widen `$news-date-width` in `_sass/_profile-header.scss` if needed.
- Paper titles are linked, never quoted.
- End each item with an emoji or logo instead of a period. Inline logo syntax (kramdown):
  ```markdown
  … at IBM Research ![IBM](/images/logos/ibm.svg){: .news-logo .news-logo--ibm}
  ```
  `.news-logo` sizes the image like an emoji (1.05em). The `--ibm` and `--samsung` modifiers shrink the wide wordmarks. A new logo SVG needs a small `width`/`height` on its `<svg>` root as a stale-CSS fallback.

**Page front-matter flags:**
- `profile_header: true`: show the homepage header.
- `plain_title: true`: no accent underline under the page title.

## 8. Environment, Access, and Commands
- **Production build:** GitHub Pages builds with the `github-pages` gem (Jekyll 3.10.0). The local toolchain mirrors this.
- **Local toolchain (this machine, inside `.preview/`):**
  - Ruby 3.3 in a conda environment at `.preview/env`, with gems under `.preview/bundle`.
  - `.preview/env.sh` sets `PATH`, `GEM_HOME`, `BUNDLE_*` and `CONDA_PKGS_DIRS` to repo-local paths.
  - The macOS system Ruby (2.6) is too old for the `github-pages` gem.
  - Nothing is installed outside the repo.
- **Recreate the toolchain if `.preview/` is missing** (run from the repo root, with miniforge/conda available):
  ```bash
  mkdir -p .preview && grep -qx '.preview/' .git/info/exclude || echo ".preview/" >> .git/info/exclude
  CONDA_PKGS_DIRS=$PWD/.preview/conda-pkgs CONDA_REGISTER_ENVS=false conda create -y -p .preview/env -c conda-forge ruby=3.3 compilers make pkg-config
  # write .preview/env.sh exporting: PATH=.preview/env/bin:$PATH, GEM_HOME/GEM_PATH=.preview/gems,
  #   BUNDLE_PATH=.preview/bundle, BUNDLE_USER_HOME=.preview/bundle-home, BUNDLE_APP_CONFIG=.preview/bundle-config
  source .preview/env.sh && gem install -N bundler && bundle install
  ```
- **Visualizer:** run `.preview/serve.sh` (stop with Ctrl-C). It starts three servers:

  | Port | Content |
  |---|---|
  | `localhost:4000` | The working branch, live-reloaded |
  | `localhost:4001` | A static build of `master`, built from a git worktree at `.preview/baseline` |
  | `localhost:4100` | Comparison dashboard (`.preview/dashboard/index.html`) |

  - **Dashboard features:** compare mode, branch-only mode, and an all-devices mode at 1440/768/390 px.
  - **Options:** `NO_OPEN=1` skips opening the browser; `BASELINE_REF=<ref>` compares against another ref.
  - **Watcher config:** `serve.sh` also generates `.preview/_config.dev.yml`, which adds `.preview` to Jekyll's `exclude` list so the file watcher ignores it.
  - **Simpler alternative:** `bundle exec jekyll serve --livereload --config _config.yml,.preview/_config.dev.yml`.
- **Screenshots:** headless Microsoft Edge is available at `/Applications/Microsoft Edge.app` and can't render narrower than about 500 px. To check phone widths, load the page inside a narrower iframe and measure.
- **Push:** the agent shell disables interactive git credentials (`GCM_INTERACTIVE=Never`). A push needs either the user running `git push` themselves or a one-command override with their explicit approval. `gh` is not installed and the agent's GitHub tools are read-only, so the user opens PRs, e.g. via `https://github.com/kellentan/kellentan.github.io/compare/master...redesign`.

## 9. Constraints and Invariants
- **User rules:**
  - Never merge to or push to `master` without explicit user approval.
  - Make no changes outside the repo folder; the session state folder is the only exception.
  - Show changes in the visualizer before finalizing.
  - Ask the user when something is unclear.
- **Commit identity:** `Kellen Cheng <54748182+kellentan@users.noreply.github.com>`, set in the repo-local git config to match earlier history. Do not use the work email.
- **Theme color:** change it only through `$accent-color`. Its shades are derived automatically, and light colors are darkened for readable text.
- **Alignment:**
  - The masthead and `#main` share `$content-max-width` (900px).
  - The profile header has no side padding, so the photo lines up with the body text.
  - The bottom shadow spans the full column width.

## 10. Current Decisions
| Decision | Rationale | Established |
|---|---|---|
| No sidebar; profile header on Home only | More room for content; a cleaner look | `PROJECT_LOG.md` 2026-12-23 |
| Accent `#006FB9`, outline-only style | Calm and readable (5.28:1 contrast on white); a minimal look | 2026-12-23 |
| Profile header separated by a bottom shadow, not a card | A card either misaligned the photo or stuck out past the column | 2026-12-23 |
| Publications in a data file with official BibTeX | Easy to add papers; accurate citations | 2026-12-23 |
| News newest first, 5 visible, scrollable | Keeps the homepage short | 2026-12-23 |
| Icon-only quick links | Keeps 6 links on one row at all widths | 2026-12-23 |
| News flags stay Unicode emoji, not images | The user accepted that Chrome and Edge on Windows show letter pairs (e.g. "SG") | `PROJECT_LOG.md` 2026-12-23 (second entry) |
| Versioned stylesheet URL and built-in SVG sizes | Stale cached CSS made logos about 800px wide after a deploy | `PROJECT_LOG.md` 2026-12-23 (second entry) |

## 11. Validation and Quality Bar
Before proposing a change, confirm:
- A production build (`JEKYLL_ENV=production`, the minified output) succeeds.
- Pages look right at roughly 1440, 1200, 768 and 500 px with no horizontal scrolling.
- After any News or Publications edit:
  - The BibTeX copy button still works.
  - The News list still shows 5 items fully.
  - News text lines still share one left edge.
  - Every `images/logos/*` file loads.
- After merging to `master`:
  - The "pages build and deployment" run for the new `master` commit concludes `success`.
  - A private window on https://kellentan.github.io shows the change. A normal window may hold cached assets for up to 10 minutes (`max-age=600`).

## 12. Known Issues and Risks
- **`_publications/` sample pages:** the template samples still build under `/publication/...`. Nothing links to them.
- **Handoff files are public:** since the `4634561` merge, https://kellentan.github.io/PROJECT_LOG.md and `/PROJECT_CONTEXT.md` return 200 as raw Markdown. They contain no secrets but do describe local machine paths. To stop publishing them, add both to `exclude` in `_config.yml` (Needs the user's decision).
- **Flag emoji on Windows:** the Windows emoji font has no country flags. Chrome and Edge on Windows show "MA", "IN", "MX" and "SG" instead; Firefox shows flags. The user accepted this. The fix would be flag images (e.g. Twemoji, CC-BY 4.0).
- **`.preview/` exists only on this machine.**

## 13. Next Steps
- **Required:** none pending. Wait for the user's next request.
- **Optional, offered to the user and not yet decided:**
  - Exclude the handoff docs from the Jekyll build (they are now public).
  - Delete the unused `_publications/` samples.
  - Tone down blue links in News (underline only).
  - Normalize "May." to "May".
  - Add the Chinese name to the top bar.
