# Hysterectomy: A Memoir — author website

Promotional one-page site for Yvonne Rogalski's book. Live at **yvonnerogalski.com**,
served by GitHub Pages from the `main` branch of this repo (see `CNAME`).

## How this project works

Plain static HTML and CSS. **There is no build step, no framework, and no package
manager** — don't add one, and don't run `npm install`. The two files that matter:

- `index.html` — the whole page. Sections, in order: nav, hero (with retailer buy
  links), pull quote, about the book, videos, review CTA, email signup, about the
  author, footer. A small inline `<script>` at the bottom handles the mobile
  hamburger menu and the scroll-reveal animation.
- `styles.css` — all styling. Colors live as CSS variables in `:root` at the top.
  Mobile layout is in the `@media (max-width: 900px)` block near the bottom.

Images sit in the repo root. The email signup is an embedded Kit (ConvertKit)
script, not a form we control.

## Previewing changes

The site is edited on both a Mac and a Windows computer. Serve the folder over HTTP
and open `http://localhost:8000` — don't open `index.html` as a file:

- **Mac:** `python3 -m http.server 8000`
- **Windows:** `py -m http.server 8000`, or `python -m http.server 8000` if `py`
  isn't found. Don't use `python3` on Windows: it often just opens the Microsoft
  Store.

Run it in the background from the Bash tool, then open the page for the user. Leave
it running while they make changes; after each edit, just reload the page. If an
edit doesn't show up, do a hard reload, since the browser may have cached
`styles.css`.

If Python is missing, open `index.html` directly instead so they can keep working.
Tell them the videos will show an error in that preview but are fine on the live
site, and that installing Python from python.org fixes it.

Don't start the server from a preview/launch config: on at least one Mac, macOS
blocks the preview launcher from reading folders under `Documents`, and the server
dies with `PermissionError` before it serves anything. Starting it from Bash works.

**Why HTTP matters:** opening `index.html` as a file (`file://`) previews most of
the page fine, but the YouTube embeds in the videos section fail with "Error 153 —
Video player configuration error." That's YouTube refusing to play when the page
has no real web address. Served over `http://localhost:8000` they work normally.
If someone reports the videos look broken, check how they opened the page before
assuming the markup is wrong.

## Publishing

Changes go live by committing to `main` and pushing. GitHub Pages redeploys
automatically, usually within a minute or two. There is no staging site — a push
is a publish, so preview the change first and say so plainly before pushing.

## Working with the site owner

The person editing this site may not have a coding background. Some things that
follow from that:

- Describe changes in terms of what will look different on the page, not in terms
  of CSS properties or markup.
- Show them the preview before pushing, since a push is live.
- Don't ask them to run terminal commands — do it yourself.
- They may describe a section by what it says rather than its name ("the part
  about the road trip" = the About section). Read the page to find it.
