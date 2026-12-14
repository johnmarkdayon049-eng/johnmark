# John Mark Dayon — BSEMC Portfolio

A one-page personal portfolio for a BSEMC student on the game development track.
Built with hand-written HTML and CSS only — no frameworks and no JavaScript.

**Live site:** `https://<your-username>.github.io` (after publishing)
**Repository:** `https://github.com/<your-username>/<your-username>.github.io`

## Sections

| Section | What it covers |
| --- | --- |
| Home | Name, program, school, tagline, avatar, navigation, project button |
| About | Year level, interests, what I am building, design principles |
| Skills & tools | Skills grouped as comfortable / practising / learning, plus tools |
| Projects | Four project case studies with role, tools, status and links |
| Creative works | Six original pieces with type, tool, year and description |
| Contact | Email and professional profile links |

## Files

```
index.html                  page content and structure
styles.css                  all styling, responsive rules and animation
assets/
  favicon.svg
  profile/avatar.svg
  projects/                 project cover art
  graphics/                 creative works
README.md
```

## Edit these before publishing

1. **School name** — `index.html`, `.hero-role` and the About section.
2. **Email address** — `index.html`, `.contact-mail` (currently a placeholder).
3. **Profile links** — `index.html`, `.contact-links`. Point GitHub, itch.io,
   ArtStation and LinkedIn at your own profiles.
4. **Projects and artwork** — replace the sample projects, the `assets/projects`
   and `assets/graphics` files, and the matching lightbox copy. Update every
   `alt` attribute when you swap an image.
5. **Footer date** — `.footer-legal`.
6. **AI note** — the colophon mentions AI-assisted drafting. Keep it if it
   applies, or remove it if you rewrote everything yourself.

The name, year level and program are already correct for John Mark Dayon,
BSEMC 2nd Year.

## Publish with GitHub Pages

1. Sign in to GitHub and create a **public** repository named
   `<your-username>.github.io`.
2. Upload `index.html`, `styles.css` and the whole `assets` folder. Keep
   `index.html` at the top level of the repository.
3. Open **Settings → Pages**.
4. Under *Build and deployment*, choose **Deploy from a branch**.
5. Select the `main` branch and the `/(root)` folder, then **Save**.
6. Wait for the deployment to finish and open `https://<your-username>.github.io`.

## Implementation notes

- **CSS-only lightbox.** Gallery pieces open full size with `:target` — no
  JavaScript, and the close button and backdrop both return to `#works`.
- **Scroll-driven reveals.** Cards and section headers fade up with
  `animation-timeline: view()`, wrapped in `@supports` so browsers without
  support simply show everything immediately.
- **Sticky case studies.** On wide screens the project image stays in view while
  the details scroll beside it.
- **Accessibility.** Skip link, one `h1`, semantic landmarks, descriptive `alt`
  text, visible focus rings, AA-contrast text, and a reduced-motion mode that
  stops the ticker and all animations.
- **No external images.** Every illustration and cover is an SVG stored in
  `assets/`, so nothing can break and nothing is third-party.
- **Fonts.** Fraunces, Inter and IBM Plex Mono from Google Fonts
  (SIL Open Font License), credited in the footer colophon.

## Before submitting the activity

- Open the published URL on a phone and a desktop.
- Click every navigation link, gallery piece and the "Get in touch" button.
- Confirm there is no horizontal scrolling and no broken image.
- Export a desktop and a mobile screenshot.
- Zip the folder as `dayon-johnmark-portfolio.zip`.
