# CLAUDE.md — gawtamcr.github.io

Jekyll homepage (academicpages / Minimal Mistakes theme) for **Gawtam Chithra Ramesh**, robotics engineer in Stockholm. MSc KTH 2026, thesis at ABB Robotics.

---

## Key Files

| File | Purpose |
|------|---------|
| `_pages/about.md` | **All visible content.** Every homepage section lives here, as raw HTML blocks inside Markdown |
| `_sass/_home.scss` | Styles for the homepage components (the `h-` classes below). Imported at the end of `assets/css/main.scss` |
| `_config.yml` | Site metadata and the sidebar (name, bio, description, location, links, CV URL, avatar) |
| `_data/navigation.yml` | Top nav links. The masthead also has its own "Homepage" link to `#about-me` |
| `_includes/head/custom.html` | Favicons, academicons and the early theme script. MathJax was removed (Dec 2026), as no page uses math |
| `_sass/_dark.scss` | Dark theme and the theme switch button. Imported after `home` in `assets/css/main.scss` |
| `images/` | Profile photo, favicons, `proj-*.svg` card illustrations, CV PDF |

---

## Content rules

- Builder-first order (Dec 2026, for the Antler application).
- Prose follows Gawtam's style: short sentences, no colons, semicolons or dashes. Titles may use "·". En dashes only in date ranges.
- **localE is kept off the site entirely.**
- Never give the RAISE hackathon a month. Never cite thesis numbers.
- The Fixathon gets no placing and no "not announced".
- The AI Apprentice and WattWitness live demos are down, so link only their code.
- Facts come from `../../cv/CLAUDE.md` §5 and `../../cv/memory/master-profile.md`.
- Each hackathon appears in at most About (one line), Building (card), News and Honors. Keep the wording short in each.

---

## `about.md` structure

Keep every `<span class='anchor' id='...'>` under its heading. `_sass/_page.scss` has an `#about-me` margin hack and the nav links target these ids (`about-me`, `building`, `projects`, `work-experiences`, `news`, `publications`, `honors-and-awards`, `skills`, `services`, `educations`).

1. **About Me**: a `.h-lead` paragraph, then three short paragraphs. Close with "Right now I am looking for people to build with." and the Calendly link, then the `.h-chips` highlight strip.
2. **Building**: `.h-sub` labels split it into three groups.
   - **Hackathons · 2026**: `.h-grid` of cards, best result first. The winning card adds `.h-card--top`.
   - **Engineering and research**: Systemantics, Avishkar and the STL thesis.
   - **Smaller projects**: an `.h-list` of course and research projects, one line each with a Code button.
3. **Experience**: an `.h-tl` timeline, newest first, with one outcome line and at most 3 tags per role. The TA role lives in Services and the dual degree project in Education.
4. **News**: an `.h-tl` with the latest 5 items. Dot colors are `--build` (green) for builds and `--award` (amber) for awards; the default is blue.
5. **Publications**: an `.h-list` with the year in the lead column, title, authors (his name bold), venue and buttons.
6. **Honors and Awards**: an `.h-list` of `.h-row--icon` rows. Hackathons go first, then Best Paper, YRF, Zeleros and exams.
7. **Skills**: an `.h-skills` grid of `.h-skill` groups.
8. **Services and Responsibilities**: an `.h-list` with year leads.
9. **Education**: an `.h-list` with two rows.

---

## Component patterns (`_sass/_home.scss`)

