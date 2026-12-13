# Kaori Restaurant

A static one-page website for Kaori Restaurant, built with HTML, CSS, and a small amount of JavaScript. No backend and no build step.

The site is in Brazilian Portuguese (`pt-BR`) and presents the restaurant, its menu, its chefs, and a reservation section. It was designed in Figma first (style guide, wireframe, and high-fidelity prototype) and then built to match the prototype.

## Features

- Fixed header with navigation, a "Reservar Mesa" button, and a hide-on-scroll animation
- Hero section with a call to action to the menu
- Highlights: fresh ingredients, experienced chefs, aromatic atmosphere, good for groups
- Menu with chef favorites and a full menu (12 dishes, each with a photo, description, and price)
- About section with chef photos and customer feedback (4.9/5)
- Restaurant section with photos of the dining room
- Reservation banner with a booking call to action
- Statistics: 5 years, 10k regular customers, 3 locations, 4.8 rating
- Footer with navigation, contact, opening hours, and social links
- Responsive layout for desktop, tablet, and mobile (breakpoints at 1024px, 768px, and 480px)
- SEO and sharing meta tags (description and Open Graph) and a favicon
- Semantic HTML (`header`, `nav`, `main`, `figure`/`figcaption`, `blockquote`, `address`, `footer`) and accessibility details such as `aria-label`, visible focus, and lazy-loaded images

## Tech stack

- HTML5
- CSS3, with variables in `global.css`, a reset in `reset.css`, and the page styles in `style.css`
- JavaScript (`src/scripts/header.js`) for the header animation
- Google Fonts: Cormorant Garamond, Nunito Sans, Playball, and Shippori Mincho
- Font Awesome icons via CDN, plus custom SVG icons in `src/assets/icons/`
- WebP photos and SVG ornaments in `src/assets/images/`

## Project structure

```text
Kaori_Restaurant/
├── index.html
├── src/
│   ├── assets/
│   │   ├── icons/
│   │   └── images/
│   ├── scripts/
│   │   └── header.js
│   └── styles/
│       ├── global.css
│       ├── reset.css
│       └── style.css
└── .gitignore
```

`index.html` links only `src/styles/style.css`, which imports `global.css` (design variables) and `reset.css` at the top.

## How to run

Open `index.html` directly in a browser.

## Development

The default branch is `develop`. Commits follow the Conventional Commits style used in this project, for example `feat:`, `style:`, `fix:`, `chore:`, and `docs:`.

## Lighthouse

Performance and quality scores measured with Lighthouse, before and after the optimization work (WebP images, lazy loading, semantic HTML, accessibility fixes, and meta tags):

| Category | Before | After |
| --- | ---: | ---: |
| Performance | 40 | 98 |
| Accessibility | 67 | 100 |
| Best Practices | 96 | 96 |
| SEO | 82 | 100 |

### Before

<img width="437" height="397" alt="image" src="https://github.com/user-attachments/assets/4120d8a2-439f-4f73-9d0d-2671d185dd50" />


### After

<img width="515" height="394" alt="image" src="https://github.com/user-attachments/assets/ff9ffc3a-6233-49b4-9b16-0978176830d2" />


## Author

Nicolas Massuda 
