# Sahitya's website

A plain HTML and CSS website with no build step, ready for GitHub Pages.

## Files

- `index.html`: home page (intro, recent notes, selected projects)
- `notes.html`: list of notes; each note is its own file in `notes/`
- `projects.html`, `courses.html`, `about.html`
- `assets/style.css`: all styling (colours and fonts are at the top)
- `404.html`: shown by GitHub Pages for missing pages

Text with a dashed orange outline (`class="placeholder"`) is placeholder content.
Replace it, remove the `placeholder` class, and delete the "Draft" note at the top of each page.

## Adding a note

1. Copy `notes/first-note.html` to a new file, such as `notes/my-topic.html`.
2. Edit the title, date and text.
3. Add a new `<li>` at the top of the list in `notes.html` (and on `index.html` if you want it on the home page).

## Publishing on GitHub Pages

1. Create a repository named `<your-username>.github.io` (this gives you the address `https://<your-username>.github.io`).
2. Upload these files to the root of the repository.
3. In the repository, open Settings > Pages, set Source to "Deploy from a branch", choose `main` and `/ (root)`, and save.
4. The site goes live within a minute or two.
