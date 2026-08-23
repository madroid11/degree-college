# Government Degree Boys & Girls College, Quaidabad — Website

A static, dependency-free website (plain HTML/CSS/JS) for Government Degree Boys & Girls College,
Quaidabad, Jogi Mor, Karachi. Built to deploy on Vercel with zero configuration.

## Structure

```
index.html          Main page (all sections)
css/styles.css       Styling
js/script.js         Nav toggle, gallery filter, lightbox, scroll reveal
images/               Optimized/renamed site images
  principal.jpg              Principal's photo
  orientation-*.jpg          Guest lecture / orientation photos
  assembly-*.jpg             Morning assembly / investiture ceremony
  plantation-*.jpg           Tree plantation drive
  independence-*.jpg         Independence Day celebrations
vercel.json           Clean URLs + image caching headers
```

The original WhatsApp export photos and `principal.jpeg` are kept in the project root for reference
but excluded from deployment via `.vercelignore` — the site only uses the copies inside `images/`.

## Deploy to Vercel

**Option A — Vercel CLI**
```bash
npm i -g vercel
cd /home/aifactor/Documents/Projects/shehbaz
vercel        # follow prompts, choose "no framework / other"
vercel --prod # deploy to production once you're happy
```

**Option B — Vercel Dashboard**
1. Push this folder to a GitHub repo.
2. On vercel.com → **Add New Project** → import the repo.
3. Framework preset: **Other** (no build command / output directory needed).
4. Click **Deploy**.

No build step, environment variables, or backend are required — it's a static site.

## Things to update before going live

- **Contact section** (`#contact` in `index.html`): add the college's real phone number and
  email address — currently only the address and a Google Maps embed are included.
- **Programs section**: confirm the exact Intermediate/Degree programs, admission criteria and
  fee details with the college office and update the copy accordingly.
- **Principal's Message** and **Vision & Mission**: drafted text — feel free to replace with the
  Principal's own wording if you'd like it word-for-word.