All styling is in classes; avoid inline `style=""` (it can't respond to phone widths). Don't indent raw HTML by 4 spaces, or kramdown turns it into a code block.

### Card (`.h-grid` becomes one column under 768px)
```html
<div class="h-grid">
<div class="h-card">
<div class="h-card__icon">🔋</div>   <!-- or <img src="./images/proj-x.svg" alt=""> -->
<div class="h-card__body">
<div class="h-place">🥉 3rd place</div>   <!-- optional result pill -->
<div class="h-card__title">TITLE</div>
<div class="h-card__meta">Event · City · Mon YYYY</div>
<div class="h-card__text">One or two sentences.</div>
<div class="h-tags"><span class="h-tag">TAG</span></div>
<a class="h-btn" href="URL" target="_blank">Code</a>
</div>
</div>
</div>
```

### List row (publications, honors, services, education, small projects)
```html
<div class="h-list">
<div class="h-row"><div class="h-row__lead">2025</div><div class="h-row__body"><span class="h-row__title">TITLE</span> text <a class="h-btn" href="URL">Code</a></div></div>
<div class="h-row h-row--icon"><div class="h-row__icon">🏆</div><div class="h-row__body">...</div></div>
</div>
```
On phones, lead rows stack the year above the text, and icon rows stay side by side.

### Media card (full width, portrait demo video instead of the icon)
```html
<div class="h-card h-card--media">
<video class="h-card__video" src="./images/x.mp4" poster="./images/x-poster.jpg" autoplay muted loop playsinline preload="metadata" aria-label="..."></video>
<div class="h-card__body">...</div>
</div>
```
The video tile is sized for 9:16 video (150×267). It spans both grid columns (`span 2`, not `1 / -1`, which old Sass may divide) and stacks above the text on phones. A script in `_includes/scripts.html` pauses autoplay videos and shows controls for visitors who prefer reduced motion. The ERH card uses `images/erh-chess.mp4` and its poster, copied from the teammate's page niru-5.github.io. `.h-row__sub` is grey secondary text.

### Timeline (experience, news)
```html
<div class="h-tl">
<div class="h-tl__item h-tl__item--award">   <!-- --award amber, --build green, none blue -->
<div class="h-tl__head"><span class="h-tl__date">MM/YYYY – MM/YYYY</span><b>ROLE</b> · <span class="h-tl__org">ORG, CITY</span></div>
<div class="h-tl__text">One outcome sentence.</div>
<div class="h-tags">...</div>
</div>
</div>
```

The other classes are `.h-lead`, `.h-chips`/`.h-chip`, `.h-sub` and `.h-skills`/`.h-skill`/`.h-skill__name`. Links styled as buttons need `a.h-btn`, which overrides the theme's `.page__content a` underline.

---

## Dark theme

- **Default.** A script at the top of `_includes/head/custom.html` sets `html[data-theme]` before the first paint. It uses the saved choice in `localStorage.theme`, otherwise the system setting.
- **Switch.** The `#theme-toggle` button (moon and sun icons) sits in `_includes/masthead.html`, outside `#site-nav` so the greedy nav script never moves it. Its click handler is in `_includes/scripts.html`. It flips the theme, saves it, updates `aria-pressed` and the `meta-theme-color` tag, and follows system changes until the visitor picks a theme.
- **Styles.** Dark rules in `_dark.scss` are plain overrides under `html[data-theme="dark"]` (no CSS variables, to stay safe with the GitHub Pages Sass). A new `h-` class with a color needs a matching dark rule there.
- **Icon tiles.** These stay a soft light tone in dark mode, because emoji like ♟️ are drawn for light backgrounds.

---

## Images

| File | Used for |
|------|---------|
| `images/profile.png` | Sidebar avatar |
| `images/proj-systemantics.svg`, `proj-stl-flow.svg` | Card icons in Building |
| `images/proj-semantic-map.svg`, `proj-vlm-dom.svg`, `proj-mapf.svg`, `proj-pacman.svg` | Former course cards, currently unused |
| `images/favicon-*.png` | Favicons |
| `images/Gawtam_CV.pdf` | Sidebar CV link (April 2026 version; a founder-oriented CV is planned) |

---

## Checking changes

- Local build fails because the system Ruby 2.6 lacks bundler 2.2.19.
- To preview without a build:
  1. Take the live page HTML and `assets/css/main.css`, and append `_sass/_home.scss`.
  2. Swap in the converted `about.md` body.
  3. Screenshot with headless Chrome. Use `--virtual-time-budget=15000`, or the fade-in leaves the page blank.
- Headless Chrome will not go below 500px wide. To test a phone, put the page in a 390px iframe. Shift a tall iframe with `top:-Ypx` rather than scrolling to an anchor, because anchor scrolling leaves paint glitches in the screenshot.

---

## Deploy

All changes are file edits only. Push to `main` on GitHub and Pages builds automatically.
Remote: `https://github.com/gawtamcr/gawtamcr.github.io.git` (HTTPS).
