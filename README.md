# dinowithcurls.github.io

My personal site, built as a small Linux desktop: tiled terminal windows you can drag, swap,
resize and open, with a working shell in the first one (type `help`).

React + TypeScript + Vite, Framer Motion for animation, deployed to GitHub Pages.

## Develop

```bash
npm install
npm run dev              # http://localhost:5173
npm run build            # typecheck + production build to dist/
npm run lint
npm run format
npm run test:animations  # headless Chrome check of drag/resize/open; needs the dev server running
```

Node 22 or newer. Pull requests run lint, `format:check` and the build in CI.

## Where things are

```
src/
  content.ts        all the copy: roles, projects, skills
  terminal/         the desktop: tiling, windows, floating windows, shell, top bar
  components/       Workouter and TypeDuel demos, tags and icons
  styles/           terminal.css holds everything visual
scripts/            animation test
old/                the earlier Start Bootstrap site
```

## Deploy

Pushing to `main` builds and publishes `dist/` to GitHub Pages through
`.github/workflows/deploy.yml`.
