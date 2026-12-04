# basiljs

Generative graphic design scripts for Adobe InDesign, written with [basil.js](https://basiljs.ch/). Used in teaching graphic design students at the Iceland University of the Arts to treat layout and typography as something you can program.

<img src="docs/type-effects.jpg" width="48%"> <img src="docs/rotated-frames.jpg" width="48%">
<img src="docs/layout.jpg" width="48%"> <img src="docs/automated-book.jpg" width="48%">

*Examples from [`first tests.pdf`](first%20tests.pdf) and [`AutomatedBook2022/example001.pdf`](AutomatedBook2022/example001.pdf): random type effects, randomly rotated text frames, and an automatically generated book.*

### In print

<img src="docs/non-flowers-yellow.jpg" width="48%"> <img src="docs/non-flowers-spread.jpg" width="48%">

<img src="docs/non-flowers-yellow-cover.jpg" width="48%"> <img src="docs/non-flowers-text-spread.jpg" width="48%">

*Non Flowers* (2021), a limited-edition book designed with Thomas Pausz, with contributions from Erik Sjödin, Dr Shannon Olsson, Ségolène Guinard and Vikram Pradhan: pages laid out with basil.js and p5.js and printed on a risograph in Iceland. It was shown in [*Interspecies Futures*](https://interspecieslibrary.com/Non-Flowers-1), curated by Oscar Salguero at the Center for Book Arts, New York.

<img src="docs/traktorinn-sinfonia.jpg" width="48%">

The sleeve of Guðmundur Steinn Gunnarsson's *Sinfónía* LP on Traktorinn, also laid out with basil.js and printed with a mimeograph.

### Album covers

<img src="docs/covers/stifluhringurinn-cd-02.jpg" width="48%"> <img src="docs/covers/stifluhringurinn-lp-11.jpg" width="48%">

<img src="docs/covers/sinfonia-cd-r.jpg" width="48%">

Hand-made, one-of-a-kind sleeves for Guðmundur Steinn Gunnarsson's albums *Stífluhringurinn* (with Caput Ensemble, 2024) and *Sinfónía*: clip art, drawings and type collaged and printed with stencil duplicators and spray paint, often over old record sleeves. Above: a *Stífluhringurinn* CD, a *Stífluhringurinn* LP, and the *Sinfónía* CD-R with its title set in shuffled typefaces. All 17 photos are in [`docs/covers`](docs/covers).

---

## What's here

**Type effects** (single scripts in the top folder). Select a text frame in InDesign, then run one of these to randomise each word or letter:

| Script | Effect |
|---|---|
| `RandomBaselineShift.jsx` | Random baseline shift |
| `RandomLetterSkew.jsx`, `RandomLetterSkewChar.jsx` | Random skew per word or per letter |
| `RandomLetterSizing.jsx` | Random size |
| `RandomLetterTracking.jsx` | Random tracking |
| `RandomFontWorking.jsx` | Random font |
| `RandomCharacterRotation.jsx` | Random character rotation |
| `RandomBaselinePlusSkew.jsx`, `RandomBaselineSkewSize.jsx`, `RandomLetterSkewShiftSize*.jsx` | Combinations of the above |

**Layout**
- `randomRotatedFrames.jsx`: scatters text across randomly sized and rotated frames.
- `helloworld.jsx`: minimal starting point.

**AutomatedBook2022/**: builds a multi-page book from a JSON file of titles, captions and images (`data/book_content3.json` and `data/images/`). `basicBook.jsx` is the simplest version, `10pageExample.jsx` a fuller one, and `example001.pdf` shows the output.

**comic/**: a generative comic. Open `comic/blank.indd` first, then run `comic_singlePage.jsx` or `comic_multiplePages.jsx`. Panels are filled from the images and text in `comic/data/`.

## Running the scripts

1. Install basil.js following the instructions on [basiljs.ch](https://basiljs.ch/). The scripts expect it in `Documents/basiljs/`, as set by the `#includepath` line at the top of each file.
2. Open a document in InDesign (for the type effects, select a text frame).
3. Run the script from InDesign's Scripts panel, or from Visual Studio Code with the ExtendScript debugger.

These scripts were written for basil.js 1.x, which uses the `b.` prefix (`b.text()`, `b.typo()` and so on). basil.js 2 dropped the prefix, so they need small changes to run on it.

## Licence and credits

Scripts by Sam Rees are [MIT](LICENSE) licensed. The book and comic templates build on Golan Levin's *simplebasilbook* example, and the sample text and images in the `data/` folders belong to their authors; full credits are in [CREDITS.md](CREDITS.md).
