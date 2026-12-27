# Bhomic’s pixel-art portfolio

[Live portfolio](https://sakkurubhomic.github.io/) · [GitHub Pages repository](https://github.com/SakkuruBhomic/SakkuruBhomic.github.io)

An interactive desk, four colour palettes and a collection of projects and mini-games. The desk, project explorer and arcade are separate pieces, so you can explore one without having to understand the whole site.

## Start a local preview

Use **Node.js 18+**. From this folder, run `node server.cjs` and open [the local site](http://127.0.0.1:4173). On Windows, double-click **Start Portfolio.cmd** to launch it in your browser.

## Explore the source

- **Desk** — [desk.js](desk.js) draws the scene. [assets/](assets/) contains the artwork.
- **Themes** — [theme.js](theme.js) and [theme.css](theme.css) handle palette changes.
- **Portfolio** — [index.html](index.html) and [app.js](app.js) connect the sections and project interactions.
- **Arcade** — [arcade/](arcade/) contains Coast Run. [audio.js](audio.js) handles audio for the site.

## Quick visual check

Switch palettes, open a project and return to the desk. Then try the arcade on a narrow screen. Check the GitHub explorer while connected to the internet, since the local `/api/repos` route requests live data.
