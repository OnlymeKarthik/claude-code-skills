---
name: portfolio-article
description: Turn pasted article text into a new themed article page for the Karthikeya portfolio (the React + Vite project with Comic/day and Cinematic/night skins), complete with Journal and Work card links, ⌘K entry and a deploy-ready build. Use this whenever the user pastes a blog post, write-up or project explanation and wants it added to their portfolio site, mentions "journal", "issue", "article page" or "add this to my portfolio", or asks for a new page themed after a movie, show or idea, even if they don't say "article".
---

# Add a themed article to the portfolio

The portfolio has two complete skins behind a Comic (day) / Cinematic (night) switch. Every article therefore needs two layouts that share one text source. The text is the author's, so it goes in word for word; everything decorative around it is yours and should be easy to edit or delete.

## Before building

1. **Run the safe-to-publish-review skill on the text first** if it concerns research, a paper, unreleased work or real people. Build only the version the user approves.
2. Pick a theme from the article's own idea (a film, a genre, a metaphor). If the user named one, use it. Say your choice in one line.
3. Confirm the portfolio project folder is on branch `v2` and the dev server is available.

## Files to create

Use an existing article as the template (`rocky`, `wifi-csi`). For slug `foo`:

- `src/content/articles/foo.js`: export `fooArticle` with `slug, issue, date, read, title, dek, parts[], closing/takeaway`. Parts hold `blocks`: `{ p }`, `{ list, style }`, `{ loop }`, `{ visual }`. Text supports `` `code` ``, `**bold**`, `*italic*`. Keep decorative lines (captions, case notes) in a separate `notes` or per-part `note` field, never mixed into the article text.
- `src/skins/comic/ComicFoo.jsx` + `foo.css`, and `src/skins/cinema/CinemaFoo.jsx` + `foo.css`. Scope each stylesheet to the page with `.skin-comic[data-page='foo']` / `.skin-cinema[data-page='foo']` and put `data-page="foo"` on the root. Reuse `ComicTopbar` / `CinemaNav`, `Blocks` and `Rich` from `skins/ArticleBlocks.jsx`.
- Shared illustrations in `src/skins/<theme>.jsx` (original line art only, no film or brand artwork). Style them differently per skin through class names.

## Wiring

- Register in `src/content/articles/index.js` (`ARTICLES`).
- Add the lazy loaders for both skins in `src/App.jsx` (`loaders.day` and `loaders.night`).
- Add or update the card in `src/content/story.js` `posts` (and the matching project in `work` with `article: 'foo'`). Cards link only when `articlePath(slug)` resolves, otherwise they read "coming soon".
- `CommandPalette` picks up new articles automatically.

## Quality bar (check each, in both skins)

- No sideways scroll at 390 px width: check `document.documentElement.scrollWidth - innerWidth` is 0 or less.
- No overlapping bubbles or labels on phones.
- The article text matches the source word for word. Decoration is clearly separate.
- Back link returns to `/#journal`; switching Comic/Cinematic keeps the reader on the same section.
- `npm run lint` shows no new errors; `npm run build` passes.

Verify in a background browser tab so the user's open tab isn't disturbed. Animations don't run in background tabs, so say what you could not watch.

## Finish

- Commit on `v2` with a clear message. Do not push, merge to `main` or deploy unless the user asks, because pushing `main` deploys the public site and a push publishes source text.
- When deploying, build, search `dist/` for any text that must not ship, then deploy to every Firebase Hosting project the site is served from.
- Mention anything you invented (captions, joke lines, issue numbers) so the user can approve or remove it.
