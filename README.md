# Daniel Leite, CV site

One static page served by GitHub Pages at https://danielvermel.github.io/resume/, laid out
as the front page of a financial newspaper, "The Leite Ledger": a markets strip of key
figures, the three case studies as stories, a strip of live client sites, and sections for
career, how I work, experience, a game and a hire form that drafts an email.

No build step, no framework, no tracking. Fonts are self-hosted. The JavaScript is optional:
without it every section shows in one long page.

- `index.html` is the whole site: markup, styles and script.
- `eras/` is an earlier idea kept as a side page: the same CV rebuilt as it would have been
  built on the machine of each era, from a 2015 CRT to a 2025 phone.
- `assets/` holds the photo, fonts, client screenshots, the link-preview image and the
  public copy of the CV as a PDF (no phone number).

The content mirrors the CV kept outside this repository; when one changes, change the other.

**Deploy:** Pages serves the `gh-pages-test` branch. Copy `index.html`, `eras/`, `favicon.svg`,
`favicon.ico`, `.nojekyll` and `assets/` onto it and push.
