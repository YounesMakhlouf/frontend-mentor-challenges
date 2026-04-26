# Frontend Mentor Challenges

A collection of [Frontend Mentor](https://www.frontendmentor.io/) challenge solutions I built while learning HTML, CSS, and progressively more JavaScript and tooling. Each subdirectory is a self-contained project with its own README, screenshots, and source.

## Projects

Ordered roughly by complexity — the early ones are static layouts, the later ones add tooling, JavaScript, and state.

| # | Challenge | Tech | Notes |
|---|-----------|------|-------|
| 1 | [qr-code-component](./qr-code-component) | HTML, CSS | Centered card layout, CSS custom properties, mobile-first |
| 2 | [product-preview-card-component](./product-preview-card-component) | HTML, CSS | Flexbox + CSS Grid, responsive image swap |
| 3 | [nft-preview-card-component](./nft-preview-card-component) | HTML, Tailwind CSS | First project with a Tailwind build pipeline |
| 4 | [results-summary-component](./results-summary-component) | HTML, CSS, JS | Fetches category data from JSON and renders it dynamically |
| 5 | [interactive-rating-component](./interactive-rating-component) | HTML, Tailwind, JS | Stateful — select a rating, submit, switch to thank-you view |

## Running a project locally

For the static ones (`qr-code-component`, `product-preview-card-component`, `results-summary-component`), just open `index.html` in a browser.

For the Tailwind-based ones (`nft-preview-card-component`, `interactive-rating-component`):

```bash
cd nft-preview-card-component
npm install
npm run dev      # watches src/input.css and writes dist/output.css
```

Then open `index.html` in another terminal/window.

## Why one repo

These were originally five separate repos. They're all small front-end exercises with the same shape — single component, no backend, finished in a day or two — so collecting them in one place makes them easier to browse and easier to compare side-by-side. The original repos are kept in archived form for commit history.

## About Frontend Mentor

[Frontend Mentor](https://www.frontendmentor.io/) provides design specs (Figma + assets) and lets you build the implementation yourself. Useful for practicing the bits that tutorials skip — translating a designer's spacing, matching typography precisely, getting the responsive breakpoints right.

## Author

- GitHub: [@YounesMakhlouf](https://github.com/YounesMakhlouf)
- LinkedIn: [in/younesmakhlouf](https://www.linkedin.com/in/younesmakhlouf/)
- Frontend Mentor: [@YounesMakhlouf](https://www.frontendmentor.io/profile/YounesMakhlouf)
