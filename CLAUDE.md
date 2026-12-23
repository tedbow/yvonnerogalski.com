# Hysterectomy: A Memoir — author website

Promotional one-page site for Yvonne Rogalski's book. Live at **yvonnerogalksi.com**,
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

Serve the folder over HTTP and open `http://localhost:8000` — don't open
`index.html` as a file:

```
python3 -m http.server 8000
```

Python 3 ships with macOS, so there's nothing to install. This command is
pre-approved in `.claude/settings.json`, so it runs without a permission prompt.
Start it from the Bash tool, not from a preview/launch config — on at least one
machine macOS blocks the preview launcher from reading folders under `Documents`,
and `python3 -m http.server` then dies with `PermissionError` before it serves
anything. Starting it from Bash works.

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
