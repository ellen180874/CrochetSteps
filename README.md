# Crochet Steps

Follow a crochet pattern one instruction at a time — made for the iPad.

- **One step at a time:** tap the card when a step is done and the next one appears. *Back* goes one step back, *Overview* lets you jump to any step.
- **Row and round counters:** steps such as "Rnd 40-49" or "work 4 rounds straight" get a counter you tap after each row or round.
- **Photos with the instructions:** photos from the pattern PDF are placed next to the instruction they belong to. Tap a photo to enlarge it.
- **Info:** the introduction, materials, abbreviations and stitch tutorials go to a separate *Info* screen instead of becoming steps.
- **Screen stays on** while the app is open, so you can keep crocheting without the screen going dark.
- **Works offline** once it has been opened, and opens full screen when added to the iPad home screen.

Your patterns and progress are stored only on your own device (in the browser’s storage). Nothing is uploaded anywhere.

## Converting a pattern

Tap **Convert a pattern**, choose a PDF (or paste the text) and the steps appear automatically. Check them, then tap **Save and start**. You can always fine-tune a pattern via **Edit**:

| Write this | What it does |
|---|---|
| `# Body` | starts a new part of the pattern |
| `> Materials: …` | info, not a step |
| `{count 6 rounds}` / `{count 6 rows}` | adds a counter to the step |
| `{photo 3}` | shows photo 3 with the step |

Scanned PDFs (where every page is a picture) contain no readable text. The app then shows each page as one step with its picture.

## Using it on an iPad

1. Publish this repository with **GitHub Pages** (Settings → Pages → Deploy from a branch → `main` / root).
2. Open the Pages link in **Safari** on the iPad.
3. Tap the **Share** button → **Add to Home Screen**.
4. Open Crochet Steps from the home screen: it runs full screen, like an app.

Note: patterns imported in Safari and patterns imported in the home-screen app are stored separately, so import your patterns from inside the home-screen app.

## Files

- `index.html` – the whole app (HTML, CSS and JavaScript in one file)
- `manifest.webmanifest` – lets the app open full screen from the home screen
- `sw.js` – offline support
- `icons/` – app icons

The PDF reader ([pdf.js](https://mozilla.github.io/pdf.js/)) and the fonts (Fredoka, Nunito from Google Fonts) are loaded from the internet the first time they are needed.

No patterns are included: crochet patterns belong to their designers, so please only use patterns you have bought or that are free, and don’t share them in this repository.
