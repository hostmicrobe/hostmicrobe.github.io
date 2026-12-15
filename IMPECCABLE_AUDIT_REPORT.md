# Impeccable Full Design Audit & UX Critique — Host + Microbe (Beiting Lab / CHMI)

`Method: dual-agent (A: 288124bb-fa27-45fd-94b2-10f38a87e3f9 · B: 79ddd038-c949-491d-bbba-c35ef84dc280)`
`Branch: impeccable-audit` (no site code modified; `master` untouched)

---

## Executive Scores

### 1. Technical Audit Health Score (`impeccable audit`)

| # | Dimension | Score | Key Finding |
|---|-----------|------:|-------------|
| 1 | Accessibility | **1/4** | Primary accent `#4fb1ba` on `#fff` is **2.52:1** (fails WCAG AA); infinite 3s sidebar carousel has no `prefers-reduced-motion` or pause control (WCAG 2.2.2); 51 team images lack `alt` |
| 2 | Performance | **1/4** | **16.50 MB** of sidebar carousel images eagerly loaded on every page (`data-ignore`) + **5.80 MB** homepage hero + 204 third-party embeds & render-blocking script on `/publications/` |
| 3 | Theming | **2/4** | Hydejack Pro dark-mode tokens exist, but 415 inline styles, hard-coded colors, failing light/dark muted tokens, and unadapted light-only badges break consistency |
| 4 | Responsive Design | **2/4** | Base Hydejack grid/drawer work, but 17 undefined Bootstrap 3/`blotter` classes (`memberbox`, `bigspacer`, `pull-left`, `media-*`, `.pub*`), fixed image widths, 853px Vimeo iframe, and 204 right-floated badges degrade mobile layouts |
| 5 | Implementation Integrity | **1/4** | Catastrophic `jekyll-replace-img` regex wraps & duplicates the entire `/team/` page (52.8 KB) inside one `<hy-img>`; 86 empty `<img src="">`; 10 empty `href=""`; 3 404 PDFs; 97 mixed-content `http://` links; 75 starter/leftover URLs in `sitemap.xml` |
| **Total** | | **7/20** | **Poor (major overhaul)** |

### 2. UX Design Health Score (`impeccable critique` — Nielsen's 10 Heuristics)

| # | Heuristic | Score | Key Issue & Fixes for Next Point |
|---|-----------|------:|----------------------------------|
| 1 | Visibility of System Status | **1/4** | No active nav highlight or `aria-current`; `cover: true` hides homepage; silent external jump on `Protocols and Services` (`F7, F9, F16 -> 2`) |
| 2 | Match System / Real World | **1/4** | Team lives under `/blog/team/`; press under `/projects/`; dateless research pillars stamped `2026`; fictional "Richard Hendricks" `/resume/` indexed; typos & stale 2020/2021 copy (`F4, F5, F11, F13 -> 2`) |
| 3 | User Control and Freedom | **2/4** | Interior member/research/press pages lack "Back to..." and sibling nav (`other-projects.html` commented out); 3s carousel cannot be paused (`F6, F14 -> 3`) |
| 4 | Consistency and Standards | **1/4** | 32 `layout: post` vs 19 `layout: member` team profiles; unloaded Bootstrap 3/Font Awesome markup; 2.52:1 link contrast; missing `alt` (`F1, F2, F8, F15 -> 2`) |
| 5 | Error Prevention | **1/4** | 10 empty `href=""`, 3 404 PDFs, broken `www.microbiomedb.org` relative link, 97 HTTP mixed-content PDFs, dead `placehold.it` `srcset` (`F3, F12 -> 2`) |
| 6 | Recognition Rather Than Recall | **1/4** | No Home/About, Contact, or Join Us in nav; icon-only dark-mode & social controls; 102 publications & 51 team members lack jump nav or grouping (`F5, F9, F10, F19 -> 2`) |
| 7 | Flexibility and Efficiency | **1/4** | Search commented out; no publication year jump-links or filters; 16.5 MB eager carousel tax on every page (`F6, F10, F19 -> 2`) |
| 8 | Aesthetic and Minimalist Design | **1/4** | Unstyled vertical team dump; 204 floating publication badges; 75 exposed template URLs; dangling `<hr class="dingbat related" />` (`F1, F4, F8, F10 -> 2`) |
| 9 | Error Recovery | **1/4** | Stock 404 page has only a Home link; empty `href=""` links silently reload or open blank tabs (`F3, F20 -> 2`) |
| 10 | Help and Documentation | **n/a** | Static academic research lab site without complex application workflows; contact/onboarding gaps scored under H2/H6 |
| **Total** | | **10/36** | **Critical (27.8%)** |

