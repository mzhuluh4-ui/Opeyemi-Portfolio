# Opeyemi Emmanuel Alowooja — Actor Portfolio

Static portfolio website for **Opeyemi Emmanuel Alowooja** (Actor · Lagos, Nigeria).

## Stack
Pure HTML / CSS / JavaScript — no frameworks, no build step. Ready for GitHub + Render static hosting.

## Pages
| File | Purpose |
| --- | --- |
| `index.html` | Home — hero, story intro, featured films, stats, craft, gallery teaser |
| `about.html` | Full story in four chapters (The Debut, The Craft, The Range, The Grounding) |
| `filmography.html` | Agunbaniro feature, credits wall, 50/50 production spotlight |
| `gallery.html` | Masonry photo gallery with lightbox |

*(No contact/booking page — intentionally omitted per request.)*

## Deploy: GitHub → Render
1. Create a new empty GitHub repository.
2. Copy the **contents** of this folder into the repo root (index.html must sit at the root).
3. Commit and push:
   ```
   git init
   git add .
   git commit -m "Opeyemi Alowooja actor portfolio - initial build"
   git branch -M main
   git remote add origin https://github.com/<username>/<repo-name>.git
   git push -u origin main
   ```
4. On Render: **New → Static Site** → connect the repo.
   - Build Command: *(leave empty)*
   - Publish Directory: `.` (repo root)
5. Deploy — Render gives you a `*.onrender.com` preview URL.

## Notes
- Domain name not yet chosen — sitemap.xml and SEO metadata updates are deferred until the domain is confirmed (robots.txt is in place).
- No contact page or channels (email/Instagram/phone) — omitted intentionally.
- Fonts are loaded from Google Fonts CDN (Fraunces + Outfit) with system fallbacks.

## Local preview
Open `index.html` in any browser, or serve the folder:
```
python3 -m http.server 3000
```
