# Assamese Dictionary Website

A static Assamese–English dictionary website for GitHub Pages, built from the XOBDO SQLite database supplied for this project.

## Files

- `index.html` — search interface
- `data/assamese-dictionary.json` — 53,244 dictionary records extracted from the supplied database

## Publish on GitHub Pages

1. Create a new GitHub repository, for example `assamese-dictionary`.
2. Upload `index.html` to the repository root.
3. Create a folder named `data` and upload `assamese-dictionary.json` into it.
4. Open **Settings → Pages**.
5. Under **Build and deployment**, choose **Deploy from a branch**.
6. Select branch `main` and folder `/ (root)`, then save.
7. Wait for GitHub Pages to publish the website.

## Search modes

- All fields
- Assamese word
- English word
- Meanings

The website loads the JSON file in the browser. Search results are limited to 60 records per query.

## Data note

The dictionary records and wording are extracted from the supplied XOBDO SQLite database. The website does not independently verify or rewrite source meanings. The current extracted data has 53,244 word-to-meaning records and 48,374 unique Assamese headwords.


## Acknowledgements & Data Source

We gratefully acknowledge [XOBDO.org](https://www.xobdo.org/), the source of the vocabulary, meanings and explanations used in this project. The data was extracted from the XOBDO SQLite database supplied for this project and is presented as recorded in that source.

**Website developed by:** Bidyut Kalita  
**Presented by:** bidyutscreations

**Reuse notice:** Attribution does not itself grant permission to redistribute the source database or its contents. Please review XOBDO.org's applicable terms and obtain any permission required before making the extracted dictionary publicly available.
