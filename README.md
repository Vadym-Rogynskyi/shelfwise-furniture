# Shelfwise

One shelf system, any wall. Click cells into shelves, doors, drawers and desks, and get the cut list with it.

**Live site:** https://vadym-rogynskyi.github.io/shelfwise-furniture/

![Screenshot of Shelfwise](cover.jpg)

> This is a design concept. The company, its products and its prices are fictional, and nothing here takes payment.

## What it does

- Shelf builder on a real grid with doors, drawers, desks and backs
- Fills itself with books, plants and records
- Stability check that tells you when to use wall brackets
- Parts list, weight and price
- Share by link and print plans

## How it is built

Plain HTML, CSS and JavaScript with no framework, no build step and no tracking. Fonts are open source and hosted in this repository. To run it locally, serve the folder (for example `python3 -m http.server`) and open `index.html`.

| File | Purpose |
| --- | --- |
| `index.html` | Page structure and text |
| `style.css` | Layout, type and color |
| `app.js` | All the behaviour specific to this site |
| `kit.js` | Small helper functions |

Built by Vadym Rogynskyi with Claude.
