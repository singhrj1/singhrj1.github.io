# My academic website (Quarto starter)

A starter site with Home, Research, Publications, Tutorials and CV pages.
Everything in `[square brackets]` and every "Your Name" / "yourusername" is a placeholder.

## Folder map

| File / folder | What it is |
|---|---|
| `_quarto.yml` | Site settings: title, navbar, theme, footer |
| `index.qmd` | Home page (photo, bio, links, news) |
| `research.qmd` | Research overview |
| `publications.qmd` + `references.bib` | Paper list, generated from the `.bib` file |
| `cv.qmd` + `files/cv.pdf` | CV page and downloadable PDF |
| `tutorials.qmd` | Tutorials index (lists everything in `tutorials/`) |
| `tutorials/<name>/index.qmd` | One folder per tutorial, with its own `data/` |
| `_templates/` | Blank tutorial and lab-protocol templates (not published) |
| `images/` | Profile photo and figures |
| `docs/` | The built website (created by `quarto render`; don't edit by hand) |

## 1. Install (once)

1. **Quarto** — download the macOS installer from <https://quarto.org/docs/get-started/>,
   or with Homebrew: `brew install --cask quarto`
2. **Python packages** for the code tutorials (in your usual Python or conda env):
   `python3 -m pip install jupyter pandas matplotlib`
3. **Editor** — VS Code with the "Quarto" extension (gives a live preview button).
4. Check everything: `quarto check`

## 2. Preview locally

```bash
cd academic-website
quarto preview
```

A browser tab opens and refreshes every time you save a file.

## 3. Make it yours

- `_quarto.yml`: your name, GitHub username, email.
- `index.qmd`: bio, links, replace `images/profile.png` with your photo (same name).
- `references.bib`: paste BibTeX for your papers (Google Scholar → Cite → BibTeX, or export from Zotero).
- `files/cv.pdf`: replace with your CV.

## 4. Add a tutorial

1. Make a folder: `tutorials/my-new-tutorial/`
2. Copy `_templates/simulation-tutorial.qmd` (or `lab-protocol.qmd`) into it and rename it `index.qmd`.
3. Put small data files in `tutorials/my-new-tutorial/data/`.
4. Edit, preview, done — it appears on the Tutorials page automatically.

Rule of thumb: never run a simulation or read a full trajectory while the site builds.
Do the heavy computation once, save a small CSV, and let the page plot it
(the RMSD tutorial shows this pattern with `#| eval: false`).

## 5. Publish free on GitHub Pages

1. Create a GitHub account and a **public** repository named exactly `yourusername.github.io`.
2. Build the site: `quarto render` (this fills the `docs/` folder).
3. Push the whole folder to that repository (GitHub Desktop is the easiest way).
4. On GitHub: **Settings → Pages → Build and deployment** → Source: *Deploy from a branch*,
   Branch: `main`, Folder: `/docs` → **Save**.
5. After a minute or two the site is live at `https://yourusername.github.io`.

To update later: edit → `quarto render` → commit and push. That's it.

## Notes

- `.nojekyll` in this folder tells GitHub not to post-process the site. Keep it.
- `_freeze/` (created after the first render) stores results of code cells so pages
  don't re-run unless you edit them. Commit it.
- Don't post unpublished results without checking with your PI.
