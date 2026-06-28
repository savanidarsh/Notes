# Git & GitHub Notes

Reference notes for Git and GitHub, rendered as a static site.

- `git-github-notes.md` — the notes content (edit this to update the site)
- `index.html` — renders the markdown in the browser

## Run locally
```
python3 -m http.server 8000
```
Then open http://localhost:8000 (opening index.html directly won't work because of `fetch`).

## Deploy
Push to GitHub, then import the repo on Vercel. No build settings needed (static site).
