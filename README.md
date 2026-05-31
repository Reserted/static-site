# deserter — portfolio

A clean, minimal personal portfolio (essays + zines). Plain HTML/CSS/JS —
no build step, no dependencies.

```
static site/
├── index.html      ← all the content lives here (edit text directly)
├── styles.css      ← colors, type, layout
├── script.js       ← year + scroll-reveal animation
├── images/         ← your photos & artwork (see images/README.txt)
└── README.md       ← this file
```

## Edit your content

Everything you'd want to change is plain text in **`index.html`**:

- **Name / tagline** — top of the file (`<title>`) and the hero section.
- **About bio** — the `#about` section.
- **Essays** — the `#writing` list. (Links currently point to your Medium
  profile; swap each `href` for the direct article URL when you have it.)
- **Zines** — the `#zines` cards. Duplicate a card to add a work.
- **Contact** — email + links at the bottom.

Colors live at the very top of **`styles.css`** under `:root` (try changing
`--accent`).

## Preview locally

Just open `index.html` in your browser. Or, for a closer-to-real preview:

```bash
# from inside the "static site" folder
python -m http.server 8000
# then visit http://localhost:8000
```

## Deploy on Render (Static Site)

1. Put this folder in a Git repo and push to GitHub/GitLab.
   ```bash
   git init
   git add .
   git commit -m "deserter portfolio"
   git branch -M main
   git remote add origin <your-repo-url>
   git push -u origin main
   ```
2. On Render: **New → Static Site**, connect the repo.
3. Settings:
   - **Build Command:** *(leave empty)*
   - **Publish Directory:** `.`
4. **Create Static Site**. Render gives you a live `*.onrender.com` URL and
   redeploys automatically on every push.

A `render.yaml` is included so Render can configure itself automatically.
