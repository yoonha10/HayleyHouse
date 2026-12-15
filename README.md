# HayleyHouse — Cozy Illustrations & Stationery Goods

Portfolio site for the HayleyHouse shop: pastel sheep, cozy cat café artwork and seasonal
new-year designs, printed on stickers, stationery, tees, totes and mugs.

- Live site: https://yoonha10.github.io/HayleyHouse/
- Shop: https://www.redbubble.com/people/HayleyHouse/shop

## How it is published

GitHub Pages serves the **`gh-pages`** branch (repo Settings → Pages → source `gh-pages` / root).
`main` holds the same files. When you change something, commit to `main`, then update `gh-pages`
too, or merge `main` into `gh-pages` — the site only changes when `gh-pages` changes.

```
git push origin main
git checkout gh-pages && git merge --ff-only main && git push origin gh-pages && git checkout main
```

© HayleyHouse. All artwork and designs are the property of HayleyHouse.
