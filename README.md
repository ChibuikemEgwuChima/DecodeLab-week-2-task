# Responsive Hero + Features (CSS Media Queries)

## Description
A single-page responsive webpage built with **HTML + CSS only** (no JavaScript). It includes:
- A sticky header with navigation
- A hero section (text + card)
- A features grid
- A testimonials section
- A footer

The layout adapts across breakpoints using **CSS media queries** and a consistent spacing system.

## Files
- `index.html` — page structure
- `styles.css` — styling + responsive behavior (media queries)
- `README.md` — documentation
- `TODO.md` — task checklist

## Responsive Breakpoints
- **Mobile (default)**: stacked layout (single column)
- **Tablet (≥ 768px)**: hero becomes 2 columns, feature grid becomes 2 columns, testimonials become 2 columns
- **Desktop (≥ 1024px)**: hero stays 2 columns, feature grid becomes 3 columns, testimonials become 3 columns

## How to Run / Preview
Since there is no backend and no JavaScript, you can preview directly in a browser:
1. Open `index.html` in your browser.

If you want to serve via a local server (optional):
- Use any static server (VSCode Live Server, or Python `http.server`).

## Accessibility Notes
- Includes a **skip link** for keyboard users.
- Uses semantic HTML (`header`, `nav`, `main`, `section`, `footer`).

