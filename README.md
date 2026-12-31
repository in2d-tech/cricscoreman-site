# IN²D Tech — Static Website (`cricscoreman-site`)

Public static website for **IN²D Tech** (landing page and Privacy Policy including the **Cric Score Man** Android application addendum), designed for **GitHub Pages**, **Google Cloud OAuth Branding**, and **Google Play Store** compliance.

## Pages
- `index.html` — IN²D Tech organization landing page
- `privacy-policy.html` — General IN²D Tech Privacy Policy + Cric Score Man (`in.in2d.android.cricscoreman`) addendum
- `terms-of-service.html` — General IN²D Tech Terms of Service + Cric Score Man addendum
- `styles.css` — Shared responsive stylesheet
- `favicon.svg` — Brand emblem favicon
- `.nojekyll` — Ensures GitHub Pages serves static assets directly without Jekyll processing

## GitHub Pages Deployment
1. Push this repository to GitHub (for example, `in2d-tech/cricscoreman-site`) as a **public** repository.
2. In GitHub: **Settings -> Pages -> Build and deployment**:
   - **Source:** `Deploy from a branch`
   - **Branch:** `main`
   - **Folder:** `/ (root)`
3. Once published, your URLs will be:
   - **Homepage URL:** `https://in2d-tech.github.io/cricscoreman-site/`
   - **Privacy Policy URL:** `https://in2d-tech.github.io/cricscoreman-site/privacy-policy.html`
   - **Terms of Service URL:** `https://in2d-tech.github.io/cricscoreman-site/terms-of-service.html`
   - **Authorized Domain (Google Auth Platform):** `in2d-tech.github.io`
