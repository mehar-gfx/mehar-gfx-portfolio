# MEHAR GFX Portfolio

A responsive graphic design and video editing portfolio with a private content dashboard. The public site has no contact form. Contact buttons appear after you add your details.

## What’s included

- Public portfolio at `/` with category filters and responsive layouts
- Admin at `/admin.html` for projects, services, About, contact links, CV URL and site settings
- One-time first-admin setup at `/setup.html`
- Cloudflare Pages Functions API backed by D1
- PBKDF2 password hashing, expiring server-side sessions, HttpOnly/Secure/SameSite cookies, login throttling and server-side authorization
- D1 schema migration under `migrations/`
- No committed passwords, API keys or database secrets

The public demo imagery is illustrative and should be replaced with your real work. No experience, client names, awards or personal history are invented. The site starts without contact details or a CV until you add them.

## Before publishing

You can send me any of these to personalize the site. They are optional; the Admin Dashboard can also be used later:

- Google Drive folder links for portfolio categories or individual projects. Set access to “Anyone with the link can view.” For images shown directly on the page, a direct image URL works best; Drive links are supported as project destinations.
- Your WhatsApp link or number, email address, LinkedIn and Instagram URLs
- A short bio, profile photo URL, skills, and a PDF CV URL
- Real project titles, categories, descriptions, thumbnail URLs and optional Drive links

Do not send passwords, setup keys, or other secrets in chat.

## Publish without using a terminal

### 1. Make a GitHub repository

1. Visit [github.com](https://github.com/) and create a free account or sign in.
2. Choose **New repository**, name it `mehar-gfx-portfolio`, and make it private or public.
3. Upload the contents of this project using **Add file → Upload files**. Upload the `public`, `functions`, and `migrations` folders and the files `.gitignore`, `wrangler.toml`, `README.md`, and `.env.example`.
4. Never upload `.dev.vars`, `.env`, passwords, setup keys or Cloudflare secrets. The `.gitignore` is included to help keep local secrets out.

### 2. Create the Cloudflare Pages site

1. Create/sign into a free account at [Cloudflare](https://dash.cloudflare.com/).
2. Open **Workers & Pages → Create application → Pages → Connect to Git** and choose your GitHub repository.
3. For the build settings, leave **Build command** blank and set **Build output directory** to `public`. The project is plain HTML/CSS/JavaScript, so it has no package installation or build step.
4. Save and deploy. Cloudflare will give you a free `*.pages.dev` address. GitHub commits will deploy automatically.

### 3. Create D1 and connect it

1. In Cloudflare, open **Storage & databases → D1 SQL Database → Create database**. Name it `mehar-gfx-content`.
2. Open the database and choose **Import / Execute SQL**. Paste and run the contents of `migrations/0001_initial.sql`.
3. Open the Pages project’s **Settings → Bindings → Add → D1 database**. Use the variable name `DB` and select the database you created. Save and redeploy.
4. The binding name must be exactly `DB`; no database ID needs to be added to the code because the binding is connected in the Cloudflare dashboard.

### 4. Set secrets and create your admin

1. In the Pages project, open **Settings → Variables and Secrets** and add two encrypted secrets: `ADMIN_SETUP_KEY` and `SESSION_PEPPER`. Make each a different long random value. Do not put their values in GitHub.
2. Redeploy after adding the secrets.
3. Visit `https://YOUR-SITE.pages.dev/setup.html`, enter the setup key, your admin email and a strong password of at least 14 characters. This setup endpoint permits only one administrator and refuses setup after the first account exists.
4. Sign in at `https://YOUR-SITE.pages.dev/admin.html`.

### 5. Add your work

In Admin, add projects and services, fill in About and contact details, and paste a public PDF URL for your CV. Provide a publicly viewable image URL for each thumbnail. You can add a Google Drive folder or project link as the project destination. Keep Drive sharing limited to files you intend to make public.

## Cloudflare details

- Pages build output: `public` (no build command)
- Pages Function source: `functions/api/[[path]].js`
- D1 binding: `DB`
- Secrets: `ADMIN_SETUP_KEY`, `SESSION_PEPPER`
- D1 migration: `migrations/0001_initial.sql`
- No R2 bucket is required; files are referenced by URL. Direct upload storage can be added later with Cloudflare R2.

## Updating the site

Edit content from `/admin.html`. For code changes, update files in GitHub and Cloudflare will build a new deployment. Keep both secrets configured; active sessions depend on `SESSION_PEPPER`.

## Current limits to know

- This site does not upload images or PDFs; it stores their URLs. R2 is optional and not configured.
- Only one administrator account is intentionally supported; there is no public registration or password-reset screen.
- The setup key is checked server-side and setup closes automatically after the first admin is created. Keep the setup key private until then.
- Local preview does not provide the production D1 database unless Wrangler is configured locally. Cloudflare’s deployed site is the intended full-stack target.

## Cloudflare references

- [Pages Functions bindings](https://developers.cloudflare.com/pages/functions/bindings/)
- [D1 with Pages Functions](https://developers.cloudflare.com/d1/best-practices/use-d1-from-pages/)
- [Pages Git integration](https://developers.cloudflare.com/pages/get-started/git-integration/)
