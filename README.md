# emv-dev.github.io

Source for my personal site and coding blog, live at **https://emv-dev.github.io**.

![The blog's home page in dark mode: a grid of post cards with illustrations](docs/screenshot.jpg)

It's a React single-page app (Create React App, React Router, styled-components and
React Bootstrap) with a blog of posts from my front-end coursework, interactive design
samples such as a Sudoku board and a random-user fetcher, and a page of useful links. It
follows the system light/dark setting.

## Develop

```bash
npm install
npm start          # http://localhost:3000
```

## Deploy

```bash
npm run deploy     # builds and publishes ./build to the gh-pages branch
```

GitHub Pages serves the `gh-pages` branch. Routing uses `HashRouter`, so deep links work
without server rewrites.

## Layout

| Path | What it is |
| --- | --- |
| `src/pages/` | Blog, Samples, Useful Links and About pages |
| `src/comp/` | Shared components and the interactive samples |
| `src/assets/blogs.js` | Blog post index |
| `public/cs/web/` | Standalone HTML notes on CSS and web topics |
