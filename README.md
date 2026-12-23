# Opeyemi Emmanuel Alowooja — Actor Portfolio (SEO-optimised build)

Static portfolio website for **Opeyemi Emmanuel Alowooja** (Actor · Lagos, Nigeria) — wired for the custom domain **alowoojaopeyemi.com** and ready for Google indexing.

## What's in this version (SEO additions)

- **Canonical URLs** — every page points Google to `https://alowoojaopeyemi.com/...` as the one true version.
- **JSON-LD Person schema** — name, profession, nationality, Osun State origin, Lagos base, education (Akwa Ibom State Polytechnic + Nollywood Movie Academy Ibadan), debut (September 2023, Nollywood Arena TV) and portraits. This is what pushes Google toward a Knowledge Panel when someone searches "Opeyemi Emmanuel Alowooja" or "Opeyemi Alowooja".
- **Name-variant coverage** — `alternateName` in the schema lists **Opeyemi Alowooja, Alowooja Opeyemi, Alowooja Emmanuel Opeyemi and Alowooja Emmanuel**, and the same variants appear in page text and sitemap image titles — so searches in any name order can find the site.
- **JSON-LD Movie schema** — Agunbaniro, Oba Ika, Iyan Ogun Odun, 50/50 and Ijangbon Meji are marked up as Nollywood films starring Opeyemi, so his credits surface in search.
- **JSON-LD ImageGallery + ImageObject schema** — every portrait, the Agunbaniro artwork and the 50/50 stills are explicitly tagged, so Google Images can rank his photos for name searches.
- **sitemap.xml** — lists all 4 pages **plus 25 image entries** with descriptive captions (same approach as dalivebeats.com).
- **robots.txt** — invites all crawlers in and points to the sitemap.
- **Open Graph + Twitter card tags** — WhatsApp / Facebook / X link previews show his portrait + name + bio.
- **`max-image-preview:large`** — allows Google to show large image previews.
- **Upgraded alt text** — every photo's alt now carries his full name and film titles.

## Files

```
.
├── index.html          # Home — all core SEO tags + Person schema
├── about.html          # Story in four chapters
├── filmography.html    # Credits wall + Movie schema
├── gallery.html        # Masonry gallery + ImageGallery schema
├── robots.txt          # Points crawlers to the sitemap
├── sitemap.xml         # Pages + every photo with captions
├── .nojekyll           # Bypasses Jekyll processing on GitHub Pages / Render
├── favicon.svg
├── css/style.css
├── js/main.js
└── images/             # 9 compressed photos (portraits, poster, 50/50 stills)
```

*(No contact/booking page — intentionally omitted per request.)*

## Deploy: GitHub → Render

1. Create a new empty GitHub repository.
2. Copy the **contents** of this folder into the repo root (index.html must sit at the root).
3. Commit and push:
   ```
   git init
   git add .
   git commit -m "Opeyemi Alowooja actor portfolio - SEO build for alowoojaopeyemi.com"
   git branch -M main
   git remote add origin https://github.com/<username>/<repo-name>.git
   git push -u origin main
   ```
4. On Render: **New → Static Site** → connect the repo.
   - Build Command: *(leave empty)*
   - Publish Directory: `.` (repo root)
5. Deploy — Render gives you a `*.onrender.com` preview URL first.

## Wire up the domain alowoojaopeyemi.com

1. In Render → your Static Site → **Settings → Custom Domains** → add `alowoojaopeyemi.com` (and `www.alowoojaopeyemi.com`).
2. At your domain registrar (where you bought the name), create the DNS records Render shows you:
   - Apex `alowoojaopeyemi.com` → the A record(s) Render specifies
   - `www` → CNAME to your `*.onrender.com` address
3. Wait for DNS verification (usually minutes to a few hours). Render serves HTTPS automatically.
4. Canonical URLs, sitemap and JSON-LD in this build already point to `https://alowoojaopeyemi.com` — once DNS is live, Google indexes the domain, not the onrender subdomain.

## IMPORTANT — after deploy, do these manual steps to actually appear on Google

### 1. Verify on Google Search Console (5 minutes, free)

1. Go to <https://search.google.com/search-console>
2. Sign in with your Google account → **Add property** → choose **Domain** property → enter `alowoojaopeyemi.com`.
3. Google gives you a **TXT record** — add it in your registrar's DNS settings, then click **Verify**.
   - (Alternative: URL-prefix property + "HTML tag" method — paste the `<meta name="google-site-verification" ...>` tag into `index.html` `<head>`, push, verify. The Domain property is stronger because it covers www and all subdomains.)

### 2. Submit the sitemap (1 minute)

In Search Console → **Sitemaps** → enter `sitemap.xml` → **Submit**. Status should become "Success".

### 3. Request indexing (1 minute — this is the "show up fast" trick)

1. Paste `https://alowoojaopeyemi.com/` in the Search Console top bar → **Request Indexing**.
2. Repeat for `/about.html`, `/filmography.html`, `/gallery.html`.
3. Google usually crawls within 24–48 hours instead of waiting weeks.

### 4. Bing Webmaster Tools (extra reach, 2 minutes)

Go to <https://www.bing.com/webmasters> → import your site straight from Google Search Console. Bing powers Yahoo and DuckDuckGo results too.

### 5. Build backlinks (the main ranking factor)

Get `alowoojaopeyemi.com` linked from other sites — every link tells Google the site matters:
- Film/production house pages, cast pages or press notes for Agunbaniro and 50/50 — ask the producers to credit him with the link.
- Instagram / X / TikTok bios, when those accounts go public.
- YouTube video descriptions of his films or interviews.
- Industry directories (IMDb page → add his official website link; Nollywood databases).
- WhatsApp status / broadcast shares with the link (public pages count when shared on platforms that crawl).

### 6. Get the portraits into Google Images

- The `sitemap.xml` already lists every photo with captions.
- After verification, Search Console → **Indexing → Pages** and the **Image** tab will show what Google picked up.
- Post the same photos with the same name captions on public platforms — Google cross-indexes them.

## Timeline — be realistic

| Step | Time to show results |
| --- | --- |
| Deploy + verify on Search Console | 1 day |
| Submit sitemap + request indexing | 1–3 days for the homepage |
| First appearance for the exact name search | 1–2 weeks |
| Solid ranking for "Opeyemi Emmanuel Alowooja" | 2–4 weeks |
| Portraits showing in Google Images | 2–6 weeks |
| Knowledge Panel (right-side info box) | 1–3 months (needs enough structured data + backlinks) |
| Ranking for film titles ("Agunbaniro cast") | 1–3 months (depends on other pages about the film) |

## Validate the structured data

Paste your live URL into Google's Rich Results test: <https://search.google.com/test/rich-results> — you should see the Person, Movie and ImageGallery data detected. If anything fails, it tells you exactly what to fix.

## Notes

- No contact page or channels (email/Instagram/phone) — omitted intentionally.
- Fonts are loaded from Google Fonts CDN (Fraunces + Outfit) with system fallbacks.
- If the domain ever changes, search for `alowoojaopeyemi.com` in the HTML files, `sitemap.xml` and `robots.txt` and replace.

## Local preview

Open `index.html` in any browser, or serve the folder:
```
python3 -m http.server 3000
```
