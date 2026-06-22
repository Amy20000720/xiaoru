# Personal Website Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Build a Quarto personal website with a low-fidelity notebook-collage interactive homepage linking to About, Projects, Blog / Notes, CV, and Contact pages.

**Architecture:** Quarto owns the site shell, navigation, rendering, and blog listing. `index.qmd` contains the homepage map markup, `custom.scss` contains all visual styling and responsive behavior, and content pages live as simple `.qmd` files that can be edited like notes.

**Tech Stack:** Quarto website, QMD / Markdown, SCSS, HTML links, GitHub Pages-compatible static output.

---

## File Structure

- Create `D:\website\_quarto.yml`: Quarto website configuration, navigation, theme, metadata, and footer.
- Create `D:\website\index.qmd`: homepage with notebook-collage map and five clickable entries.
- Create `D:\website\custom.scss`: site theme, typography, layout, homepage map, cards, and responsive behavior.
- Create `D:\website\content\about.qmd`: editable About page.
- Create `D:\website\content\projects.qmd`: editable Projects page.
- Create `D:\website\content\cv.qmd`: editable CV page.
- Create `D:\website\content\contact.qmd`: editable Contact page.
- Create `D:\website\blog\index.qmd`: Blog / Notes listing page.
- Create `D:\website\blog\first-note.qmd`: starter note so the listing has content.
- Create `D:\website\img\map\README.md`: instructions for replacing CSS placeholders with hand-drawn assets later.
- Verify with `quarto render` if Quarto is installed; otherwise document that local verification is blocked.

## Task 1: Quarto Site Shell

**Files:**
- Create: `D:\website\_quarto.yml`

- [ ] **Step 1: Create Quarto configuration**

Write `D:\website\_quarto.yml`:

```yaml
project:
  type: website

website:
  title: "Personal Notebook"
  site-url: "https://example.com"
  navbar:
    title: "Personal Notebook"
    left:
      - text: "About"
        href: content/about.qmd
      - text: "Projects"
        href: content/projects.qmd
      - text: "Blog / Notes"
        href: blog/index.qmd
      - text: "CV"
        href: content/cv.qmd
      - text: "Contact"
        href: content/contact.qmd
  page-footer:
    left: "Built with Quarto"
    right: "Notebook collage personal website"

format:
  html:
    theme: custom.scss
    toc: true
    toc-depth: 2
    smooth-scroll: true
    link-external-newwindow: true
    metadata:
      description: "A personal website with an interactive notebook map."

editor: source
```

- [ ] **Step 2: Verify Quarto recognizes the project**

Run:

```powershell
quarto check
```

Expected: Quarto prints installed version and checks. If `quarto` is not recognized, skip rendering until Quarto is installed and continue creating files.

- [ ] **Step 3: Commit shell configuration if git exists**

Run:

```powershell
if (Test-Path .git) {
  git add _quarto.yml
  git commit -m "chore: add quarto site shell"
}
```

Expected: If `.git` exists, a commit is created. If not, the command does nothing.

## Task 2: Content Pages and Blog Listing

**Files:**
- Create: `D:\website\content\about.qmd`
- Create: `D:\website\content\projects.qmd`
- Create: `D:\website\content\cv.qmd`
- Create: `D:\website\content\contact.qmd`
- Create: `D:\website\blog\index.qmd`
- Create: `D:\website\blog\first-note.qmd`

- [ ] **Step 1: Create content directories**

Run:

```powershell
New-Item -ItemType Directory -Force -Path content, blog | Out-Null
```

Expected: `content` and `blog` directories exist.

- [ ] **Step 2: Create About page**

Write `D:\website\content\about.qmd`:

```markdown
---
title: "About"
---

## Hello

This page is the place for a short biography, current focus, background, and the themes that connect your work.

## What I Care About

- Learning in public
- Building useful projects
- Keeping notes that compound over time
```

- [ ] **Step 3: Create Projects page**

