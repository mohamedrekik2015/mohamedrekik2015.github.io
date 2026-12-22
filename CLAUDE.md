# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Overview

Personal portfolio of Mohamed, a young student in a robotics club. It is plain static HTML/CSS in a `<username>.github.io` repository (GitHub Pages). There is no build step, package manager, linter or test suite.

To preview locally: `python3 -m http.server 8000` from the repo root, then open http://localhost:8000.

## Architecture

- `index.html` is a single-page home (robots, education, skills, trophies, contact). HTML comments above the sections explain how to add or update content; follow and maintain them.
- `francais.html` and `math.html` are school-subject pages, linked from the Education cards on the home page. `math.html` is a "coming soon" stub; `francais.html` is the model for a filled-in subject page.
- `css/site.css` is shared by the three pages above. Colours are CSS variables in `:root`.
- `games/*.html` are self-contained: inline CSS and JS, their own fonts and theme (including dark mode), and no `site.css`. They only link back to `../index.html#robots`.

There is no templating: the nav, footer and font links are duplicated in `index.html`, `francais.html` and `math.html`, so change all three together. Nav links are `#section` on the home page but `index.html#section` on subject pages.

## Changes that span several places

- **Adding a project:** copy a `<article class="card">` into the right `.group` (Python, Scratch, Arduino, Web), then update that group's "N projects" count and, if relevant, the "Robots built" number in the stats block. The groups' accent colours come from the `--gc` variable set by `.g-*` classes.
- **Adding a subject:** needs a card in `index.html`, a new page, and a colour class defined twice in `site.css` (`.subject.<x> .top` and `.page-head.<x>`).
- **Filling in Math:** replace the `.soon-box` in `math.html`, and also remove the `soon` class and "Coming soon" text from its card in `index.html`.

## Content conventions

- The site is in English, except `francais.html` content and the wheel game, which are in French (`lang="fr"`). The shared nav, back links and footer stay in English on the French page.
- Text is written in Mohamed's first-person voice, in simple, child-friendly language.
- The contact address must be a parent's email, never Mohamed's.
- Images live in `photos/` and videos in `videos/` (the `images/` folder mentioned in an `index.html` comment does not exist).

## Known placeholders

In `index.html`: `parent-email@example.com`, the "Mmm 2026" date in Trophies, and the project links pointing to `#`. `videos/line-follower-car.mp4` exists but is not linked from the Line-Follower Car card.
