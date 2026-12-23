# Jumamosi Teatro

Static website for **Jumamosi Teatro**, built with Jekyll and hosted on GitHub Pages at <https://jumamositeatro.github.io>.

## Local Development

Install dependencies (first time):

```bash
bundle install
```

Run the local server with live reload:

```bash
./run.sh
```

Build the production site into `_site/`:

```bash
JEKYLL_ENV=production bundle exec jekyll build
```

## Content Structure

* `_data/plays.yml`: Play details (header, ticket button, gallery, synopsis, reviews, cast, crew, and optional Open Graph `preview` overrides).
* `_data/cvs.yml`: Company members and actors shown on `nosotros.md` (`type: socio`) and `actrices.md`.
* `_data/navigation.yml`: Top navigation menu items and dropdowns.
* `_data/sitetext.yml`: Localized UI copy (contact form, footer social links).
* `_layouts/`: Page layouts (`play.html`, `jumamosi.html`, `cvs.html`, `page.html`, `video.html`, `default.html`).
* `assets/css/agency.scss`: Theme entry point and per-play custom styles.

## Adding or Updating a Play

1. Add the play entry under a new key (e.g., `miobra`) in `_data/plays.yml`.
2. Create a page file at the repository root (e.g., `miobra.md`):

   ```yaml
   ---
   layout: play
   playId: miobra
   class: miobra
   ---
   ```

3. Add its background/header styling under `body.miobra` in `assets/css/agency.scss`.
4. Add the page to `_data/navigation.yml` (and update `index.md` if it should be the homepage play).
   * If `index.md` mirrors a play page (e.g., `desconectados.md`), set `canonical: /` and `sitemap: false` on the duplicate page; remove them when `index.md` changes.

## Image Guidelines

Please optimize images before committing so the site stays fast on mobile and keeps repository size small:

* **Gallery photos**: max width `1600px`, JPEG quality ~80–85% (target `< 300 KB`).
* **Posters & headers**: max width `1600px` (target `< 400 KB`).
* **Cast/crew portraits**: square or portrait crop, ~`600x600px` (target `< 100 KB`).
* **Title PNGs**: trim transparent margins and compress (or export as WebP).
* Avoid committing unused drafts or camera originals; remove old images when replacing them.

## Unlisted Video Redirects

Pages under `video/` use `layout: video` and are automatically excluded from `sitemap.xml` (via `_config.yml` `defaults`) and marked `noindex, nofollow`.
