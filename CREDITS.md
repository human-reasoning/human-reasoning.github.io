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

## Illustrations (`assets/images/origins/`)

- `aristotle-organon.png`, `akshapada-gautama-nyaya-sutras.png`, `later-mohists-canons.png`:
  imagined portraits supplied by the lab for the home page section "An ancient question"
  (edit it in `content/_index.md` → `origins`). They are modern illustrations, not historical
  likenesses. Hugo publishes resized WebP copies only.
- Creator and license: to be confirmed before the site is published.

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
