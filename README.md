# Songs of the Foragers - Food Cultures of Kerenadu

Source for https://kerenadu-foodcultures.iitd.ac.in/, part of [The Cultures of Food](https://foodcultures.iitd.ac.in/).

It is a single static page: `index.html` (Bootstrap 4 from a CDN, with CSS inline in the file). There is no build step and nothing to install.

## Project structure

```
index.html            the whole page (HTML + CSS)
images/               footer logos
images/photos/        photo-essay images (see KERENADU_CHANGES.md for file names)
KERENADU_CHANGES.md   feedback-sheet status and open questions
```

## Running locally

Serve the folder with any static file server. From the project root:

```bash
# Python 3 (preinstalled on macOS)
python3 -m http.server 8080
```

Then open http://localhost:8080 in a browser.

To use Node instead:

```bash
npx serve -l 8080 .
```

After editing `index.html`, refresh the browser to see your changes. Stop the server with `Ctrl+C`.

Opening `index.html` directly (double-click) also mostly works, but a server is closer to how the live site behaves.

## Adding photos

Put the images in `images/photos/` using the file names listed in `KERENADU_CHANGES.md`. Until a file is added, its slot shows a dashed placeholder with the expected name.
