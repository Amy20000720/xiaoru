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
