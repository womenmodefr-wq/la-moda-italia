# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

La Moda Italia is a static e-commerce landing page for an Italian fashion brand. The site showcases shoes, leather goods (bags, fanny packs, satchels), and clothing. The site is in French and targets a French-speaking audience.

## Architecture

This is a simple static website with no build system:
- `index.html` - Main landing page with all sections (hero, categories, products, newsletter, footer)
- `styles.css` - Complete CSS with custom properties, animations, and responsive breakpoints
- `script.js` - Vanilla JavaScript organized as modules (Loader, Navigation, HeroSlider, ScrollAnimations, ProductCarousel, NewsletterForm, SmoothScroll, Cart, LazyLoad, Utils)
- `facebook-carousel.html` - Standalone page with Facebook carousel ad templates (1080x1080px format)

## Development

Open `index.html` directly in a browser or use any local server:
```bash
npx serve .
```

## CSS Architecture

CSS uses custom properties defined in `:root`:
- Colors: `--color-primary`, `--color-secondary`, `--color-accent`, etc.
- Typography: `--font-display` (Playfair Display), `--font-body` (Montserrat)
- Spacing: `--space-xs` through `--space-xxl`
- Transitions: `--transition-fast`, `--transition-base`, `--transition-slow`

Responsive breakpoints: 1200px, 992px, 768px, 576px

## JavaScript Modules

All modules are initialized on DOMContentLoaded in `script.js`. Key patterns:
- Each module is an object literal with `init()` method
- Uses IntersectionObserver for scroll animations (`.animate-on-scroll` class)
- Hero background slider auto-advances every 6 seconds
- Product carousels scroll 320px per button click

## Key Classes

- `.animate-on-scroll` - Elements fade in when scrolled into view
- `.delay-1` through `.delay-4` - Staggered animation delays (200ms increments)
- `.product-card`, `.category-card`, `.clothing-category` - Product display components

## Context7 MCP

Utilise toujours Context7 lorsque j'ai besoin de génération de code, d'étapes de configuration ou d'installation, ou de documentation de bibliothèque/API. Cela signifie que tu dois automatiquement utiliser les outils MCP Context7 pour résoudre l'identifiant de bibliothèque et obtenir la documentation de bibliothèque sans que j'aie à le demander explicitement.
