# Personal Developer Portfolio — Day 3

A dark-themed, responsive developer portfolio showcasing my HTML5 and CSS3 builds from Days 1 and 2 of the **90 Days of Code** challenge.

## Features

- **Responsive CSS Grid Gallery:** Built with `repeat(auto-fit, minmax(300px, 1fr))` so project cards automatically wrap and resize without extra media queries.
- **Featured Bento Card:** Uses `grid-column: span 2` on desktop to highlight the flagship project and collapses cleanly to 1 column on mobile.
- **Pure-CSS Category Filter:** Filters projects (`All`, `Pages`, `UI & Forms`) using hidden radio inputs and the `:checked` pseudo-class—zero JavaScript required.
- **Design System Variables:** Centralized dark palette (`--bg-main`, `--bg-card`, `--accent-crimson`, `--text-bone`) managed via CSS `:root` custom properties.
- **Live Project Previews:** Direct relative links to all Day 1 and Day 2 builds.

## Project Structure

```text
DAY3/
├── index.html      # Semantic page structure & pure-CSS filter controls
├── styles.css      # CSS custom properties, Flexbox navbar, and Grid layout
└── README.md       # Project documentation
```

## Run Locally

Open `index.html` directly in any browser or launch it with the VS Code **Live Server** extension from the `90-days-of-code` root folder so relative links to `DAY1` and `DAY2` resolve properly.
