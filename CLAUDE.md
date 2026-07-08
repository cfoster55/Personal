# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Overview

This is Courtney M. Foster's personal website: a static HTML/CSS/JS site with no build tooling, package manager, framework, or test suite. There is no `package.json`; nothing needs to be installed or compiled.

## Files

- `index.html` — page markup (title, profile picture, about-me blurb, and "Professional"/"Creative" link buttons)
- `style.css` — page styling
- `script.js` — currently empty, reserved for page behavior
- `README.md` — just the repo name, no additional content

## Development workflow

There is no build or bundling step. To preview changes, open `index.html` directly in a browser, or serve the directory with any static file server, e.g.:

```
python3 -m http.server
```

There are no linting or test commands configured for this repo.

## Current state / notes for future work

The site is a work-in-progress scaffold with placeholder content that will likely need to be filled in or fixed:

- `index.html`'s `<head>` element is never closed before `<body>` opens, so `<body>` and its contents are nested inside `<head>` rather than being siblings — this should be corrected when meaningfully editing the markup.
- The profile `<img>` has an empty `src`/`alt`, the about-me `<p>` is empty, and both nav links (`Professional`, `Creative`) point to `#` — these are unimplemented placeholders, not intentional dead ends.
- `style.css` has an invalid declaration `box-sizing: border-box 3;` (the trailing `3` is not valid CSS and should be removed).
- `script.js` is empty; no behavior has been implemented yet.
