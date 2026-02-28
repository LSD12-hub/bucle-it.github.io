# Bucle — Local development & deployment

This repository is a small static site. The following steps explain how to run it locally and deploy to common static hosts.

Prerequisites
- A modern browser
- [Optional] Python 3 or Node.js for a simple local server

Run locally (recommended, quick)

1) Using Python 3 (works on Windows/macOS/Linux):

```bash
cd path/to/repo
python -m http.server 8000
# open http://localhost:8000 in your browser
```

2) Using Node (http-server):

```bash
npm install -g http-server
cd path/to/repo
http-server -p 8000
# open http://localhost:8000
```

3) VS Code Live Server extension

- Open the folder in VS Code and start Live Server (right-click `index.html` → "Open with Live Server").

Files of interest
- `index.html` — main page
- `styles.css` — styling
- `script.js` — client-side JS
- `assets/images/` — team avatar SVGs

Run locally with Node (built-in)

1) From the project root run:

```bash
node server.js
# open http://localhost:8000
```

Run locally with Node (using http-server)

```bash
npx http-server -p 8000
# or install globally: npm install -g http-server
# open http://localhost:8000
```

Deploy to GitHub Pages

1) Create a GitHub repo and push the files.
2) In the repository settings → Pages, select branch `main` (or `gh-pages`) and root directory `/`.
3) Save and wait a few minutes for the site URL.

Deploy to Netlify

1) Sign in to Netlify and choose "New site from Git".
2) Select your repo and the branch to deploy. No build command is required for static HTML.
3) Set publish directory to `/` and deploy.

Deploy to Vercel

1) Sign in to Vercel and import the repo.
2) Choose "Other" or static deployment; there is no build command for this static folder.

Notes
- To update a team photo, replace the matching file in `assets/images/` with the actual image and keep the filename.
- If you prefer PNG/JPG photos, update the `src` attribute in `index.html` accordingly and ensure images are saved under `assets/images/`.
- If one HTTPS host (for example GitHub Pages, Netlify, or Vercel) does not display the images correctly (this can happen due to filename encoding, spaces in filenames, or caching), try another host — switching between Netlify, Vercel, and GitHub Pages usually resolves such display issues.


If you'd like, I can add a small `package.json` and local `start` script next. 
