# Mum's Websites - Master Guide

## Overview
Ursula West has 4 websites, all hosted for free on GitHub Pages with Cloudflare DNS. Each site is a static HTML website in its own GitHub repository.

## The 4 Websites

| Website | What It Is | GitHub Repo | Cloudflare Zone ID |
|---------|-----------|-------------|-------------------|
| [bookpeg.com](https://www.bookpeg.com) | Children's stories and creative writing | `tommywun/bookpeg-website` | `ab0416fc21b87a6ec8eb4fbc1bd83f18` |
| [thelongarmofthelord.com](https://www.thelongarmofthelord.com) | Autobiography - "The Long Arm of the Lord" (25 chapters + art gallery) | `tommywun/thelongarmofthelord-website` | `036378c00855d9a80cfe2217949ec0ca` |
| [ursulawest.com](https://ursulawest.com) | Author website with 15 stories + downloadable books (PDF/EPUB/MOBI) | `tommywun/ursulawest-website` | `da6e498f0bafc8f88a55ebd52ce4805f` |
| [visitpietrelcina.com](https://www.visitpietrelcina.com) | Guide to Pietrelcina, Italy (Padre Pio's birthplace) - 59 pages, accommodation, restaurants, meditations | `tommywun/visitpietrelcina-website` | `b8f9867051c609bd53a00459db4a257e` |

## How It All Works

```
User visits bookpeg.com
        ↓
Cloudflare DNS (free) → resolves domain → GitHub Pages (free)
        ↓
GitHub serves the static HTML files from the repo
```

- **Domains**: Registered at GoDaddy (nameservers point to Cloudflare)
- **DNS**: Cloudflare free plan (dean.ns.cloudflare.com, jule.ns.cloudflare.com)
- **Hosting**: GitHub Pages (static files served from each repo's `main` branch)
- **Cost**: £0/month (was ~$12/month on GreenGeeks)
- **Cloudflare Account ID**: `8258a1fdf539f95d62ce9f567a16f858`

## How to Edit a Website

1. Clone the repo: `git clone https://github.com/tommywun/REPO-NAME.git`
2. Edit the HTML/CSS files
3. Commit and push:
   ```
   git add .
   git commit -m "description of change"
   git push
   ```
4. Site updates automatically in ~1 minute

## File Structure (same pattern for all 4 sites)

```
REPO/
├── index.html              ← Homepage
├── CNAME                   ← Domain mapping (DO NOT DELETE)
├── CLAUDE.md               ← Site-specific documentation
├── robots.txt              ← Search engine instructions
├── 404.html                ← Custom "page not found" page
├── page-name/
│   └── index.html          ← Content pages
└── wp-content/
    ├── uploads/             ← Images, PDFs, EPUBs, MOBIs
    ├── themes/              ← CSS, JS, fonts (styling)
    └── plugins/             ← Plugin CSS/JS
```

## Important Files - DO NOT DELETE
- `CNAME` - Maps the domain to the GitHub repo. Deleting it breaks the site.
- `wp-content/uploads/` - All images and downloadable files
- `index.html` at root - The homepage

## Security Configuration (Cloudflare)
All 4 sites have these security settings applied:
- SSL/TLS: Full encryption
- Always Use HTTPS (HTTP automatically redirects to HTTPS)
- HSTS enabled (1 year, includeSubDomains)
- Minimum TLS version: 1.2
- Automatic HTTPS Rewrites
- Browser Integrity Check
- Email Address Obfuscation
- Hotlink Protection

## Backups
- Raw WordPress scrapes preserved at `~/mum-sites/DOMAIN/raw/`
- Clean static files at `~/mum-sites/DOMAIN/clean/` (= what's in the repos)
- Wayback Machine has snapshots of all 4 sites (web.archive.org)

## Transfer Checklist (When Mum Gets Her Own Accounts)

### Step 1: Mum creates accounts
- [ ] Create a free GitHub account at github.com
- [ ] Create a free Cloudflare account at cloudflare.com

### Step 2: Transfer GitHub repos (30 seconds each, zero downtime)
For each of the 4 repos:
1. Go to repo Settings > General > Danger Zone > Transfer repository
2. Enter mum's GitHub username
3. Mum accepts the transfer

### Step 3: Transfer Cloudflare domains
1. Tom removes domains from his Cloudflare account
2. Mum adds each domain to her Cloudflare (free plan)
3. Cloudflare auto-scans DNS records - verify they match:
   - 4x A records: @ → 185.199.108.153, .109., .110., .111.
   - CNAME: www → MUM-USERNAME.github.io
4. Re-apply security settings (SSL Full, HSTS, etc.)

### Step 4: Update GoDaddy nameservers
1. Log into GoDaddy for each domain
2. Change nameservers to mum's new Cloudflare nameservers
3. Wait for propagation (1-8 hours)

### Step 5: Verify
- [ ] All 4 sites load correctly on HTTPS
- [ ] All images display
- [ ] SSL certificates are valid

## Troubleshooting

**Site not loading after DNS change:**
→ Wait 1-8 hours for DNS propagation. Check with `dig DOMAIN +short`.

**SSL certificate not working:**
→ Make sure Cloudflare DNS records are set to "DNS only" (grey cloud). GitHub needs to see the real DNS to issue certs. After cert is issued, switch to "Proxied" (orange cloud).

**404 errors on pages:**
→ Check that the page's `index.html` exists in the correct directory in the repo.

**Images not showing:**
→ Check that the image file exists in `wp-content/uploads/` and the HTML `src` attribute points to the correct path.

**Need to revert a change:**
→ `git log` to see recent commits, `git revert HEAD` to undo the last change.
