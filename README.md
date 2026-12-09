# cjboco.com

The website for Creative Juices Bo. Co. We build cool things.

A single static page, hosted on GitHub Pages. No build step, no dependencies.

## Files

| File | Purpose |
|---|---|
| `index.html` | The whole site: markup, styles, and the background animation |
| `cjboco-logo.png` | Logo, also used as the favicon |
| `amatic-sc-700.woff2` | Headline font (Amatic SC Bold) |
| `archivo-narrow-400.woff2` | Secondary font (Archivo Narrow) |

## Preview locally

Open `index.html` in a browser, or serve the folder:

```sh
python3 -m http.server 8000
```

Then visit <http://localhost:8000>.

## Deploy

Push to `main`. GitHub Pages serves the repo root automatically.

## Fonts

Both fonts are open source under the SIL Open Font License and are bundled here so the page loads nothing from third parties.
