---
name: drafts
description: Work with drafts, which are unpublished versions of the website kept separate from the live site. Use when the user asks what drafts they have, wants to see, open, review, change, save, finish, publish or throw away a draft, wants to try something without it going live, or wants someone else to look at a change first. Also use when a draft is already open and the user asks for something unrelated to it.
---

# Working with drafts

A draft is a branch pushed to GitHub. Only `main` is published, so a draft never
changes the live site. The rules in `CLAUDE.md` for drafts, checking the page and
talking to the user still apply.

With a non-technical user, say "draft" and "live version", never "branch" or "merge".

## DRAFT.md

Every draft has a `DRAFT.md` in the repo root, on its own branch only, never on `main`.
In plain language it says:

- what the draft changes
- what is left to do, as a checklist, and who each item is waiting on
- anything to do after it goes live

Update it whenever those change, including ticking off finished items. The repo is
public, so never put passwords or anything private in it or in the draft.

## Listing drafts

Run `git fetch --prune`, then for each remote branch not yet merged into `main`, read
its file with `git show origin/<branch>:DRAFT.md`. Don't switch branches. Give a short
list: what each draft is, what's left, and when it last changed. If a branch has no
`DRAFT.md`, describe it from its changes.

## Starting a draft

Start from the latest `main`. Create a branch with a short, plain name such as
`contact-form`, add `DRAFT.md`, and push it.

## Opening a draft

Fetch, switch to its branch, pull, then show the preview and say what's left to do. If
there are unsaved changes, deal with those first and never discard them.

## Changing a draft

Make the change, then commit and push to the draft's branch. This saves it for others
to see. Tell the user it is saved but not live.

## When something unrelated comes up

If the user asks for something that isn't part of the open draft, save the draft and go
back to `main` first. Tell them before you switch, for example:

> That isn't part of the contact form draft, so I'll save the draft and switch to the
> live version for this. The contact form will disappear from the preview, but it's
> safe.

Afterwards, offer to reopen the draft. If you can't tell whether the request belongs in
the draft, ask.

## Finishing a review

Save the draft, switch back to `main`, and say so.

## Publishing a draft

Only when the user clearly asks for that draft to go live. "Looks good" or "save it"
is not a request to publish.

1. If `DRAFT.md` lists anything unfinished, tell the user and ask how to proceed.
2. Bring the latest `main` into the draft and preview the result.
3. Note anything listed for after it goes live, then delete `DRAFT.md` on the draft as
   the last step, so it never reaches `main`.
4. Merge into `main` and push.
5. Confirm the change is on the live site, then go through the after-live steps.
6. Delete the branch here and on GitHub. Check that it is fully merged first, and use
   `git branch -d`, never `-D`. Its history stays in `main`.

## Throwing a draft away

This deletes work for good. Do it only when the user asks for that draft by name, after
telling them what would be lost and getting a clear yes.
