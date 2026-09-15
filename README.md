# saatvikkher.github.io

Personal academic website. Plain HTML + CSS, no build step.

- `index.html` — the homepage (about, news, publications, experience, teaching, awards).
- `cv/index.html` — embeds `files/cv.pdf`. Replace the PDF to update the CV.
- `assets/style.css` — all styling; theme colors are the variables at the top.
- `images/profile.jpg` — profile photo (keep it around 800 px wide).

Preview locally with `python3 -m http.server 8000` from the repo root, then open <http://localhost:8000>.
Pushing to `master` deploys via GitHub Pages.