**Issue Counts (combined, deduplicated):** 6 **P0** · 10 **P1** · 9 **P2** · 3 **P3** (28 total findings)

---

## Design Specificity & Implementation Integrity Verdict

**FAIL — Unreconciled multi-era template stack with severe DOM corruption and leftover demo content.**

- **Design Review (Assessment A):** Composition, typography (`Roboto Slab` + `Noto Sans`), colors (`rgb(79,177,186)` + `rgb(25,55,71)`), and layout grid are untouched Hydejack Pro 8.5.2 defaults (`_sass/my-inline.scss`, `_sass/my-style.scss`, and `_sass/my-variables.scss` contain zero real lab styling). Nothing in the visual system or IA reflects a PennVet One-Health genomics & infectious disease center.
- **Technical Scan (Assessment B):** Three incompatible markup eras collide without reconciliation: (1) Hydejack Pro 8.5.2 with **75 leftover starter/demo URLs** still published in `_site/sitemap.xml` (including a fictional "Richard Hendricks / Pied Piper" résumé at `/resume/`), (2) ported Bootstrap 3 / Trevor Bedford `blotter` templates (`team/index.html`, `_layouts/member.html`) referencing **17 undefined CSS classes** and unloaded Font Awesome icons, and (3) a 101 KB hand-edited `publications.md` with **415 inline styles**, **204 third-party embeds**, **97 `http://hostmicrobe.github.io` mixed-content links**, **10 empty `href=""`**, and **3 404 PDF links**. Worse, a regex mismatch in `_config.yml`'s `jekyll-replace-img` actively corrupts and duplicates the entire `/team/` DOM (52.8 KB swallowed into one malformed `<hy-img>`).

---

## Overall Impression

The science behind Host + Microbe is impressive—102 publications through 2026 (including *Nature Microbiology* and *Cell Reports*), MicrobiomeDB, DIYtranscriptomics, and authentic One-Health field photography from PennVet, Brazil, and the Galápagos. Right now, however, the website actively obscures and undermines that credibility: landing on a 16.5 MB full-screen curtain, hitting typos in the opening paragraph, encountering a broken DOM on `/team/`, and dead-clicking empty or mixed-content links on `/publications/`. **Single biggest opportunity:** strip the leftover Hydejack demo clutter, fix the `/team/` DOM & Bootstrap/layout mismatch, optimize media, and rebuild the homepage + publications + team around the lab's actual audiences (prospective trainees, collaborators, and grant reviewers).

---

## What's Working (Positive Findings)

1. **Authentic scientific & field photography:** Original microscopy (`saa1.png`, confocal organoids) and fieldwork images (Galápagos, Brazil, PennVet, bat WNS) anchor the lab's One-Health identity far better than stock imagery—once compressed and placed intentionally.
2. **Active publication record & open-science ethos:** Publications are maintained through 2025–2026, and open resources (MicrobiomeDB, DIYtranscriptomics, `protocols.hostmicrobe.org`) are genuine differentiators.
3. **Solid Hydejack Pro base architecture:** Semantic landmarks (`header`, `nav`, `main`, `footer`), dark-mode CSS custom properties (`--body-bg`, `--body-color` achieving **7.78:1** in dark mode and **4.96:1** for dark-mode accent), Google Fonts `display=swap`, clean heading/alt structure on `/research/` and `/press/`, and Schema.org `CreativeWork` microdata provide a strong foundation to build on.

---

## Priority Issues (Top 5)

