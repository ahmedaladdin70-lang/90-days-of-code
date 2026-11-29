# Day 02 — Flexbox, Media Queries & Responsive Layouts

Part of my **90 Days of Code** challenge. Day 2 focuses on mastering CSS Flexbox alignment, fixed navigation architecture, and mobile-first responsive breakpoints across two complete projects styled with a custom dark-iron and crimson aesthetic.

## Projects Built

### 1. Technical Documentation Page (`03-Tech Docs/`)

A single-page CSS Flexbox reference manual featuring a persistent left sidebar on desktop that collapses cleanly into a top navigation bar on mobile viewports.

- **Key Mechanics:** `position: fixed` viewport anchoring, `100vh` sidebar layout, semantic `<nav>` and `<section>` ID linking, and a `768px` responsive media query.

### 2. Product Landing Page (`04-Product Landing/`)

A dark-themed landing page (_Eclipse Armory_) built with multi-row Flexbox layouts, an email capture form with HTML5 validation, an embedded showcase video, and a 3-tier pricing card grid.

- **Key Mechanics:** Sticky `space-between` header, flexible card equalization (`flex: 1`), wrapping form controls (`flex-wrap: wrap`), and stacked mobile breakpoints.

## Core Concepts Practiced

- **Box Model Hygiene:** Global `box-sizing: border-box` to prevent padding-induced horizontal overflow.
- **Flexbox Axis Control:** Switching `flex-direction` between `row` and `column` across desktop and mobile viewports.
- **CSS Specificity & Cascade:** Structuring base styles before `@media (max-width: 768px)` overrides.
- **Semantic HTML5 & Forms:** Validated email inputs (`type="email"`, `name`, `required`) and accessible anchor navigation.

## Folder Structure

```text
DAY2/
├── 03-Tech Docs/
│   ├── index.html
│   └── styles.css
├── 04-Product Landing/
│   ├── index.html
│   └── styles.css
└── README.md
```
