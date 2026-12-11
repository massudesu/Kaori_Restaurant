# Kaori Restaurant

A static one-page website for Kaori Restaurant, built with HTML and CSS only. No JavaScript, no backend, and no build step.

The site is in Brazilian Portuguese (`pt-BR`) and presents the restaurant, its menu, its chefs, and a reservation section.

## Features

- Header with navigation and a "Reservar Mesa" button
- Hero section with a call to action to the menu
- Highlights: fresh ingredients, experienced chefs, aromatic atmosphere, good for groups
- Menu with chef favorites and a full menu (12 dishes)
- About section with chef photos and customer feedback (4.9/5)
- Restaurant section with photos of the dining room
- Reservation banner
- Statistics: 5 years, 10k regular customers, 3 locations, 4.8 rating
- Footer with opening hours and quick links

## Tech stack

- HTML5
- CSS3
- Google Fonts: Cormorant Garamond, Nunito Sans, Playball, and Shippori Mincho
- SVG images and icons in `src/assets/`

## Project structure

```text
Kaori_Restaurant/
├── index.html
├── src/
│   ├── assets/
│   │   ├── icons/
│   │   └── images/
│   └── styles/
│       ├── global.css
│       └── style.css
└── .gitignore
```

`index.html` links only `src/styles/style.css`. `src/styles/global.css` is intentionally commented out: its variables were copied into `style.css` so they show up in VS Code autocomplete.

## How to run

Open `index.html` directly in a browser.

## Development

The default branch is `develop`. Commits follow the Conventional Commits style used in this project, for example `feat:`, `style:`, `fix:`, and `chore:`.
