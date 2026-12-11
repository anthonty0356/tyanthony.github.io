# Ty Anthony — Portfolio Site

A single self-contained static site (`index.html` + `assets/`). No build step, no dependencies to install — just files.

## How to host it for free on GitHub Pages

1. **Create a GitHub account** if you don't have one, at github.com.
2. **Create a new repository.** Click the "+" in the top right → "New repository". Name it anything, e.g. `portfolio`. Keep it Public. Don't add a README (you already have one).
3. **Upload these files.** On your new repo's page, click "Add file" → "Upload files", then drag in everything from this folder (`index.html`, the `assets` folder, this `README.md`). Commit the changes.
4. **Turn on Pages.** Go to the repo's Settings tab → Pages (left sidebar). Under "Build and deployment", set Source to "Deploy from a branch", Branch to `main` (or `master`) and folder to `/ (root)`. Save.
5. **Wait about a minute**, then refresh that Pages settings screen — it'll show your live URL, something like:
   `https://<your-github-username>.github.io/portfolio/`

That URL is yours to submit for the Canvas assignment. No "claude" anywhere in it.

### Updating the site later
Any time you want to change something, edit `index.html` directly (it's plain HTML/CSS/JS, well-commented) or swap a file in `assets/`, then re-upload/commit through GitHub's web interface ("Add file" → "Upload files" again, overwrite). The live site updates within a minute or two of a commit.

### Alternative: Netlify (even faster, no GitHub needed)
Go to netlify.com, drag this whole folder onto the "deploy manually" drop zone on their dashboard. It's live instantly at a URL like `yoursite.netlify.app`. You can rename the subdomain in the site settings.

## What's placeholder / still needs your input
- **Short-Form Video Advertising** project card (Portfolio section) — still just a title card image; add the actual video file or a link if you want it playable.

Everything else (bio, experience timeline, skills, resume, the Detroit Clutch and Arcy Drive slide decks, Sound Body & Mind poster, writing samples, interests gallery, contact info) is built from your real content and is current as of this export.
