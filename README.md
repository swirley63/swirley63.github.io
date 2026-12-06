# Robert P. Lawson — Portfolio Site

A lightweight, responsive portfolio for GitHub Pages. The site is plain HTML and CSS; no build step or JavaScript dependencies are required.

## Local preview

From this directory, run:

```sh
python3 -m http.server 8000
```

Then open <http://localhost:8000>.

## GitHub Pages deployment

For the profile URL `https://swirley63.github.io`, create a public repository named `swirley63.github.io`, put `index.html` at the repository root, and enable Pages in **Settings → Pages → Deploy from a branch → main → /(root)**. GitHub will publish the site at that URL after its Pages build completes.

The public draft intentionally omits the resume's phone number, email address, and PDF download. Add those only if Robert wants them publicly indexed.
