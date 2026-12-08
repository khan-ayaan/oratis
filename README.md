# Oratis

A slide editor that runs in your browser. Plain HTML, CSS and JavaScript modules: no build step, no dependencies, no account and no network requests. Your decks stay in your browser.

**Try it: [trio.ayaankhan.dev](https://trio.ayaankhan.dev)**

By Ayaan Khan ([@khan-ayaan](https://github.com/khan-ayaan)).

## What it does

- **Home**: start blank, from one of 4 templates (pitch, school project, travel story, product launch), or open one of the 2 showcase decks. Your decks are listed with rename, duplicate, export and delete. Light, dark or system appearance.
- **Editing**: text, shapes, pictures, tables and charts (bar, line, pie). Move, resize, rotate, snap, nudge with the arrow keys, multi-select, copy and paste, undo and redo for everything. A floating toolbar formats whatever is selected.
- **Design**: 5 slide themes, each with its own background image, plus a solid colour or your own picture per slide. Transitions: fade, push or zoom. Text can carry links (https and email only) that you can click while presenting.
- **Pictures**: upload your own, or pick one of 10 from the built-in image library.
- **Present**: full screen, with arrow keys, B for a black screen, a slide number plus Enter to jump, and Esc to leave. Presenter view opens a second window with the next slide, your notes, a timer and a clock, and the two windows stay in sync.
- **Export**: PDF through the print dialog (one 16:9 slide per page), PNG at 1600×900, and `.oratis.json`, which carries the pictures inside it and imports back as a new deck.
- **Saving**: decks and pictures stay in your browser (IndexedDB) and save as you work. If a save fails, the app tells you and asks before you leave the editor.
- **Small screens**: on a phone, the slide list becomes a strip under the slide and the tools move to a bar at the bottom.

## Run it locally

```powershell
python -m http.server 8000 --bind 127.0.0.1
```

Then open http://127.0.0.1:8000. It needs a local server: the app uses JavaScript modules, and browsers don't load those from a `file://` page.

## How it was built

Oratis was built with [Trio](https://github.com/khan-ayaan/trio): Claude Code wrote the spec and tested every step in a browser, Antigravity wrote the code, and Codex reviewed it and made every image. The showcase deck "How Trio was built" tells that story inside the editor itself.

## Deploying

The site runs on Cloudflare. Every push to `main` deploys it automatically (Cloudflare Workers Builds). To deploy by hand: `npx wrangler deploy`.

## License

Copyright (C) 2026 Ayaan Khan ([@khan-ayaan](https://github.com/khan-ayaan)).

Oratis is free software under the [GNU General Public License v3.0](LICENSE). You can use it, change it and share it, including commercially. If you share it or anything built from it, you have to keep the credit "Based on Oratis by Ayaan Khan (@khan-ayaan)" in your README and in the UI, say what you changed, and publish your source under the same license. See [NOTICE](NOTICE).

The Inter Tight font ships under the SIL Open Font License ([`assets/fonts/OFL.txt`](assets/fonts/OFL.txt)).
