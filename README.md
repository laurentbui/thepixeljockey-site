# thepixeljockey.cloud

Static website for **Bui AA** (`com.buiaa.bridge`) by **The Pixel Jockey**, ready for **Porkbun Static Hosting** via GitHub.

## Pages
- `/` (`index.html`) — Bui AA MINI Cooper Android Auto home page, compatibility table, comparison & Free Preview disclosure
- `/mini-cooper-android-auto.html` (also `/mini-cooper-android-auto/`) — Dedicated SEO/SEM MINI Cooper (2019–2024 F54/F55/F56/F57/F60/Cooper SE) compatibility & MMI-box comparison page
- `/privacy.html` (also `/privacy/` and `/privacy-policy.html`) — Google Play Privacy Policy
- `/support.html` (also `/support/`) — Setup guide, FAQ & diagnostic log instructions (`thepixeljockey@proton.me`)
- `/changelog.html` (also `/changelog/`) — Complete release history and changelogs (v1.0.8 – v1.1.27)
- `/terms.html` (also `/terms/`) — Terms of Use & Free Preview terms
- `/llms.txt`, `/llms-full.txt`, and `/geo/*.md` — Structured Markdown knowledge base for LLM / GEO discovery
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