Write `D:\website\content\projects.qmd`:

```markdown
---
title: "Projects"
---

## Selected Projects

::: {.project-list}
::: {.project-card}
### Project One

A short description of a project, why it matters, and what you built.
:::

::: {.project-card}
### Project Two

Another project summary. Replace these cards with your real work over time.
:::
:::
```

- [ ] **Step 4: Create CV page**

Write `D:\website\content\cv.qmd`:

```markdown
---
title: "CV"
---

## Profile

A concise professional summary goes here.

## Experience

- Role, Organization, Year - brief impact statement.

## Education

- Degree or program, Institution, Year.

## Skills

- Writing
- Research
- Design
- Coding
```

- [ ] **Step 5: Create Contact page**

Write `D:\website\content\contact.qmd`:

```markdown
---
title: "Contact"
---

## Get in Touch

Replace these placeholders with your preferred contact links.

- Email: `you@example.com`
- GitHub: `https://github.com/your-name`
- LinkedIn: `https://linkedin.com/in/your-name`
```

- [ ] **Step 6: Create Blog / Notes listing page**

Write `D:\website\blog\index.qmd`:

```markdown
---
title: "Blog / Notes"
listing:
  contents: "*.qmd"
  sort: "date desc"
  type: default
  categories: true
  feed: true
---

Notes, essays, project logs, and things worth keeping.
```

- [ ] **Step 7: Create starter note**

Write `D:\website\blog\first-note.qmd`:

```markdown
---
title: "First Note"
date: 2026-06-18
categories: [notes]
---

This is a starter note. Replace it with a real first post when the site is ready.
```

- [ ] **Step 8: Commit content pages if git exists**

Run:

```powershell
if (Test-Path .git) {
  git add content blog
  git commit -m "feat: add initial content pages"
}
```

Expected: If `.git` exists, a commit is created. If not, the command does nothing.

## Task 3: Interactive Notebook Map

**Files:**
- Create: `D:\website\index.qmd`
- Create: `D:\website\custom.scss`

- [ ] **Step 1: Create homepage map markup**

Write `D:\website\index.qmd`:

```markdown
---
title: ""
toc: false
page-layout: full
---

```{=html}
<section class="notebook-hero" aria-labelledby="site-title">
  <div class="notebook-copy">
    <p class="eyebrow">Personal notebook</p>
    <h1 id="site-title">A small map of my work, notes, and projects.</h1>
    <p class="intro">Choose a sticker on the notebook map to explore a section of the site.</p>
  </div>

  <nav class="notebook-map" aria-label="Main site sections">
    <div class="paper-sheet sheet-left" aria-hidden="true"></div>
    <div class="paper-sheet sheet-right" aria-hidden="true"></div>
    <div class="tape tape-one" aria-hidden="true"></div>
    <div class="tape tape-two" aria-hidden="true"></div>
    <div class="doodle-line line-one" aria-hidden="true"></div>
    <div class="doodle-line line-two" aria-hidden="true"></div>

    <a class="map-sticker sticker-about" href="content/about.html" aria-label="Open About page">
      <span class="pin"></span>
      <span class="sticker-icon">About</span>
      <strong>About</strong>
      <small>Who I am</small>
    </a>

    <a class="map-sticker sticker-projects" href="content/projects.html" aria-label="Open Projects page">
      <span class="pin"></span>
      <span class="sticker-icon">Build</span>
      <strong>Projects</strong>
      <small>Things I make</small>
    </a>

    <a class="map-sticker sticker-blog" href="blog/index.html" aria-label="Open Blog and Notes page">
      <span class="pin"></span>
      <span class="sticker-icon">Notes</span>
      <strong>Blog / Notes</strong>
      <small>Writing and logs</small>
    </a>

    <a class="map-sticker sticker-cv" href="content/cv.html" aria-label="Open CV page">
      <span class="pin"></span>
      <span class="sticker-icon">CV</span>
      <strong>CV</strong>
      <small>Experience</small>
    </a>

    <a class="map-sticker sticker-contact" href="content/contact.html" aria-label="Open Contact page">
      <span class="pin"></span>
      <span class="sticker-icon">Mail</span>
      <strong>Contact</strong>
      <small>Say hello</small>
    </a>
  </nav>
</section>
```
```

- [ ] **Step 2: Create SCSS theme and map styling**

Write `D:\website\custom.scss`:

```scss
/*-- scss:defaults --*/
$ink: #2f2a24;
$paper: #fbf1dc;
$paper-deep: #efe0be;
$graph: #cad7c4;
$sage: #8ca982;
$clay: #bd7356;
$blue: #6f95a8;
$mustard: #d6aa45;
$rose: #d9a1a0;
$shadow: rgba(47, 42, 36, 0.18);

