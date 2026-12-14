# Recipe Finder

> A React recipe search engine powered by TheMealDB API with expandable cooking instructions and a persistent local favorites list.

**Live App:** https://partishthero.github.io/recipe-finder/

---

## Features

- **Live Recipe Search (`/search`):** Query meals by name via TheMealDB API and expand cards to view full ingredients and preparation steps.
- **Persistent Favorites (`/favorites`):** Bookmark and remove favorite recipes, persisted automatically in `localStorage`.
- **GitHub Pages Ready:** Uses `HashRouter` and automated `gh-pages` deployment (`npm run deploy`).

## Tech Stack

- React 19, Vite, React Router v7 (`HashRouter`), Tailwind CSS v4, TheMealDB API

## Quick Start

```bash
npm install
npm run dev      # Local dev server
npm run build    # Production build
npm run deploy   # Build and publish to GitHub Pages
```
