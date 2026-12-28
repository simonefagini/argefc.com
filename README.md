# ARGE FC

The website of ARGE FC, a football club of small architecture offices that play the Basel S AM Cup together.

Live at [argefc.com](https://argefc.com/).

It's plain HTML, CSS and JavaScript with no build step. The one outside library is [model-viewer](https://modelviewer.dev/), which shows the 3D cup.

## What's where

```
index.html, script.js, style.css     entry page
home.html, home.css, bee.js          main page and the flying bee
trophy.html, trophy.css              the cup in 3D
2022/ to 2026/                       one folder per cup: team photo, names, note
edition.css, edition-*.js            shared by the edition pages
404.html, 404.css, 404.js            error page
resources/                           images and the 3D model the site loads
assets/                              source files: the cup and the logos
```

The 2025 and 2026 folders also hold a photo gallery.

## Run it locally

```
python3 -m http.server 8000
```

Then open http://localhost:8000. The local server doesn't show the 404 page by itself, so open /404.html to see it.

## Publishing

Push to `main` and GitHub Pages does the rest.

If Pages is ever switched off and on again, the `CNAME` file can disappear. Put it back with `argefc.com` inside and set the domain again in the repo settings.

## The cup and the logos

The 3D cup is free to reuse with credit, see [assets/cup](assets/cup). The logos are not, see [assets/logos](assets/logos).

## Credits

Visual identity and teamwear by [Studio Bosco Ferreira](https://www.boscoferreira.com/). Website by [SUPERFLUO](https://superfluo.cc/).
