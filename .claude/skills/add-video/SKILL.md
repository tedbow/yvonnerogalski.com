---
name: add-video
description: Add a YouTube video to the "Readings from the book" section of the website. Use when the user wants to add, post, embed or put up a new video, reading, interview or talk on the site, or pastes a YouTube link and wants it on the page. Also covers replacing, reordering or removing a video.
---

# Add a video to the site

Follow the rules in `CLAUDE.md` for talking to the user, checking the page and
publishing. This skill covers only what is specific to videos.

## 1. Get the video

You need a YouTube link. If the user didn't give one, ask for it. If they have a
video file rather than a link, it has to be uploaded to YouTube first, which they do
themselves.

The video ID is the 11 characters after `watch?v=`, `youtu.be/`, `/shorts/`, `/live/`
or `/embed/`. Drop anything after it, such as `&t=30s` or `?si=...`.

## 2. Look it up

Fetch this address with the ID filled in:

`https://www.youtube.com/oembed?url=https%3A//www.youtube.com/watch%3Fv%3DVIDEO_ID&format=json`

- **It returns a title:** check that it's the video the user meant.
- **It returns an error:** the link may be mistyped, or the video may be private or
  have embedding turned off. Ask the user to check that the link is right, that the
  video is Public or Unlisted, and that "Allow embedding" is on in YouTube Studio.
  Don't add the video until this works.

If the ID is already in `index.html`, tell the user the video is already on the page.

## 3. Add it

In `index.html`, find `<div class="videos-grid">` and add this as the last item inside
it, unless the user wants it somewhere else:

```html
      <figure class="video-card reveal">
        <div class="video-frame">
          <iframe
            src="https://www.youtube-nocookie.com/embed/VIDEO_ID"
            title="VIDEO TITLE"
            loading="lazy"
            allow="accelerometer; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
            referrerpolicy="strict-origin-when-cross-origin"
            allowfullscreen></iframe>
        </div>
        <figcaption class="video-title">VIDEO TITLE</figcaption>
      </figure>
```

- Use the YouTube title in both places, unless the user gives different wording. Write
  `&` as `&amp;` and `"` as `&quot;`. If the title would look odd on the page, such as
  "43 Caged Content", suggest a clearer one and let the user choose.
- Keep `youtube-nocookie.com` and the `referrerpolicy` line. Without the
  `referrerpolicy` line, the video can fail with "Error 153".
- No styling changes are needed.

The section heading says "Readings from the book". If the video isn't a reading, point
that out and ask whether to change the heading. Don't change it on your own.

## 4. Check it

Preview over `http://localhost:8000`, never by opening the file directly, because
videos don't play that way.

- The new video shows its picture and title, and starts when you press play. In the
  built-in browser, reset the preview to its normal size before pressing play: clicks
  on a video can miss while a phone or desktop size is being simulated.
- The other videos are still there.
- At desktop width videos sit two to a row, and on phones they stack. With an odd
  number, the last one sits alone on the left. That's expected, but tell the user, and
  offer to center it if they don't like it.

Show the user the preview and wait for a clear yes before publishing.

## Replacing, reordering or removing

Each video is one `<figure class="video-card reveal">` block. Change, move or remove
the whole block. Before removing one, confirm which video by its title. This only takes
it off the site; it stays on YouTube.
