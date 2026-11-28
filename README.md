# CCxC — Foundation Experience (Interactive Demo)

This refreshed version adds a more immersive editorial homepage, interactive lens selector, ecosystem graphic, responsive layout, record search/filter, modal record details, and scroll-progress feedback. The field dashboard remains included.

## Deploy (GitHub Pages — free)
1. Download and unzip this package.
2. Sign in or create an account at https://github.com.
3. Create a **public** repository (for example `ccxc`).
4. Upload the files in this folder to the repository root. Ensure `index.html` is at the root (not inside an additional folder).
5. In the repository, open **Settings → Pages**.
6. Under Build and deployment, select **Deploy from a branch**, branch `main`, folder `/ (root)`, and Save.
7. Wait a few minutes. GitHub will display the website address.
8. Dashboard is at `/dashboard.html` on that published site.

## What's included
- `index.html` — interactive public-facing platform.
- `styles.css` — responsive visual system.
- `site.js` — lens interactions, records, filtering, modals.
- `dashboard.html` + `dashboard.js` — local field dashboard.

## Important limitations
This is a static prototype, not a production CMS or secure database. Dashboard data is stored in local browser storage and does not automatically sync between browsers, devices, or the deployed public website. Do not put confidential data in it. Sample records on the public site are clearly marked illustrative; they are not real reporting. The website is not yet connected to a backend, analytics, a live ecosystem map, or user accounts.

## Optional deploy alternative
Netlify's manual deploy is also possible: https://app.netlify.com/drop — drag the extracted folder into the deploy area (availability/interface may vary).