$body-bg: #f6ead2;
$body-color: $ink;
$primary: $clay;
$secondary: $sage;

/*-- scss:rules --*/
@import url("https://fonts.googleapis.com/css2?family=Fraunces:opsz,wght@9..144,600;9..144,700&family=Inter:wght@400;500;650;750&display=swap");

body {
  font-family: "Inter", system-ui, sans-serif;
  color: $ink;
  background:
    radial-gradient(circle at 12% 12%, rgba(255, 255, 255, 0.55), transparent 28%),
    linear-gradient(135deg, #f8eed8 0%, #ead9b8 100%);
}

h1, h2, h3 {
  font-family: "Fraunces", Georgia, serif;
  letter-spacing: 0;
}

a {
  color: darken($clay, 12%);
  text-decoration-thickness: 2px;
  text-underline-offset: 3px;
}

.navbar {
  background: rgba(251, 241, 220, 0.92);
  border-bottom: 1px solid rgba(47, 42, 36, 0.15);
  backdrop-filter: blur(12px);
}

.navbar-title,
.nav-link {
  color: $ink;
  font-weight: 700;
}

.notebook-hero {
  min-height: calc(100vh - 72px);
  display: grid;
  grid-template-columns: minmax(260px, 0.8fr) minmax(520px, 1.4fr);
  gap: clamp(24px, 4vw, 64px);
  align-items: center;
  padding: clamp(24px, 5vw, 72px);
}

.notebook-copy {
  max-width: 540px;
}

.eyebrow {
  text-transform: uppercase;
  letter-spacing: 0.14em;
  font-size: 0.78rem;
  font-weight: 750;
  color: darken($sage, 22%);
}

.notebook-copy h1 {
  font-size: clamp(2.35rem, 5vw, 5rem);
  line-height: 0.98;
  margin: 0 0 20px;
}

.intro {
  max-width: 34rem;
  font-size: clamp(1rem, 1.6vw, 1.2rem);
  line-height: 1.7;
}

.notebook-map {
  position: relative;
  min-height: 620px;
  border-radius: 18px;
  background:
    linear-gradient(rgba(111, 149, 168, 0.16) 1px, transparent 1px),
    linear-gradient(90deg, rgba(111, 149, 168, 0.16) 1px, transparent 1px),
    $paper;
  background-size: 34px 34px;
  box-shadow: 0 24px 70px $shadow, inset 0 0 0 1px rgba(47, 42, 36, 0.08);
  overflow: hidden;
  isolation: isolate;
}

.notebook-map::before {
  content: "";
  position: absolute;
  inset: 24px;
  border: 2px dashed rgba(47, 42, 36, 0.16);
  border-radius: 14px;
  pointer-events: none;
}

.paper-sheet,
.tape,
.doodle-line {
  position: absolute;
  pointer-events: none;
}

.paper-sheet {
  background: rgba(255, 252, 243, 0.8);
  box-shadow: 0 16px 28px rgba(47, 42, 36, 0.12);
}

.sheet-left {
  width: 32%;
  height: 42%;
  left: 8%;
  top: 12%;
  transform: rotate(-6deg);
}

.sheet-right {
  width: 36%;
  height: 36%;
  right: 9%;
  bottom: 12%;
  transform: rotate(5deg);
}

.tape {
  width: 98px;
  height: 30px;
  background: rgba(214, 170, 69, 0.42);
  border: 1px solid rgba(47, 42, 36, 0.08);
}

.tape-one {
  left: 19%;
  top: 9%;
  transform: rotate(-13deg);
}

.tape-two {
  right: 17%;
  bottom: 39%;
  transform: rotate(10deg);
}

.doodle-line {
  height: 3px;
  border-radius: 999px;
  background: rgba(47, 42, 36, 0.24);
}

.line-one {
  width: 24%;
  left: 38%;
  top: 31%;
  transform: rotate(18deg);
}

.line-two {
  width: 18%;
  left: 34%;
  bottom: 26%;
  transform: rotate(-18deg);
}

.map-sticker {
  position: absolute;
  z-index: 2;
  display: grid;
  gap: 6px;
  width: clamp(132px, 16vw, 190px);
  min-height: 136px;
  padding: 18px;
  color: $ink;
  text-decoration: none;
  background: #fff8e9;
  border: 2px solid rgba(47, 42, 36, 0.16);
  border-radius: 10px;
  box-shadow: 0 12px 22px rgba(47, 42, 36, 0.16);
  transform: rotate(var(--tilt));
  transition: transform 180ms ease, box-shadow 180ms ease, border-color 180ms ease;
}

.map-sticker:hover,
.map-sticker:focus-visible {
  transform: rotate(0deg) translateY(-8px);
  box-shadow: 0 22px 34px rgba(47, 42, 36, 0.22);
  border-color: rgba(47, 42, 36, 0.34);
  outline: none;
}

.map-sticker strong {
  font-family: "Fraunces", Georgia, serif;
  font-size: 1.35rem;
}

.map-sticker small {
  color: rgba(47, 42, 36, 0.72);
  font-weight: 650;
}

.sticker-icon {
  display: inline-grid;
  place-items: center;
  min-height: 46px;
  padding: 8px 10px;
  border-radius: 8px;
  background: var(--accent);
  color: #fffaf0;
  font-weight: 800;
  width: fit-content;
}

.pin {
  position: absolute;
  top: 9px;
  right: 12px;
  width: 13px;
  height: 13px;
  border-radius: 50%;
  background: $clay;
  box-shadow: 0 2px 0 rgba(47, 42, 36, 0.22);
}

.sticker-about {
  --accent: #{$rose};
  --tilt: -5deg;
  left: 10%;
  top: 24%;
}

.sticker-projects {
  --accent: #{$clay};
  --tilt: 4deg;
  left: 39%;
  top: 13%;
}

.sticker-blog {
  --accent: #{$blue};
  --tilt: -3deg;
  right: 10%;
  top: 27%;
}

.sticker-cv {
  --accent: #{$mustard};
  --tilt: 5deg;
  left: 26%;
  bottom: 13%;
}

.sticker-contact {
  --accent: #{$sage};
  --tilt: -4deg;
  right: 22%;
  bottom: 12%;
}

.project-list {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(240px, 1fr));
  gap: 18px;
}

