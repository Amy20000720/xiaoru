# Personal Website Design

## Goal

Build a first version of a personal website inspired by an interactive city portfolio, but adapted into a notebook / journal collage style. The site should be easy to maintain by editing Markdown-like content files, with the homepage acting as a visual navigation map.

## Platform

Use Quarto as the website generator.

Reasons:

- Content can be maintained through `.qmd` files.
- Blog / notes pages can use Quarto listings.
- GitHub Pages deployment is straightforward later.
- The homepage can embed custom HTML while the rest of the site stays simple.

## First Version Scope

The website will include five primary entries:

- About
- Projects
- Blog / Notes
- CV
- Contact

The first version will use a low-fidelity HTML/CSS interactive map. It will not require hand-drawn assets at the start. The map should be designed so the placeholder elements can later be replaced with custom SVG or PNG artwork.

## Homepage Concept

The homepage is a notebook-style collage map. It should feel like an open personal notebook or desk surface, with paper, sticky notes, tape, small labels, subtle texture, and layered cards.

Each entry is represented by a clickable sticker-like object:

- About: photo sticker or small house placeholder
- Projects: workshop or tools placeholder
- Blog / Notes: notebook or book stack placeholder
- CV: folder or resume paper placeholder
- Contact: envelope or coffee note placeholder

The first viewport should show the interactive map directly. It should not be a marketing landing page.

## Interaction

Desktop behavior:

- Each entry is clickable and links to its page.
- Hover raises the sticker slightly, increases shadow, and makes the label clearer.
- Focus states are visible for keyboard navigation.

Mobile behavior:

- The map remains usable on small screens.
- Entries should not overlap in a way that blocks reading or tapping.
- If the full map becomes too dense, the layout can stack into a collage grid while keeping the notebook style.

## File Structure

```text
D:\website
  _quarto.yml
  index.qmd
  custom.scss
  content\
    about.qmd
    projects.qmd
    cv.qmd
    contact.qmd
  blog\
    index.qmd
    first-note.qmd
  img\
    map\
      README.md
```

## Maintainability

Content updates should mostly happen in `.qmd` files:

- `content/about.qmd` for biography and background.
- `content/projects.qmd` for project summaries.
- `blog/` for notes and posts.
- `content/cv.qmd` for resume content.
- `content/contact.qmd` for contact links.

Visual updates should be isolated:

- `custom.scss` controls map layout, colors, typography, responsive behavior, and hover states.
- `img/map/README.md` documents how to replace placeholders with real artwork later.

## Out of Scope

The first version will not include:

- React, Vue, or Next.js.
- Complex animation systems.
- Canvas or WebGL.
- A CMS.
- Authentication.
- A fully hand-drawn final city illustration.

Those can be added later after the site structure and content model are working.

## Success Criteria

- The site can be rendered locally with Quarto.
- The homepage displays a notebook-style interactive map with five working entries.
- Each entry links to a real page.
- The site is usable on desktop and mobile.
- Placeholder map elements are clearly documented for future replacement with custom artwork.
