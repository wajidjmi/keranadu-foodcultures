# Kerenadu site – change notes

Site: https://kerenadu-foodcultures.iitd.ac.in/
Code: a single static page, `index.html` (Bootstrap 4 + inline CSS), with footer logos in `images/`.

## Feedback sheet items

| # | Item | Status | Notes |
|---|------|--------|-------|
| 1 | Re-arrange the title page into 3 sections | Done | Built from the Google Doc text that was pasted in. The doc itself still isn't reachable via the Drive connector. |
| 2 | Science Gallery link → `https://calorie.scigalleryblr.org/` | Done | |
| 3 | Audio/video recordings link → `https://calorie.scigalleryblr.org/exhibition?e=songs-of-the-foragers` | Done | Was `href="#"`. |
| 4 | Title → "Songs of the Foragers - Food Cultures of Kerenadu" | Done | Changed both `<title>` and the `<h1>`. |
| 5 | Footer = main page footer | Done | Heading is "The Cultures of Food", linking to https://foodcultures.iitd.ac.in/. Logos unchanged. |
| 6 | Photos | **Pending files** | Neither Drive folder is reachable (`1P6-5zEtB9GPpfQSlvZmg-bhi4XRqLC70`, `1JUeBE_6bvM05HksC7x2lYyUodM9-LzZp`). Photo slots are already in the page; see below. |

## Page structure (from the Google Doc)
1. **Kerenadu**: introduction to the land of lakes.
2. **Research and songs**: the paper cover on the left, the research text, and the Science Gallery / Calorie exhibit note (2025-26).
3. **Photo essay**: 6 captioned photo blocks.

## Photo files to add (in `images/photos/`)
Until a file is added, its slot shows a dashed placeholder with the expected filename. Add each file under the exact name below and the photo appears on its own.

| File | Caption block |
|------|---------------|
| `pastoralism.jpg` | Pastoralism / grasslands |
| `quail-trap.jpg` | Narayanaswamy's quail trap |
| `fish-basket.jpg` | Fish-trap basket now a toy |
| `crabs.jpg` | Sanjay searching for crabs |
| `fallow-field.jpg` | Venkatalakshmamma foraging in the 'fallow' field |
| `kaivara-hill.jpg` | Kaivara Hill with Muniyappa and Kadiramma |
| `udapakayi.jpg`, `majjigehannu.jpg`, `belinahannu.jpg` | Wild fruits, left to right |

If a block needs more or fewer photos than this, add or remove a `<figure>` in that block's `photo-grid`.

## Content questions for the client
- "these arachnids": crabs are crustaceans, not arachnids. The text is kept as written in the doc.
- "cactii" in the doc was corrected to "cacti".
- "Click on the image to the left": on mobile the image sits above the text, not to the left.

## Related (not on the Kerenadu list)
- No favicon on this page either; the main site has the same issue.
- This page has its own copy of the main-site footer, so any future footer change must be made here too.
