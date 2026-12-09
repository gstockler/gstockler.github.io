# Updating the website

Site: https://gstockler.github.io — built with Quarto, published automatically by GitHub Actions.

## Workflow

1. **Get the latest version first**
   ```
   git pull
   ```
2. **Edit** the pages (RStudio or VS Code):
   | What | Where |
   |---|---|
   | Home page | `index.qmd` |
   | Papers & abstracts | `research.qmd` (PDFs go in `files/`) |
   | Running page | `running.qmd` (photos in `images/`) |
   | Menu bar | `_quarto.yml` (`navbar`) |
   | CV | replace the PDF in `files/` and update its name in `_quarto.yml` |
3. **Preview** (optional): in VS Code, open a `.qmd` page and click *Preview*
   (or `Cmd+Shift+K`). The preview refreshes each time you save.
   In RStudio: open the page and click *Render*.
4. **Publish**
   ```
   git add -A
   git commit -m "Describe the change"
   git push
   ```
5. **Check it went live** (about 1–2 minutes):
   ```
   gh run watch
   ```
   or GitHub → *Actions* tab. Green = live; red = nothing changed on the site.

## Good to know

- No token is needed: pushes use the GitHub CLI login (`gh auth status` to check), and the publish step uses GitHub's automatic token.
- Don't add R code blocks to pages: the build no longer installs R.
- Don't commit the `_site/` folder; GitHub builds it.
- If a build fails: `gh run view --log-failed`.
- Files starting with `_` (like this one) are not published.
