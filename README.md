# Type

Type is a quiet, minimal typing test that keeps the focus on the words. Choose a
15-, 30-, or 60-second run; the timer starts with your first keystroke.

## Features

- Responsive layout with a muted, low-distraction color palette.
- Randomized words from an online word list, with a bundled offline fallback.
- Live cursor, correct/incorrect character feedback, and Backspace editing.
- End-of-test WPM and accuracy results. Every character keypress counts toward
  accuracy, including mistakes that are later corrected.
- A graph of speed and cumulative accuracy, with red dots marking incorrect
  keystrokes. Hover over the graph to inspect the exact values at each sample.
- Keyboard focus is restored on page load, after a test reset, and when the
  browser window regains focus.

## Run locally

There is no build step or package installation. From the project directory, run:

```sh
python3 -m http.server 8000
```

Then open [http://localhost:8000](http://localhost:8000). The bundled word list
works offline; the online list is used when a connection is available.

## Publish

The app is published at [https://saioku.github.io/Type/](https://saioku.github.io/Type/)
from this repository's `main` branch. Pushing changes to `main` automatically
deploys the app, which the saioku website embeds directly. To enable deployment,
set the repository's GitHub Pages source to **GitHub Actions**.

## Project files

| File | Purpose |
| --- | --- |
| `index.html` | App structure and controls |
| `styles.css` | Layout, visual styling, and responsive behavior |
| `script.js` | Typing input, timer, scoring, word loading, and results graph |
| `word-bank.js` | Bundled offline word list |
| `docs/screenshots/` | Screenshots for published releases |

## Releases

### V1 — Initial release

- **Released:** December 4, 2026
- **Status:** Latest release
- **Pushed commit:** `2976525` — `V1 of the application complete`

V1 delivers the complete timed typing test: randomized prompts, 15/30/60-second
modes, speed and accuracy scoring, an interactive results graph, and a quiet,
responsive interface.

#### Typing

![Type V1 typing test screen](docs/screenshots/v1-test.png)

#### Results

![Type V1 results screen with speed and accuracy graph](docs/screenshots/v1-results.png)

V1 is the only published release so far. Future release entries and screenshots
will be added as new versions are published.

## Word-list credit

The bundled fallback list is derived from
[random-words 2.0.1](https://github.com/apostrophecms/random-words) by
Apostrophe Technologies and is distributed under the MIT License. Its
attribution and license text are included in `word-bank.js`. When online, the
app loads the word list from jsDelivr.
