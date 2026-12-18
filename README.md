# Evan's MTG Collection

A one-page site for browsing and sorting my Magic: The Gathering binder and bulk cards.
It reads the **MTG Binder Catalogue** Google Sheet every time it loads, so the site matches
the sheet with no re-uploading. Card images, colors, types and current prices come from Scryfall.

## Setup (one time)

1. **Share the sheet:** in Google Sheets, click Share → General access → "Anyone with the link" → Viewer.
   (Or use File → Share → Publish to web → choose the tab and **CSV**, then paste that link
   into `PUBLISHED_CSV_URL` at the top of the script in `index.html`.)
2. **Make a repo** on GitHub (for example `mtg-collection`) and upload `index.html`,
   `collection.csv` and this README.
3. **Turn on Pages:** repo Settings → Pages → Source: "Deploy from a branch" → `main` / root → Save.
   After a minute the site is at `https://<your-username>.github.io/mtg-collection/`.

## Updating

Just edit the Google Sheet. Reload the site (or press **↻ Refresh**) and the changes show up.
Keep the sheet's layout the same: a `Card, Price (USD), …, Set, Photo #, Note` header for binder cards,
then a `BULK CARDS` line and a `Card, Qty, Set, Collector #` header for bulk.

`collection.csv` is a backup copy, used only if Google can't be reached (the status dot turns orange).

## Search tips

- Plain words search names, types and notes: `dragon`, `elf`
- `t:goblin` searches the type line, `o:"draw a card"` searches rules text, `s:eoe` filters to a set
- Press `/` to jump to the search box. Click a card for details and a Scryfall link.
- Color identity → "Fits in these colors" shows what can go into a deck of those colors.
