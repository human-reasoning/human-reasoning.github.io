# Third-party assets

The site's code is covered by [LICENSE.md](LICENSE.md). The following files are third-party works
distributed under their own licenses.

## Photograph

**File:** `assets/images/bundesarchiv-bild-183-76052-0335-tal-fischer-1960.jpg` (unmodified original)

- *Schacholympiade: Tal (UdSSR) gegen Fischer (USA)* — Chess Olympiad, Leipzig, 1960
- Attribution: **Bundesarchiv, Bild 183-76052-0335 / Kohls, Ulrich / CC-BY-SA 3.0**
- Source: [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:Bundesarchiv_Bild_183-76052-0335,_Schacholympiade,_Tal_(UdSSR)_gegen_Fischer_(USA).jpg)
- License: [Creative Commons Attribution-ShareAlike 3.0 Germany](https://creativecommons.org/licenses/by-sa/3.0/de/deed.en)
- Changes: on the home page the photo is colour-toned with CSS (the file itself is not edited) and
  resized to WebP by Hugo. Toned/resized versions are shared under the same license.
- The attribution and license link are shown under the photo on the home page
  (edit them in `content/_index.md` → `chess.photo`). Keep them visible wherever the photo is used.

## Painting (`assets/images/rembrandt/`)

- Rembrandt, *Aristotle with a Bust of Homer*, 1653. Oil on canvas. The Metropolitan Museum of Art,
  New York, 61.198 ([collection page](https://www.metmuseum.org/art/collection/search/437394)).
- Public domain: Met Open Access image `DP-30758-001.jpg` (CC0). No attribution is required; the
  site credits it anyway.
- `fade.jpg`: a crop of that image toned to a warm monochrome. On pages with `heroArt: rembrandt` it is
  faded and feathered behind the title with CSS; Hugo publishes resized WebP copies only.
- The credit is a small line at the foot of those pages (`layouts/partials/footer.html`).

## Portrait photograph (`assets/images/peirce/`)

- Charles Sanders Peirce, portrait photograph (undated). NOAA Photo Library, image `theb3558`, via
  [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:Charles_Sanders_Peirce_theb3558.jpg).
- Public domain: tagged PD-USGov-NOAA (a work of the U.S. federal government; Peirce worked for the
  U.S. Coast and Geodetic Survey). The photograph is also far older than any copyright term.
- A colourised, retouched version circulates online; it is not used here, because the colourist and
  their terms are unknown.
- `fade.jpg`: a crop of the head from inside the oval vignette, toned to the same warm monochrome as the
  Rembrandt. On pages with `heroArt: peirce` it is faded and feathered behind the title with CSS.
- The credit is a small line at the foot of those pages (`layouts/partials/footer.html`).

## Battle of Ilipa drawing (`layouts/partials/lhr/ilipa.html`)

- A new line drawing of the central manoeuvre only (units, marches and wheels; no terrain, camps or
  lettering), redrawn after the map "Battle of Ilipa: Scipio's Manoeuvre" in B. H. Liddell Hart,
  *A Greater than Napoleon: Scipio Africanus* (William Blackwood & Sons, 1926), as scanned by
  [Project Gutenberg, eBook #77699](https://www.gutenberg.org/ebooks/77699).
- The 1926 book is in the public domain in the United States. Outside the US it may still be in
  copyright (Liddell Hart died in 1970). No scan is used on the site; only the redrawn geometry.
- Shown faintly behind the Projects page title (`heroArt: ilipa`), hidden on phones; the credit is a
  small line at the foot of that page.

## Illustrations (`assets/images/origins/`)

- `aristotle-organon.png`, `akshapada-gautama-nyaya-sutras.png`, `later-mohists-canons.png`:
  imagined portraits supplied by the lab for the home page section "An ancient question"
  (edit it in `content/_index.md` → `origins`). They are modern illustrations, not historical
  likenesses. Hugo publishes resized WebP copies only.
- Creator and license: to be confirmed before the site is published.

## Brain outline in the "Test" panel (`layouts/partials/lhr/strategy-test.html`)

- The outline and sulcal shapes are a simplified drawing derived from the fsaverage5 left pial
  surface and sulcal-depth map from [FreeSurfer](https://surfer.nmr.mgh.harvard.edu/), as bundled
  with [nilearn](https://nilearn.github.io/) (lateral projection; deepest sulci shaded).

## Apollo 11 source excerpt

- The sine/cosine subroutine on the home page (`content/_index.md` → `apollo.listing`) is from
  `Luminary099/SINGLE_PRECISION_SUBROUTINES.agc`, Apollo Guidance Computer source code in the
  public domain, transcribed by the Virtual AGC project
  ([github.com/chrislgarry/Apollo-11](https://github.com/chrislgarry/Apollo-11)).

## Fonts (`static/fonts/`)

- Source Serif 4 — SIL Open Font License 1.1 (`LICENSE-source-serif-4.txt`)
- IBM Plex Sans — SIL Open Font License 1.1 (`LICENSE-ibm-plex-sans.txt`)
- IBM Plex Mono — SIL Open Font License 1.1 (`LICENSE-ibm-plex-mono.txt`)

Font files are the Latin subsets packaged by [Fontsource](https://fontsource.org/).

## KaTeX (`static/vendor/katex/`)

- KaTeX 0.16.10 — MIT License (`LICENSE.txt`)
