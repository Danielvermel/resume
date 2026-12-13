# Daniel Leite, CV site

One static page served by GitHub Pages at https://danielvermel.github.io/resume/: the CV in plain HTML, an era dial that rebuilds the page as it would have been built in 2015 to now, and a 30-second game (Bundle diet). About 8 KB of optional JavaScript.
No build step, no framework, no tracking.

Rebuilt in December 2026; the 2022 Vue app it replaces is in the git history.
The content mirrors the CV kept outside this repository; when one changes, change the other.
The PDF in `assets/` is the public copy (no phone number).

**Deploy:** Pages serves the `gh-pages-test` branch. Copy `index.html`, `favicon.ico`,
`.nojekyll` and `assets/` onto it and push.
