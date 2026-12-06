# GitHub Pages setup — readykit.com.au

## Step 1 — Create a new GitHub repo

1. Go to github.com → New repository
2. Name: `readykit-site` (or any name, doesn't matter)
3. Visibility: **Public** (required for free GitHub Pages)
4. Leave everything else as default → Create repository

## Step 2 — Push these website files

On your local machine, inside this `website/` folder:

```bash
cd /path/to/launch-kit/website
git init
git add .
git commit -m "Initial site"
git remote add origin git@github.com:SujanSharma07/readykit-site.git
git push -u origin main
```

## Step 3 — Enable GitHub Pages

1. Go to your new repo on GitHub → Settings → Pages
2. Source: **Deploy from a branch**
3. Branch: `main` / `/ (root)` → Save
4. GitHub will show a URL like `https://SujanSharma07.github.io/readykit-site/`

## Step 4 — Add custom domain in GitHub

1. Still in Settings → Pages
2. Custom domain: type `readykit.com.au` → Save
3. This creates the `CNAME` file automatically (already in this folder)
4. Wait a few minutes; GitHub will verify DNS

## Step 5 — DNS records in VentraIP

Log in to VentraIP → My Domains → readykit.com.au → Manage DNS

Add these 4 A records (GitHub Pages IPs):

| Type | Host | Value           | TTL  |
|------|------|-----------------|------|
| A    | @    | 185.199.108.153 | 3600 |
| A    | @    | 185.199.109.153 | 3600 |
| A    | @    | 185.199.110.153 | 3600 |
| A    | @    | 185.199.111.153 | 3600 |

Add this CNAME for `www`:

| Type  | Host | Value                        | TTL  |
|-------|------|------------------------------|------|
| CNAME | www  | SujanSharma07.github.io      | 3600 |

## Step 6 — Enable HTTPS

Back in GitHub → Settings → Pages → tick **Enforce HTTPS** (available after DNS propagates, ~10 min to 48 hours).

## Done

Site live at https://readykit.com.au
