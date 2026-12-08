# Zouyaab.Dev — Portfolio

Single-page portfolio for Zouyaab Hussain, AI Engineer & Data Scientist.
Plain HTML, CSS and JavaScript — no build step, no dependencies. Served by GitHub Pages.

| File | Purpose |
|---|---|
| `index.html` | All content, styles and scripts in one file |
| `assets/zouyaab.webp` | Hero photo |
| `assets/zh-mark.svg` | ZH logo mark, used as the favicon |

## Theme

Colours live as variables at the top of the `<style>` block in `index.html`
(`--ink`, `--grey`, `--red`, …). The phone layout is the `max-width: 860px` block.

## Adding a project

Projects are `<article class="tile">` blocks in the `#portfolio` grid. `data-cat`
sets which filter tabs show it (`client`, `oss`, `ml`), and the `.art` class picks
the tile background.

The contact form posts to Web3Forms (the `fetch` call at the end of `index.html`), which emails each message to zouyaabh@gmail.com. The access key in the code is public by design.
