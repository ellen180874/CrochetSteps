# Crochet Steps – notes for development

Crochet Steps is a step-by-step crochet pattern app, used mainly on an iPad (full screen from the home screen via GitHub Pages: https://ellen180874.github.io/CrochetSteps/). This repository is the main version of the app; develop here.

## Structure

- `index.html` – the whole app: HTML, CSS and JavaScript in one file. No build step, no framework.
- `manifest.webmanifest` – lets the app open full screen when added to the home screen.
- `sw.js` – offline support (network-first for the page, cache-first for icons, fonts and pdf.js).
- `icons/` – app icons (180, 192, 512 px).
- `README.md` – user-facing description.

External resources: pdf.js 3.11.174 from cdnjs (loaded only when a PDF is chosen), Google Fonts (Fredoka, Nunito).

## Agreements with the owner

- **The app's interface is in English.** The owner communicates in Dutch, so talk to her in Dutch.
- **Pattern text keeps its original language**; never translate a pattern.
- **Never commit purchased or copyrighted patterns** (text or photos) to this repository. Patterns live only on the user's device (localStorage `hs_lib2`, progress `hs_prog2`, photos in IndexedDB `haakstappen`).
- Only rows and rounds get a tap counter (`{count N rounds}` / `{count N rows}`), never repeats of stitches or "make N pieces".
- Introductions, materials, abbreviations, stitch tutorials and notes go to **Info** (lines starting with `>`), not to the steps. Steps start at the first real row/round or start instruction.
- The screen must stay on while the app is open (Wake Lock API, with a silent looping video as fallback).
- Designed for iPad portrait and landscape; keep tap targets large.

## Pattern text format (what the converter produces and Edit shows)

```
# Heading            → new part of the pattern
> text               → info, not a step
Rnd 3. (1 sc, inc) x 6 = 18 sts
Rnd 4.-8. sc around {count 5 rounds}
... {photo 3}        → show photo 3 with this step
```

## Converter (in `index.html`)

- `readPdf()` reads text blocks with positions via pdf.js and cuts photos out of the rendered page, attaching each to the nearest text block. Scanned PDFs (pages are one big image, almost no text) are detected and turned into one step per page.
- `convert()` cleans the text (repeated footers, hyphenation, page breaks), splits it into steps at row/round markers, marks the info zone and adds counters via `detect()`.
- `parse()` turns the stored text into steps and `steps.info`.

## Working method

- Test changes in a headless browser (Playwright on `file://…/index.html`) before committing: no console errors, convert a sample pattern, walk a few steps.
- When `index.html` changes in a way that matters offline, bump `CACHE` in `sw.js` (e.g. `crochet-steps-v2`) so iPads pick up the new version.
- Commit to `main` with a clear message; GitHub Pages publishes from `main` / root.
