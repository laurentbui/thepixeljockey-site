# thepixeljockey.cloud

Static website for **Bui AA** (`com.buiaa.bridge`) by **The Pixel Jockey**, ready for **Porkbun Static Hosting** via GitHub.

## Pages
- `/` (`index.html`) — Bui AA product page & Free Preview disclosure
- `/privacy.html` (also `/privacy/` and `/privacy-policy.html`) — Google Play Privacy Policy
- `/support.html` (also `/support/`) — Setup guide, FAQ & diagnostic log instructions (`thepixeljockey@proton.me`)
- `/changelog.html` (also `/changelog/`) — Complete release history and changelogs (v1.0.8 – v1.1.15)
- `/terms.html` (also `/terms/`) — Terms of Use & Free Preview terms
- `/404.html`, `/robots.txt`, `/sitemap.xml`

## Deploy to Porkbun Static Hosting (via GitHub)
1. Create a new GitHub repository (e.g., `thepixeljockey-site`).
2. Push this folder to `main`:
   ```bash
   git remote add origin https://github.com/laurentbui/thepixeljockey-site.git
   git push -u origin main
   ```
3. In **Porkbun -> Static Hosting** for `thepixeljockey.cloud`:
   - Connect your GitHub account and select `thepixeljockey-site` (`main` branch).
   - Leave **Build Command** empty (pure static HTML/CSS — zero build needed).
   - Set **Publish / Root Directory** to `/` (or `.`).
4. Paste these URLs into **Google Play Console**:
   - **Privacy Policy URL:** `https://thepixeljockey.cloud/privacy.html`
   - **Website:** `https://thepixeljockey.cloud`
   - **Developer Support Email:** `thepixeljockey@proton.me`