1. **[F1 · P0] Catastrophic `jekyll-replace-img` regex corrupts & duplicates `/team/` DOM + 17 undefined Bootstrap 3/FA classes**
   - **Location:** `_config.yml:340-347`, `team/index.html:8-69`, `_layouts/member.html:7-190`, `_site/team/index.html` (bytes 12,053–64,911)
   - **Impact:** Because `re_img` requires `/>` and `team/index.html` uses `<img width=260 ...>` without `/>`, Jekyll swallows **52,867 characters** across all 51 members into a single malformed `<hy-img>` tag, duplicates the roster inside `<noscript>`, unbalances `<div>`s (572 opens vs 575 closes), and leaves 43 alumni with **86 broken `<img src="">`** tags. Meanwhile 17 Bootstrap 3 / `blotter` / Font Awesome classes are undefined, collapsing the grid and hiding profile icons.
   - **Fix:** Replace `team/index.html` and `_layouts/member.html` with semantic HTML + native CSS Grid in `_sass/my-style.scss`, guard missing alumni photos with `{% if member.image %}`, replace Font Awesome with inline SVGs/icomoon, and disable `jekyll-replace-img` in favor of native `<img loading="lazy" decoding="async">`.
   - **Suggested command:** `/impeccable harden` + `/impeccable layout`

2. **[F2 · P0] 16.50 MB of sidebar carousel images eagerly loaded on every page (+ 5.80 MB homepage hero) with unstoppable 3s animation**
   - **Location:** `_includes/body/sidebar.html:18-23`, `_includes/my-head.html:25-89`, `assets/img/carousel/*`, `index.md:9` (`assets/img/saa1.png`), `assets/img/projects/leishDuo.jpg` (10.34 MB)
   - **Impact:** Every page forces mobile and desktop visitors to eagerly download **16.50 MB** (`swissroll_saa1.png` alone is 5.44 MB), plus **5.80 MB** for `saa1.png` on Home (~22.3 MB total). The 3-second infinite crossfade has no `prefers-reduced-motion` rule and no pause control (WCAG 2.2.2 Level A violation).
   - **Fix:** Compress/resize imagery to WebP/AVIF (<100 KB each), use a single static or lazy-loaded sidebar image, add `@media (prefers-reduced-motion: reduce)` and a pause control if any animation remains, and strengthen `.sidebar-carousel-overlay` to `rgba(0,0,0,0.5)` so white text passes WCAG AA.
   - **Suggested command:** `/impeccable optimize` + `/impeccable animate`

3. **[F3 · P0] Broken publication links (10 empty `href=""`, 3 404 PDFs, 97 HTTP mixed-content links) & 204 third-party embeds**
   - **Location:** `publications.md:9-1017` (101 KB, 415 inline styles, 102 Altmetric + 102 Dimensions embeds)
   - **Impact:** Clicking 3 paper titles and 7 PDF links reloads the page or opens blank tabs; 3 PDFs 404 (`Fuchs_NatureCancer_CAR-T_2022`, `Fuchs_CellReports_2016.PDF`, `Wilmore_CHM.pdf`); 97 `http://hostmicrobe.github.io/pubs/...` links trigger mixed-content warnings; synchronous `embed.js` blocks rendering and 204 badges flood the network (with 52 malformed `data-doi="https://doi.org/..."`).
   - **Fix:** Migrate publications to structured `_data/publications.yml` rendered by a clean Liquid template with root-relative `/pubs/...` paths, omitted links when absent, `target="_blank" rel="noopener noreferrer"`, year jump-nav + client-side search/filter, and deferred/lazy-loaded (or removed) metric badges.
   - **Suggested command:** `/impeccable harden` + `/impeccable distill`

4. **[F4 · P0] 75 leftover Hydejack demo/starter URLs publicly indexed in `sitemap.xml` (including fictional "Richard Hendricks" `/resume/`)**
   - **Location:** `_site/sitemap.xml`, `resume.md`, `_data/resume.yml`, `forms-by-example.md`, `docs/`, `CHANGELOG.md`, `posts.md`, `_featured_categories/hyde*.md`, `assets/Resume.pdf`
   - **Impact:** Search engines index unmodified theme documentation and an HBO *Silicon Valley* parody résumé under `hostmicrobe.org`, damaging institutional credibility with grant reviewers and trainees.
   - **Fix:** Remove or exclude all demo/starter pages in `_config.yml` and move `team/_posts/` into a dedicated `team` Jekyll collection so members no longer live under `/blog/team/`.
   - **Suggested command:** `/impeccable distill`

