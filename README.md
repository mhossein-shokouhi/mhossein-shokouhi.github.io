# Personal Website (GitHub Pages)

A personal portfolio site based on the [iPortfolio](https://bootstrapmade.com/iportfolio-bootstrap-portfolio-websites-template/) template.

## Contents

- **index.html** – Home (About, Research Interests, News)
- **experience.html** – Education, Research, Work, and Teaching experience
- **publications.html** – Publications list
- **contact.html** – Contact info and form (Web3Forms)
- **assets/** – CSS, JS, images, and vendor libraries (Bootstrap, AOS, etc.)

## Deploy to GitHub Pages

1. Create a repository named **`mhossein-shokouhi.github.io`** on GitHub (must match your username).
   - Go to [github.com/new](https://github.com/new).
   - Repository name: `mhossein-shokouhi.github.io`
   - Choose **Public**, leave "Add a README" **unchecked**, then **Create repository**.

2. In your project folder, run:
   ```bash
   cd "/Users/donken/Library/CloudStorage/OneDrive-UBC/Personal Webpage"
   git init
   git add .
   git commit -m "Initial commit"
   git branch -M main
   git remote add origin https://github.com/mhossein-shokouhi/mhossein-shokouhi.github.io.git
   git push -u origin main
   ```
   (When prompted, sign in to GitHub or use a [Personal Access Token](https://github.com/settings/tokens) if you use 2FA.)

3. Turn on GitHub Pages: in the repo go to **Settings → Pages**. Under **Source**, choose **Deploy from a branch**. Branch: **main**, folder: **/ (root)**. Click **Save**.

4. Your site will be live at **https://mhossein-shokouhi.github.io** in a few minutes.

## Personalize

- **Title & name**: Edit `<title>` and header text in all `.html` files.
- **Profile photo**: Replace `assets/MHSH.jpg` (sidebar).
- **Favicon**: Replace `assets/img/MHSH.ico` and update the favicon `<link>` tags in each HTML file.
- **Links**: Update email, GitHub, LinkedIn, CV link in the header of each page.
- **Content**: Edit the About, News, Publications, Experience, and Contact sections in the corresponding HTML files.
- **(Optional) Skill graph**: To add the interactive skill graph, add a `<div id="skill-graph">` to index.html, load vis.js, and edit the nodes/edges in `assets/js/main.js` to match your skills.

## Local preview

Open `index.html` in a browser, or use a local server:

```bash
python3 -m http.server 8000
```

Then visit http://localhost:8000
