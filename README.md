# MEHAR GFX Portfolio

A responsive, static graphic design and video editing portfolio. The public site uses HTML, CSS, and vanilla JavaScript and is published from `/docs` on GitHub Pages.

## Preview locally

Open `docs/index.html` in a browser, or serve the `docs/` directory with any simple static file server. No package installation, database, API, secrets, or build command is required.

## Publish with GitHub Pages

1. Open the repository on GitHub and go to **Settings → Pages**.
2. Under **Build and deployment**, select **Deploy from a branch**.
3. Select branch **main** and folder **/docs**, then save.
4. GitHub Pages will publish the portfolio at <https://mehar-gfx.github.io/mehar-gfx-portfolio/>.

The `docs/` directory contains the complete site and `.nojekyll` marker. Asset paths are relative so they work under the project-site URL.

## Portfolio content and contact links

The repository contains the original static sample projects and copy. Sample artwork and project titles are explicitly identified as illustrative placeholders; replace them with your own work before presenting them as client projects. Contact buttons and the CV download remain hidden until real details or files are added to `app.js`.

The former Admin Dashboard stored editable content in a database. GitHub Pages does not run that backend, and this repository does not include an export of that database content. Any projects, contact details, or CV added only to that database must be exported and copied into the static content before they can appear here. The portfolio does not make API calls or store credentials.