5. **[F5 · P0] Missing "Join Us / Open Positions" and "Contact" paths + full-screen homepage curtain (`cover: true`)**
   - **Location:** `_config.yml:49-65`, `index.md:3`, `_includes/body/footer.html`
   - **Impact:** First-time visitors hit a full-screen cover hiding the lab's mission, and prospective PhD/postdoc trainees or clinical collaborators have no navigation path to open positions, rotations, PennVet street address, or CHMI contact details.
   - **Fix:** Set `cover: false` on `index.md`, showcase the 4 research pillars + recent papers + recruitment/contact CTA directly on the homepage, and add a dedicated **Join Us / Contact** page in the main navigation.
   - **Suggested command:** `/impeccable shape`

---

## Persona Red Flags

- **Prospective PhD Student / Postdoc ("Maya"):** No "Join Us / Rotations / Open Positions" page anywhere; 2020 preprints called "recently" and defunct `1CellBio InDrop` hardware make active projects unclear; clicking current lab members (`layout: post`, 32 files) strips their `position` and `email` so she cannot tell who is a student vs. postdoc or contact them; PI bio ends in a dead Twitter embed.
- **Clinical/Veterinary Collaborator or Grant Reviewer ("Dr. Patel"):** Hits empty `href=""` links on 2025–2026 preprints/papers and 97 `http://` mixed-content PDFs; cannot filter 102 publications by pathogen/topic; finds no PennVet address/CHMI contact block on Home; sees homepage typos (`clinicans`, `enviroment`, `the The University`), `© 2021`, and indexed "Richard Hendricks" `/resume/`.
- **Mobile Visitor ("Casey"):** Forced to download 16.5 MB of hidden sidebar carousel photos on every page; `<iframe width="853" height="505">` in `_projects/onehealth.md:18` overflows horizontally; sidebar nav targets are ~36px (<44px); 204 right-floated badges collide with titles on narrow screens.
- **Accessibility-Dependent User ("Sam"):** Primary link color `#4fb1ba` on `#fff` is **2.52:1** (fails WCAG AA); unstoppable 3s background crossfade violates WCAG 2.2.2; 51 team images lack `alt` attributes; `team/index.html` and `_layouts/member.html` use `<div>`s instead of `<h1>`/`<h2>`; no skip-to-main-content link; no `aria-current="page"` or custom `:focus-visible` rings.
- **First-Time Visitor ("Jordan") & Stress Tester ("Riley"):** Hidden behind `cover: true` with no Home link in nav; "Protocols and Services" silently exits off-site (`no_mark_external: true`); clicking `www.microbiomedb.org` in `_research/microbiomeDB.md:8` hits a 404; `/team/` renders two contradictory profile templates.

---

## Patterns & Systemic Issues

1. **Unreconciled multi-era template drift:** Hydejack Pro 8.5.2, Bootstrap 3 `blotter` team layouts, and raw inline-HTML `publications.md` coexist without shared tokens or CSS—producing 17 undefined classes, split team layouts (32 `post` vs 19 `member`), and the `jekyll-replace-img` DOM corruption bug.
2. **Unoptimized media pipeline:** Raw 2–10 MB camera/microscopy originals are committed directly without resizing or WebP/AVIF conversion, causing 16.5–22.3 MB page loads.
3. **High cognitive load (8/8 rubric failures):** Flat walls of 102 publications and 51 team members with zero chunking, filtering, jump navigation, or progressive disclosure.
4. **Accessibility & contrast neglect in custom additions:** Custom accent color (`2.52:1`), muted tokens (`3.54:1` / `1.92:1`), sidebar overlay scrim (`3.10:1` worst-case), infinite carousel animation, and missing `alt`/headings systematically break WCAG Level A/AA.

---

## All Findings (`F1`–`F28`)

