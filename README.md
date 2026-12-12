# silly-cards

A page for looking at silly holiday cards. Static files only, served by GitHub Pages from the `main` branch root.

Page: <https://zeblawrence.github.io/silly-cards/>

## How it works

- `index.html` is the whole page (markup, styles and script in one file).
- `cards.json` lists the cards. The page hangs one card on the line per entry, in order.
- `cards/` holds the card images.
- `assets/tree.jpg` is the backdrop: two generated photos of a trimmed Christmas tree, cross-faded into one tall strip that repeats down the page.
- `assets/sprig.png` is the fir sprig each hook hangs on (cut out from a white-background render).
- Each card hangs from a drawn silver hook and red-and-white twine, and swings a little when the page scrolls
  (a small damped pendulum per card; off when the visitor asks for reduced motion).

A card entry:

```json
{
  "id": "chimney",
  "title": "Stuck in the chimney",
  "headline": "Merry Christmas",
  "line": "Send help, or cookies. Mostly cookies.",
  "image": "cards/chimney.jpg"
}
```

`image` is a path relative to the page. While it is `null` the page draws a blank card with the
headline and line on it, so the layout can be worked on before any images are published.

## Run it locally

```bash
python3 -m http.server 8790
# then open http://localhost:8790
```

It has to be served over HTTP: opening `index.html` straight from disk blocks the `cards.json` fetch.

## Status

Stub. Three blank cards stand in for the first batch; no card images are published yet.
