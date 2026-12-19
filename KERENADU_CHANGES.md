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
| 6 | Photos | Done | All 18 photos from the Drive folder are added, optimised as responsive WebP. |

## Page structure (from the Google Doc)
1. **Kerenadu**: introduction to the land of lakes.
2. **Research and songs**: the paper cover on the left, the research text, and the Science Gallery / Calorie exhibit note (2025-26).
3. **Photo essay**: 6 captioned photo blocks.

## Photos
All 18 photos from the Drive folder are in `images/photos/` as `<name>-<width>.webp`:
- Each photo has 3 widths (800 / 1400 / 2000 px, never above the original). The browser picks one from `srcset`/`sizes`, so retina screens get sharp images and phones download small ones.
- WebP quality 82 with sharp YUV and stripped metadata. All sources were sRGB, so colours are unchanged.
- Originals totalled 63 MB. A desktop visit downloads roughly 2–4 MB; a phone downloads less.
- Layout: justified rows. Each photo keeps its own aspect ratio and photos in a row share one height, so nothing is cropped. On phones, rows stack, except the berries row, which stays left to right to match its caption.

| Caption block | Photos (left to right) |
|---------------|------------------------|
| Pastoralism | Shepherd-landscape, Shepherd |
| Quail trap / fish basket | Narayansami-hunter, Fishing-basket |
| Crabs | Crab-landscape, Crab, Fishing-cleaning |
| Fallow field | Foraging greens (wide); Lady with greens, Greens, Tubers |
| Kaivara Hill | Hills-2-2, Muniyappa-Kadiramma; Hills-Berries, Hills-cactus |
| Wild fruits | Berries-Udapakayi, Berries-Majjigehannu, Berries-belinahannu |

To confirm with the client: Fishing-cleaning was placed with the crab trip ("this trip is more fruitful"), and Tubers with the fallow-field block.

To add or replace a photo: create the WebP sizes with `cwebp -q 82 -m 6 -sharp_yuv -metadata none -resize <width> 0 in.jpg -o images/photos/<name>-<width>.webp`, then copy an existing `<figure>` block in `index.html` and update `--ar` (width ÷ height), `srcset`, `width`/`height` and `alt`.

## Content questions for the client
- "these arachnids": crabs are crustaceans, not arachnids. The text is kept as written in the doc.
- "cactii" in the doc was corrected to "cacti".
- "Click on the image to the left": on mobile the image sits above the text, not to the left.

## Related (not on the Kerenadu list)
- No favicon on this page either; the main site has the same issue.
- This page has its own copy of the main-site footer, so any future footer change must be made here too.
