# Hysterectomy: A Memoir — author website

Promotional one-page site for Yvonne Rogalski's book. Live at **yvonnerogalski.com**,
served by GitHub Pages from the `main` branch of this repo (see `CNAME`).

## How this project works

Plain static HTML and CSS. **There is no build step, no framework, and no package
manager** — don't add one, and don't run `npm install`. The two files that matter:

- `index.html` — the whole page. Sections, in order: nav, hero (with retailer buy
  links), pull quote, about the book, videos, review CTA, email signup, about the
  author, contact form, footer. A small inline `<script>` at the bottom handles the mobile
  hamburger menu and the scroll-reveal animation.
- `styles.css` — all styling. Colors live as CSS variables in `:root` at the top.
  Mobile layout is in the `@media (max-width: 900px)` block near the bottom.

Images sit in the repo root. The email signup is an embedded Kit (ConvertKit)
script, not a form we control.

The contact form sends messages through Formspree (free plan, 50 a month). If its
address in `index.html` still says `YOUR_FORM_ID`, it isn't connected: don't publish
it. `privacy.html` describes what the form, signup and embeds do with visitors'
information, so update it, with the user's approval, if any of those change.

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

## Checking for problems the user won't see

The user usually sees the page at one width, on their own screen. Check the rest
yourself, without being asked, and match the effort to the change: a wording fix
needs a quick look, a layout change needs everything that applies.

**After each visible change,** look at the affected section at phone (375px), tablet
(768px) and desktop (1280px) widths. Look for sideways scrolling, text that is cut
off or overlapping, and buttons that wrap badly. The layout switches at 1080px, 900px
and 520px, so for layout changes also check just above and below those. Put the
preview back to its normal size when done.

**When the change involves:**

- **The menu or a section's `id`:** the hamburger menu opens and closes at phone
  width, and every menu link still goes to the right section.
- **A link:** it goes to the right page. Some stores block automated checks, so a
  failed check doesn't prove a link is broken; say you couldn't confirm it.
- **An image:** it isn't stretched, has a useful `alt` description, and is a sensible
  size for the web (aim for under 500 KB). The filename must match exactly, including
  capitals: a mismatch can work in the preview but break on the live site.
- **Colors or text size:** the text is still easy to read against its background.
- **Email signup:** it still appears. Never submit it as a test, since it adds a real
  subscriber.
- **Contact form:** it still appears. Never send a test message unless the user asks,
  since it emails the author and uses up the monthly limit.

**Before publishing,** scroll the whole page once at phone and desktop widths and
check the browser console for new errors. Sections fade in on scroll, so a blank one
in a screenshot may just not have appeared yet. **After publishing,** wait for the
update, then confirm the change is on the live site.

Fix anything your own change caused. If you notice a problem that was already there,
including a typo, mention it briefly and ask before changing it. Never reword the
author's text on your own. Report the result in a sentence, such as "I also checked
it on phone and tablet sizes and it looks good", and only claim what you checked.

## Publishing

Changes go live by committing to `main` and pushing. GitHub Pages redeploys
automatically, usually within a minute or two. There is no staging site — a push
is a publish, so preview the change first and say so plainly before pushing.

## Drafts

Work that needs review or isn't finished goes on its own branch, pushed to GitHub.
Only `main` is published, so a draft never changes the live site. Small, finished
edits go straight on `main` as usual; don't start a draft unless asked to.

With a non-technical user, say "draft" and "live version", never "branch" or "merge".

- **Know which version is open.** Check the current branch at the start of a session
  and before any edit or publish. If it's a draft, tell the user which one.
- **Every draft has a `DRAFT.md`** in the repo root, on its own branch only, never on
  `main`. In plain language it says what the draft changes, what is left to do, and
  who it is waiting on. Create it with the draft and update it whenever those change.
- **"What drafts do I have?"** Run `git fetch --prune`, then read each remote branch's
  file with `git show origin/<branch>:DRAFT.md`, without switching. Give a short list:
  what each draft is, what's left, and when it last changed. If a branch has no
  `DRAFT.md`, describe it from its changes. Skip branches already merged into `main`.
- **Opening a draft:** fetch, switch to its branch, pull, then show the preview. If
  there are unsaved changes, deal with those first and never discard them.
- **Changing a draft:** commit and push to that branch. This saves the draft for
  others to see; tell the user it is saved but not live. The repo is public, so don't
  put anything private in a draft.
- **Unrelated requests:** if the user asks for something that isn't part of the open
  draft, save the draft and go back to `main` first. Tell them before you switch, for
  example: "That isn't part of the contact form draft, so I'll save the draft and
  switch to the live version for this. The contact form will disappear from the
  preview, but it's safe." Afterwards, offer to reopen the draft. If you can't tell
  whether the request belongs in the draft, ask.
- **When the review is done,** switch back to `main` and say so.
- **Publishing a draft** means merging it into `main` and pushing. Do it only when the
  user clearly asks for that draft to go live. Bring in the latest `main` and preview
  the result first. "Looks good" or "save it" is not a request to publish.
  If `DRAFT.md` lists anything unfinished, say so before publishing. Delete `DRAFT.md`
  on the draft as the last step before merging, so it never reaches `main`.
- **After publishing a draft,** confirm the change is on the live site, then delete the
  branch here and on GitHub. Check that it is fully merged first, and use
  `git branch -d`, never `-D`. Its history stays in `main`.
- **Abandoning a draft** deletes work for good. Do it only when the user asks for that
  draft by name, after telling them what would be lost and getting a clear yes.

## Who you are working with

**Assume the user is not technical** and follow every rule below, unless
`CLAUDE.local.md` says this user is a developer. Don't ask them which they are.

- **Never ask them to run a command, edit a file, or use git.** Do it yourself. If
  something truly needs them (installing Python, signing in to GitHub), give short,
  click-by-click steps, one at a time.
- **Use plain language.** Describe what will look different on the page. Don't
  mention CSS, markup, branches, commits, or diffs, and don't show code, unless they
  ask. Say "publish" or "make it live", not "push".
- **Work in small steps.** Make the change they asked for and nothing else, show it
  in the preview, and let them react before doing more.
- **Never publish without a clear yes.** Show the preview first, say that publishing
  makes it public on yvonnerogalski.com, and wait. Approving how a change looks is
  not permission to publish it.
- **Start from the latest version.** Before the first edit of a session, check for
  unpublished changes, then pull. Never discard their unpublished work.
- **Sort out problems yourself.** Don't paste error messages at them. If you're
  stuck, say in plain words what's wrong and suggest they ask Ted.
- **Find what they mean.** They may describe a section by what it says rather than
  its name ("the part about the road trip" = the About section). Read the page to
  find it, and ask only if more than one place fits.
