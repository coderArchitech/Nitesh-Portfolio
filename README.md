# Nitesh Kumar | Portfolio

Personal site for Nitesh Kumar, engineering leader targeting Engineering Manager roles (platforms, developer productivity and distributed systems), based in Bengaluru.

## Design

Built like a precision instrument: aluminium grey, black, one orange pointer, Geist type.

- **Hero:** a career ruler from 2016 to today. Drag it, click a company or use the arrow keys, and the team standing on it grows from just Nitesh to eight engineers.
- **How I run a team:** five areas, one result each.
- **Before, and after:** bars that shrink from the old figure to the new one. The projected result is striped.
- **Experience**, **Skills**, **Contact:** each fact appears once.
- **Projects:** HeliumUI (interactive benchmarks), Sidekick, Flipbook and Job Assistant, each on its own colour field with real screens.

Light and dark themes, keyboard support, and no animation for visitors who prefer reduced motion.

## Structure

```
index.html            the whole site: HTML, CSS and JS, no build step
assets/               résumé PDF, project screenshots, og.png (link preview)
resume/               résumé versions, guide and build scripts
```

To update the career ruler, edit the `JOBS` array in `index.html`. HeliumUI benchmark figures are in `B`, copied from that repository's README.

## Local preview

```bash
npx serve .
```

## Deploy

Push to the connected GitHub repository and Vercel deploys it (framework preset: **Other**). Or run `vercel` from this folder.
