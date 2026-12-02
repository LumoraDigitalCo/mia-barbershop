# M.I.A. Barbershop website

A standalone static site built with HTML, CSS, and vanilla JavaScript. No build step, framework, CDN, or tracking. It works directly from `index.html` and can be published on any static host.

## Publish with GitHub Pages

1. Create a GitHub repository and add `index.html`, `styles.css`, `script.js`, and this `README.md` to its root.
2. In the repository, open **Settings → Pages**.
3. Under **Build and deployment**, choose **Deploy from a branch**, select the `main` branch and `/ (root)`, then save.
4. Wait for the Pages deployment to finish. The site will be available at the URL shown in the Pages settings.

## Custom domain

1. Add the domain in **Settings → Pages → Custom domain** and save. GitHub will provide the DNS guidance for the selected domain.
2. At the domain's DNS provider, point the domain to GitHub Pages: for an apex/root domain, add the GitHub Pages `A` records; for a subdomain such as `www`, add a `CNAME` to the repository's GitHub Pages hostname. Use the exact current record values from GitHub's Pages documentation/settings.
3. Allow DNS to propagate, then enable **Enforce HTTPS** in Pages settings when it becomes available.

## Edit business details

- **Hours:** Edit the three rows inside `.hours-list` in `index.html`. There is an owner-edit comment directly above them. The Saturday row currently uses 9:00am–6:00pm.
- **Prices:** Edit the service cards in the `#services` section of `index.html`. Prices are identified on the page as individual barber rates that may vary by barber.
- Address, phone, booking URL, barbers, and business details are also in `index.html`.
