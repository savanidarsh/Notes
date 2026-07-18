# DevOps & Cloud Notes

A collection of curated reference notes for DevOps and Cloud engineering, deployed as a static site on Vercel.

## Notes available

| Topic | Page | Source file |
|-------|------|-------------|
| Git & GitHub | `git.html` | `git-github-notes.md` |
| Docker | `docker.html` | `docker-notes.md` |

- `index.html` — landing page with links to all notes

## Run locally

```bash
python3 -m http.server 8000
```

Then open http://localhost:8000 (opening HTML files directly won't work because of `fetch`).

## Deploy

Push to GitHub, then import the repo on Vercel. No build settings needed (static site).

## Adding more notes

1. Create a new markdown file (e.g. `kubernetes-notes.md`)
2. Duplicate `docker.html` → `kubernetes.html`, change `MD_FILE`, title, branding, and footer
3. Add a card to `index.html`
4. Push to GitHub — Vercel auto-deploys
