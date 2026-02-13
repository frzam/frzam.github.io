# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

Modern dark-themed personal portfolio website for Farzam Alam. Static HTML/CSS/JS, hosted on GitHub Pages.

## Development

No build tools. Open any HTML file directly in a browser or use a local static server. Push to `master` for GitHub Pages deployment.

## Architecture

Multi-page site with 4 pages sharing a common nav/footer:

- **`index.html`** — Home page with hero section
- **`about.html`** — Bio, details, and skills cards
- **`projects.html`** — Project cards grid with tags and links
- **`contact.html`** — Contact links + form (Formspree)
- **`css/style.css`** — All styles: design tokens (CSS custom properties), layout, components, responsive breakpoints
- **`js/main.js`** — Nav scroll effect, mobile menu toggle, scroll-triggered fade-in animations, active page detection

## Design System

CSS custom properties in `:root` of `style.css` control colors, typography, spacing, and transitions. Fonts: Inter (headings/body) and JetBrains Mono (labels/tags) via Google Fonts.

## Deployment

Push to `master`. GitHub Pages serves automatically. Custom domain via `CNAME` file.
