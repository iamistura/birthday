# Birthday Card

A small, single-file birthday card that displays celebrant photos in an automatic slideshow.

This project is intentionally simple: images are not editable, there is no guestbook, drag-and-drop or uploads. The page cycles through the provided celebrant images automatically.

## Files

- `index.html` — the main birthday card. Open this in your browser (recommended via a local static server).
- `images/` — a folder you should create next to `index.html` containing the celebrant photos.

## Expected image filenames

Place the celebrant photos in the `images/` folder with these filenames (or update `index.html` to use other names):

- `images/wuraola1.jpg`
- `images/wuraola2.jpg`
- `images/wuraola3.jpg`
- `images/wuraola4.jpg`
- `images/wuraola5.jpg`

If an image is missing the card will show a placeholder image.

## Run locally (recommended)

Using npm (no global install required):

```bash
# from the project root (where index.html lives)
# quick run using npx http-server
npx http-server . -p 8000

# then open in your browser:
# http://localhost:8000/index.html
```

Or install and run a local server globally if you prefer:

```bash
npm install -g http-server
http-server . -p 8000
```

Opening the file via `file://` may cause browsers to block some features (like probing local images). Using a local HTTP server avoids those issues.

## Behavior and controls

- The slideshow starts automatically and advances every 2.5 seconds.
- You can still manually navigate with the Prev (⟨) and Next (⟩) buttons.
- The page intentionally has no editing, drag-and-drop, or guestbook. It is read-only and only displays the images you provide.

## Customization

- Change the displayed filenames: edit the `files` array near the top of the script in `index.html` to match your image names.
- Change interval: modify the slideshow interval value (currently `2500` ms) in `index.html` where set via `setInterval`.
- Remove Prev/Next buttons: delete the `<button id="prev">` / `<button id="next">` elements and their event listeners in `index.html`.
- Style changes: edit the CSS in `index.html` to adjust fonts, sizes, colors or image sizes.

## Troubleshooting

- Blank or "Image missing" placeholder: confirm the images are named correctly and are located in `images/` next to `index.html`. Also ensure you're using an HTTP server (see Run locally).
- No server installed: using `npx http-server` is the quickest way and requires only Node.js/npm.

## Next steps (optional)

If you later want any of the removed features back (editable name/message, drag-and-drop, guestbook, print/export, or a shared backend to collect messages), I can add them back or implement a server-based solution.

---

If you want, I can add a `package.json` with a `start` script for `http-server` so you can run `npm start` to serve the page. Tell me if you want that and I'll add it.
