# AGENTS.md

Operating notes for AI coding agents (Claude Code, Codex, Cursor, Copilot and others) working in this repository. Everything here is derived from the files actually in the tree, so trust it over guesses, and update it when the facts change.

## What this repository is

CTRL is a web desktop packaged as a PWA. Apps run inside a simulated virtual system (file system, permissions, themes) in the browser. It is plain HTML, vanilla JavaScript and CSS with no build step.

- Homepage: http://ctrl.best (the `https://` address fails its certificate check until GitHub provisions one; GitHub Pages serves the repository root, and `CNAME` holds the domain)
- Source: https://github.com/nirholas/CTRL
- Primary language: HTML
- License: all rights reserved, see the LICENSE file (GitHub shows it as Other)

## Repository layout

- `index.html`, `script.js`, `system32.js`, `ctrl.js`, `ctrl.css`, `style.css`: the desktop shell
- `scripts/`: system modules (kernel, file system read/write, permissions, windows, terminal and more)
- `appdata/`: sources of the default apps; `defAppsList` at the top of `script.js` names the twelve that ship
- `CTRL-Store/`: Store catalog (`db/v2.json`, `db/themes.json`) and store apps
- `sw.js`: service worker for opt-in offline mode; `webmanifest.json`: PWA manifest
- `versions.json`: default-app versions that trigger in-place updates
- `docs/`: documentation (also served at `/docs/`); `improvements/`: internal planning notes
- `assets/`, `libs/`: images, fonts and styles; `screens/loading.html`: loading screen; `whatis/General.json`: data file
- `sitemap.xml`, `robots.txt`, `llms.txt`, `llms-full.txt`: crawler files for the live site

## Setup

No package manifest is checked in and there is no build step. Serve the repository root over HTTP (`file://` does not work):

```bash
python3 -m http.server 8000
```

Then open `http://localhost:8000`.

## Commands

No build, test or lint scripts are declared in the tree. Verify changes by serving the site and exercising the affected app in a browser.

Gotchas: the Store app (`appdata/store.html`) and a few other files fetch from the absolute `https://ctrl.best/...` URL, not a relative path, so they do not follow the origin you serve from. Bump the app's entry in `versions.json` when you change a default app, or existing users (with update checks on) will not receive the update.

## Conventions

- Commit messages follow Conventional Commits (`type(scope): summary`), matching the existing history.
- Read the surrounding code before adding to it, and match its naming, file organisation and error-handling style.
- Keep `README.md` accurate: if a change alters behaviour, commands or configuration, update the docs in the same commit.
- Do not leave TODO comments, stub functions, placeholder data or commented-out code behind. Finish what you start or leave it out.
- Small, focused commits with a subject line that describes the change, not the act of committing.

## Where to raise things

- Bugs and feature requests: https://github.com/nirholas/CTRL/issues
- Questions and ideas: https://github.com/nirholas/CTRL/discussions
- Security issues: follow `SECURITY.md`, never a public issue.