| ID | Sev | Category / H | Where | What | Fix |
|----|-----|--------------|-------|------|-----|
| F1 | P0 | Integrity / H4 | `_config.yml:340-347`, `team/index.html:24,56`, `_site/team/index.html` | `jekyll-replace-img` regex swallows 52.8 KB across all 51 members into 1 `<hy-img>`, duplicating roster & unbalancing `<div>`s | Replace with native `<img loading="lazy" ... />` and disable `replace_img` (`no_img: true`) |
| F2 | P0 | Perf / H7,H8 | `_includes/body/sidebar.html:18-23`, `assets/img/carousel/*`, `index.md:9` | 16.50 MB carousel eagerly loaded on every page + 5.80 MB `saa1.png` + 10.34 MB `leishDuo.jpg` + 3 MB headshots | Resize/convert to WebP (<100 KB); mount 1 static or lazy-loaded sidebar image |
| F3 | P0 | Integrity / H5,H9 | `publications.md` (10x `href=""`, 3x 404 PDFs), `team/index.html:55-57` (86x `<img src="">`) | Empty links reload page; 3 PDFs 404 (`Fuchs_NatureCancer_CAR-T_2022`, `.PDF` case mismatch, missing `Wilmore_CHM.pdf`); 43 alumni render broken `<img src="">` | Guard alumni images with `{% if member.image %}`; fix 3 PDF paths; omit empty `href=""` via YAML data |
| F4 | P0 | Integrity / H2,H8 | `_site/sitemap.xml`, `resume.md`, `_data/resume.yml`, `docs/`, `forms-by-example.md`, `CHANGELOG.md` | 75 leftover Hydejack starter/demo URLs publicly built & indexed (including "Richard Hendricks" résumé) | Remove or exclude starter files in `_config.yml`; move team to a dedicated collection |
| F5 | P0 | UX/IA / H2,H6 | `_config.yml:49-65`, `index.md`, `_includes/body/footer.html` | No "Join Us / Open Positions" or "Contact" page/section; no PennVet address or CHMI contact | Add Join Us / Contact page & homepage CTA with PennVet address and `mailto:beiting@upenn.edu` |
| F6 | P0 | Layout / H4,H8 | `team/index.html:8-69`, `_layouts/member.html:7-190`, `team/_posts/*.md` | 17 undefined Bootstrap 3/`blotter`/FA classes collapse `/team/` & hide icons; 32 `layout: post` vs 19 `layout: member` split drops metadata & crops headshots to 16:9 | Unify all 51 profiles on 1 rebuilt `layout: member` (extending `base`) + native CSS Grid in `_sass/my-style.scss` |
| F7 | P1 | A11y / H4,H8 | `_config.yml:91`, `_sass/_variables.scss:16,19`, `_sass/pro/_dark-mode.scss:14-19` | `#4fb1ba` on `#fff` is **2.52:1** (fails WCAG AA); `--text-muted` (3.54:1 light / 4.40:1 dark), `--menu-text` (1.92:1 / 2.21:1), and sidebar scrim (3.10:1) fail AA | Darken light accent to `#23747c` (5.3:1); keep `#4fb1ba` for dark mode; raise muted tokens; darken sidebar scrim to `rgba(0,0,0,0.5)` |
| F8 | P1 | A11y / H3,H8 | `_includes/my-head.html:45-78` | Infinite 3s sidebar crossfade lacks `prefers-reduced-motion` and pause/stop controls (WCAG 2.2.2) | Add `@media (prefers-reduced-motion: reduce)` rule + pause toggle or static photo |
| F9 | P1 | Perf / H6,H7,H8 | `publications.md:9-1017` | Synchronous `embed.js` + 204 third-party embeds (52 malformed `data-doi="https://doi.org/..."`) on 1,017-line unsearchable wall | Add `defer`, lazy-load via `IntersectionObserver` (or remove), normalize DOIs, add year jump-bar & filter |
| F10 | P1 | Security / H5 | `publications.md` (97x), `index.md:9`, `_layouts/member.html:70` | 97 insecure `http://hostmicrobe.github.io/pubs/...` links & cross-domain hero vs `CNAME` (`hostmicrobe.org`) | Switch to root-relative `/pubs/...`, `/assets/img/saa1.png`, and `https://scholar.google.com` |
| F11 | P1 | A11y / H4 | `team/index.html:10,24,41,56`, `_layouts/member.html:11,14-20`, `index.md:9`, `_includes/body/menu.html` | 51 team images lack `alt`; `index.md` alt is `"Full-width image"`; `<div>` used instead of `<h1>`/`<h2>`; no skip-to-main link | Add descriptive `alt` text, semantic headings, and a focusable `.sr-only` skip link to `#_main` |
| F12 | P1 | UX / H1,H8 | `index.md:3`, `_includes/body/sidebar.html:2` | `cover: true` hides entire homepage behind full-screen sidebar curtain with no scroll cue | Set `cover: false` so lab overview, research pillars, and highlights appear immediately |
| F13 | P1 | UX/IA / H1,H6 | `_includes/body/nav.html:3-16`, `_sass/hydejack/_sidebar.pre.scss:145-151`, `_config.yml:49-65` | No active nav highlight, no `aria-current="page"`, no Home/About link in sidebar menu | Add `About` (`/`), style `.sidebar-nav-item.active`, add `aria-current="page"`, match collection prefixes |
| F14 | P1 | UX/IA / H2 | `_research/*.md`, `_layouts/projects.html:14-23`, `_site/research/index.html` | Timeless research pillars stamped with bogus `2026` build-year heading | Add `group_by_date: false` or dedicated `research` layout omitting date headers |
| F15 | P1 | Integrity / H5,H9 | `_research/microbiomeDB.md:8`, `_data/authors.yml:17-19`, `team/_posts/2020-01-20-daniel_beiting.md:15`, `_projects/onehealth.md:18` | `www.microbiomedb.org` missing `https://` (-> 404); dead `placehold.it` `srcset`; dead Twitter timeline widget; fixed 853px Vimeo iframe overflows mobile | Fix URL protocol; remove `placehold.it` `srcset`; replace Twitter embed with link; wrap iframe in responsive `aspect-ratio: 16/9` |
| F16 | P1 | Copy / H2 | `index.md:11`, `research.md:6`, `_research/*.md`, `_config.yml:76`, `2020-01-20-daniel_beiting.md:12` | Verbatim homepage/research duplication; typos (`clinicans`, `enviroment`, `the The University`, `involked`, `ewith`, `As as postdoc`); `© 2021`; stale 2020 "recently" preprints & defunct `1CellBio InDrop` | Proofread & refresh core copy; differentiate `research.md` intro; dynamic footer year `{{ site.time | date: '%Y' }}` |
| F17 | P2 | Perf / Integrity | `_config.yml:143`, `_includes/body/analytics.html` | Dead Universal Analytics (`UA-131349832-2`, sunset July 2023) loaded on every page | Remove UA tag or migrate to GA4 / privacy-friendly analytics |
| F18 | P2 | Theming / Security | `publications.md` (415 `style=`, 88 `target="_new"`, 197 without `noopener`) | 415 inline styles bypass CSS/dark mode; non-standard `target="_new"`; missing `rel="noopener noreferrer"` | Move to `_data/publications.yml` + CSS classes + `target="_blank" rel="noopener noreferrer"` |
| F19 | P2 | UX / H3,H6 | `_layouts/project.html:63-77`, `_layouts/member.html` | Dead-end interior pages; HTML-commented `other-projects.html` still compiles; dangling `<hr class="dingbat related" />` | Remove commented Liquid, restore sibling navigation, add "← Back to Team/Research" links |
| F20 | P2 | Responsive / A11y | `_sass/hydejack/_sidebar.pre.scss:145-151`, `_sass/pooleparty/_footnotes.pre.scss:54-55` | Sidebar nav targets ~36px (<44px); footnote links set `outline: none`; no custom `:focus-visible` rings | Increase `.sidebar-nav-item` vertical padding (>=44px) and add high-contrast `:focus-visible` outlines |
| F21 | P2 | UX / H1,H4 | `_config.yml:64-65,167` | External `Protocols and Services` link gives no departure cue (`no_mark_external: true`) | Set `no_mark_external: false` or mark external nav links with icon + `target="_blank" rel="noopener noreferrer"` |
| F22 | P2 | UX / H6,H8 | `team/index.html:49-69` | 43 ungrouped alumni overwhelm current lab roster with inconsistent widths (`260` vs `160`) | Use clean photo-card grid for current members and compact table/collapsible `<details>` list for alumni |
| F23 | P2 | IA / H2,H4 | `press.md:4`, `_projects/Galapagos_2023.md:9,33,41,54,68`, `index.md:11,15` | Press uses `/projects/` URLs; `Galapagos_2023.md` has 4 `<h1>`s, UTM params & duplicated pull-quotes; "One-Health" links to 2015 video | Move press permalink to `/press/:path/`; fix headings/UTMs; point "One-Health" to `/research/` |
| F24 | P2 | UX / H7 | `_includes/body/menu.html:9-20` | No site-wide search (commented DuckDuckGo form points to `site:hydejack.com`) | Add lightweight static search (Pagefind/Lunr) or filterable publications & team directories |
| F25 | P2 | UX / H9 | `404.md`, `_layouts/not-found.html` | Generic 404 page only links Home | Add direct links to Research, Publications, Team, Press, and Protocols |
| F26 | P3 | Integrity | `_includes/head/links.html:6-9`, `_includes/my-head.html:17-22`, `assets/manifest.json` | Duplicate `<link rel="manifest">` and conflicting `apple-touch-icon` (`schleiferi.png` vs `labicon2.png`) | Consolidate icon & manifest declarations in one place |
| F27 | P3 | Integrity / H4 | `index.md:13`, `_data/authors.yml:65-80`, `publications.md:5` | Stray `{:.related-posts.faded}` leaks onto `[One-Health]` link; Lorem Ipsum `author2`; stale `modified: 2014-08-08` | Delete stray Kramdown class, placeholder author, and 2014 timestamp |
| F28 | P3 | Theming / H1,H4 | `_config.yml:214-216`, `_includes/templates/pro/dark-mode.html:2-5` | Wall-clock `dynamic: true` dark mode surprises users; icon-only toggle has no tooltip or `aria-pressed` | Respect `prefers-color-scheme` (`dynamic: false`) and add `title` + `aria-pressed` |

