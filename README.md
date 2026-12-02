# M.I.A. Barbershop website

Standalone static site using HTML, CSS, and vanilla JavaScript. No build step, framework, CDN, or tracking. `index.html` also works when opened directly as a file.

## Publish on GitHub Pages

1. Create a GitHub repository and add `index.html`, `styles.css`, `script.js`, and this `README.md` to its root.
2. Open **Settings → Pages**. Under **Build and deployment**, select **Deploy from a branch**, choose the `main` branch and `/ (root)`, then save.
3. When deployment finishes, use the published URL shown on the Pages settings screen.

## Custom domain

1. Add the domain under **Settings → Pages → Custom domain**.
2. At your DNS provider, use the exact GitHub Pages DNS record values for an apex domain (`A` records) or subdomain (`CNAME`). GitHub's Pages documentation/settings lists the current values.
3. After DNS propagates, enable **Enforce HTTPS** in Pages settings when available.

## Owner editing guide

- **Hours:** In `index.html`, edit the `.hours-list` rows; the owner-edit comment directly above identifies the location. The matching structured-data hours are in the `application/ld+json` block near the top and should be updated too.
- **Prices:** Edit the grouped `.service-row` entries in `#services`. Every listed price is labeled as a per-barber rate.
- **Fresh Cuts photos:** In `#gallery`, replace each `.cut-photo` background with a relative-path image or add an `<img>` with descriptive `alt` text. The exact gallery edit-point comment sits directly above the cards. Keep filenames and paths relative (for example, `images/cut-one.jpg`) so the page works on file and static hosting.
- Address, phone, booking URL, barber names, rating, and review text are in `index.html`.