.project-card {
  padding: 20px;
  border: 1px solid rgba(47, 42, 36, 0.14);
  border-radius: 10px;
  background: rgba(255, 248, 233, 0.76);
  box-shadow: 0 12px 24px rgba(47, 42, 36, 0.08);
}

@media (max-width: 900px) {
  .notebook-hero {
    grid-template-columns: 1fr;
    padding: 24px;
  }

  .notebook-map {
    min-height: 760px;
  }
}

@media (max-width: 640px) {
  .notebook-hero {
    padding: 18px;
  }

  .notebook-map {
    display: grid;
    gap: 14px;
    min-height: 0;
    padding: 34px 18px;
  }

  .notebook-map::before,
  .paper-sheet,
  .tape,
  .doodle-line {
    display: none;
  }

  .map-sticker {
    position: relative;
    inset: auto;
    width: auto;
    min-height: 118px;
    transform: rotate(var(--tilt));
  }
}
```

- [ ] **Step 3: Render the site**

Run:

```powershell
quarto render
```

Expected: Quarto renders HTML files without errors. If Quarto is not installed, expected output is a command-not-found error; record that verification is blocked by missing Quarto.

- [ ] **Step 4: Commit homepage and theme if git exists**

Run:

```powershell
if (Test-Path .git) {
  git add index.qmd custom.scss
  git commit -m "feat: add interactive notebook homepage"
}
```

Expected: If `.git` exists, a commit is created. If not, the command does nothing.

## Task 4: Replacement Guide and Final Verification

**Files:**
- Create: `D:\website\img\map\README.md`

- [ ] **Step 1: Create map asset directory**

Run:

```powershell
New-Item -ItemType Directory -Force -Path img\map | Out-Null
```

Expected: `img\map` exists.

- [ ] **Step 2: Write replacement guide**

Write `D:\website\img\map\README.md`:

```markdown
# Map Asset Replacement Guide