---

## Recommended Actions (Priority Order)

1. **[P0] `/impeccable harden`** — Fix the `jekyll-replace-img` DOM corruption on `/team/`, guard missing alumni images, fix 10 empty `href=""` & 3 404 PDFs, convert 97 `http://hostmicrobe.github.io` links to `/pubs/...`, fix `www.microbiomedb.org` / `placehold.it` / Vimeo overflow, and add missing `alt` text, semantic headings, and skip link.
2. **[P0] `/impeccable optimize`** — Compress/resize the 16.5 MB sidebar carousel, 5.8 MB `saa1.png`, 10.3 MB `leishDuo.jpg`, and 3+ MB team headshots; defer/lazy-load the 204 publication embeds; remove dead Universal Analytics (`UA-131349832-2`).
3. **[P0] `/impeccable distill`** — Remove the 75 leftover Hydejack demo pages (including "Richard Hendricks" `/resume/`) from `_site/` & `sitemap.xml`, and migrate `publications.md` into structured `_data/publications.yml` with year jump-links & search/filter.
4. **[P0] `/impeccable shape`** — Set `cover: false` on `index.md`, add **Join Us / Contact**, unify all 51 team profiles on one `layout: member` in a `team` collection, and fix `/research/` bogus `2026` date headers.
5. **[P1] `/impeccable layout`** — Replace the 17 undefined Bootstrap 3/`blotter`/FA classes with native CSS Grid/Flexbox in `_sass/my-style.scss` and separate current members from a compact alumni list.
6. **[P1] `/impeccable colorize`** — Darken light-mode accent from `2.52:1` to `>=4.5:1`, fix muted/menu tokens in light & dark mode, and darken the sidebar scrim.
7. **[P1] `/impeccable animate`** — Add `prefers-reduced-motion` support and pause/stop controls (or a static sidebar photo) to satisfy WCAG 2.2.2.
8. **[P1] `/impeccable clarify`** — Fix live typos (`clinicans`, `enviroment`, `the The University`, etc.), refresh stale 2020/2021 copy, and differentiate `research.md` from `index.md`.
9. **[P2] `/impeccable adapt`** — Enlarge sidebar nav touch targets to `>=44px`, add active nav state + `aria-current` + `:focus-visible` rings, and mark external nav links.
10. **[P3] `/impeccable polish`** — Deduplicate manifest/touch-icon tags, clean stray Kramdown/Lorem Ipsum remnants, and run a final visual QA pass.

---

## Run Notes

- **Context loader & CLI detector**: `/Users/danielbeiting/.agents/skills/impeccable/scripts/impeccable` was unavailable in the sandbox (`operation not permitted`); both assessments ran deterministically via full static inspection of source files, `_sass/`, assets, and compiled `_site/` HTML/CSS/sitemap.
- **Live browser inspection**: Unavailable in this environment; contrast ratios were calculated mathematically from compiled CSS tokens, and DOM/layout issues were verified directly in `_site/` HTML and compiled CSS.
- **Note on `_site/` freshness**: `_site/` was last built Mar 1, 2026 while `publications.md` was edited May 22, 2026; both source and compiled files were audited.
