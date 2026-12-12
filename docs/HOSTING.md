# Host your portfolio for free

Your site is **static HTML** — no server cost. Pick one option below.

## Option A: GitHub Pages (recommended)

1. Create a GitHub account at [https://github.com](https://github.com) if needed.
2. Use the repository `https://github.com/tejatalasila/venkata-teja-portfolio`.
3. Push this folder:

```powershell
cd C:\Users\talasila\Projects\venkata-teja-portfolio
git add -A
git commit -m "Initial portfolio site"
git remote add origin https://github.com/tejatalasila/venkata-teja-portfolio.git
git push -u origin main
```

4. On GitHub: **Settings → Pages → Build and deployment → Source: Deploy from branch → Branch: `main` / `/ (root)` → Save**.
5. After 1–3 minutes your site is live at:
   - Portfolio: `https://tejatalasila.github.io/venkata-teja-portfolio/`
   - Resume: `https://tejatalasila.github.io/venkata-teja-portfolio/resume.html`

### Custom domain (optional)

Buy a domain (Namecheap, Google Domains, etc.) and add DNS records GitHub shows under **Pages → Custom domain**.

---

## Option B: Cloudflare Pages

1. Push the repo to GitHub (same as above).
2. Sign in at [https://pages.cloudflare.com](https://pages.cloudflare.com).
3. **Create project → Connect GitHub** → select the repo.
4. Build settings: **Framework preset: None**, build command empty, **Output directory: `/`**.
5. Deploy — you get a `*.pages.dev` URL; free custom domain on Cloudflare.

---

## Option C: Vercel or Netlify

Same idea: connect GitHub repo, no build step, publish root folder.

- [https://vercel.com](https://vercel.com)
- [https://www.netlify.com](https://www.netlify.com)

---

## Update your resume PDF

1. Open `resume.html` locally (double-click or serve with any static server).
2. **Ctrl+P** (Print) → **Save as PDF** / **Microsoft Print to PDF**.
3. Use that PDF for job applications in the US, EU, UK, Canada, Australia (one-page version: shrink margins in print dialog if needed).

### Country-specific tips

| Region | Resume tweaks |
|--------|----------------|
| **US / Canada** | Lead with impact bullets; keep 1–2 pages; include phone and email; avoid photo. |
| **UK / EU** | Often 2 pages OK; mention work authorization if applying from India; GDPR: no unnecessary personal data. |
| **Australia** | Similar to UK; emphasize global clients (Telus, TPG, Optus). |
| **Germany** | Optional photo/CV format for some employers; include exact dates (MM/YYYY). |

Keep **LinkedIn** in sync with `resume.html` content.

---

## Local preview

```powershell
cd C:\Users\talasila\Projects\venkata-teja-portfolio
python -m http.server 8080
```

Open [http://localhost:8080](http://localhost:8080).

---

## After you deploy

- Add the live URL to LinkedIn and resume header.
- Share `resume.html` link as `https://your-site/resume.html` for recruiters.