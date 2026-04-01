# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

A single-page decorative personal webpage for "Ангеліна" (Angelina), written in Ukrainian. It is entirely self-contained — one HTML file with embedded CSS and JavaScript, plus one audio file.

**Files:**
- `angelina.html` — the entire application: HTML structure, CSS styles, and JS logic all inline
- `gelik.wav` — audio track played by the in-page music player

## Development

No build step, no package manager, no dependencies. Open `angelina.html` directly in a browser.

## Architecture

`angelina.html` is structured in three layers:

**CSS (top of `<style>`):** CSS custom properties define the color palette (`--deep-bg`, `--purple`, `--gold`, etc.). Sections are laid out as full-viewport flex containers.

**HTML sections (in order):**
1. `#preloader` — orbit-ring spinner shown on load
2. `#hero` — large animated name heading
3. `#song-section` — custom audio player wired to `gelik.wav`
4. `#captcha-section` — interactive puzzle gate
5. `#finale` — final reveal section
6. `.dot-nav` — fixed sidebar navigation dots

**JavaScript (bottom `<script>`):** All logic is vanilla JS, organized as IIFEs and named init functions:
- Starfield rendered on a `<canvas>` (`#starfield`) via `requestAnimationFrame`
- Audio player (`initPlayer`) controls `<audio id="audio-element">`
- Scroll reveal via `IntersectionObserver`
- Dot nav sync via a second `IntersectionObserver`
- Click ripple and star-burst effects on DOM events