The first version of the homepage uses CSS-only sticker placeholders. You can replace them later with hand-drawn SVG or PNG artwork.

Recommended files:

- `about.svg`
- `projects.svg`
- `blog.svg`
- `cv.svg`
- `contact.svg`
- `background.svg` or `background.png`

Suggested workflow:

1. Draw the full notebook / desk background in Figma, Illustrator, Inkscape, Procreate, or another drawing tool.
2. Export the background as `img/map/background.svg` or `img/map/background.png`.
3. Export each clickable sticker as its own transparent SVG or PNG.
4. In `index.qmd`, replace each `.sticker-icon` text span with an image:

```html
<img src="img/map/about.svg" alt="" class="sticker-art">
```

5. In `custom.scss`, add:

```scss
.sticker-art {
  width: 100%;
  max-height: 74px;
  object-fit: contain;
}
```

6. Adjust the sticker positions in `custom.scss` by changing `left`, `right`, `top`, and `bottom` values for `.sticker-about`, `.sticker-projects`, `.sticker-blog`, `.sticker-cv`, and `.sticker-contact`.
```

- [ ] **Step 3: Verify expected files exist**

Run:

```powershell
$required = @(
  "_quarto.yml",
  "index.qmd",
  "custom.scss",
  "content\about.qmd",
  "content\projects.qmd",
  "content\cv.qmd",
  "content\contact.qmd",
  "blog\index.qmd",
  "blog\first-note.qmd",
  "img\map\README.md"
)
$missing = $required | Where-Object { -not (Test-Path $_) }
if ($missing) {
  Write-Error ("Missing files: " + ($missing -join ", "))
  exit 1
}
"All required files exist."
```

Expected: `All required files exist.`

- [ ] **Step 4: Verify rendered links if Quarto is available**

Run:

```powershell
if (Get-Command quarto -ErrorAction SilentlyContinue) {
  quarto render
  $rendered = @(
    "_site\index.html",
    "_site\content\about.html",
    "_site\content\projects.html",
    "_site\content\cv.html",
    "_site\content\contact.html",
    "_site\blog\index.html"
  )
  $missingRendered = $rendered | Where-Object { -not (Test-Path $_) }
  if ($missingRendered) {
    Write-Error ("Missing rendered files: " + ($missingRendered -join ", "))
    exit 1
  }
  "Rendered files exist."
} else {
  "Quarto is not installed; render verification skipped."
}
```

Expected: Either `Rendered files exist.` or `Quarto is not installed; render verification skipped.`

- [ ] **Step 5: Commit docs and verification if git exists**

Run:

```powershell
if (Test-Path .git) {
  git add img/map/README.md
  git commit -m "docs: explain map asset replacement"
}
```

Expected: If `.git` exists, a commit is created. If not, the command does nothing.
