# bkester-dev.github.io
A personal blog about CS and DS topics. Posts ~ weekly.

## Writing a post
1. Copy `posts/my-first-post/` to `posts/<new-slug>/` and edit its `index.qmd` (title, date, categories, text).
2. Preview: `quarto preview` (opens a live-reloading local site).
3. Build: `quarto render` (writes the static site to `_site/`).

Check: the new post appears on the home page listing, newest first.

## Publishing
`quarto publish gh-pages` renders the site and pushes it to the `gh-pages` branch, which GitHub Pages serves at https://bkester-dev.github.io/. Commit your source changes to `main` separately.

`_site/` is a local build folder and is git-ignored. If a post ever runs code, commit the `_freeze/` folder Quarto creates so published output stays stable.
