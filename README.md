# Inbal Lavi · Portfolio

Personal portfolio of Inbal Lavi, game developer and technical artist: games, animation films, resume and contact.

**Live site:** https://inbal-lavi5.github.io/portfolio/

## Structure

```
index.html            the whole site (HTML, CSS and script in one file)
assets/avatar.png     pixel-art avatar
assets/nocturnal-cacti.jpg
assets/Inbal-Lavi-CV.pdf
.github/workflows/    deploys to GitHub Pages on every push to main
```

## Editing content

All content lives in data lists near the top of the `<script>` in `index.html`:

- `projects` holds games and animation films. `kind` is `game` or `animation`.
  - `video` takes a Vimeo, Google Drive or YouTube link and plays it embedded in the project window. Drive files must be shared as "Anyone with the link", and Vimeo videos must allow embedding.
  - `cover` takes an image path or URL. If it fails to load, a drawn cover in the project's colours is shown instead.
- `experience`, `education` and `skills` fill the Resume section.

To update the CV download, replace `assets/Inbal-Lavi-CV.pdf`.
