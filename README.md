# Akshay’s Digital Forest (akshaysdigitalforest.in): how to put the site live

Total cost: ₹0 a month. The only bill is your yearly GoDaddy domain renewal.
Setup takes about an hour, plus up to 24 hours for the domain to start working.

## What's in this folder

| File | What it is |
|---|---|
| `index.html` | The whole website (one page, no build step) |
| `404.html` | "Page not found" page |
| `assets/favicon.svg`, `assets/apple-touch-icon.png` | Browser tab and phone home-screen icons |
| `assets/logo-mark.svg` | The tree mark, used on the 404 page |
| `assets/og-image.png` | Picture shown when the link is shared on LinkedIn or WhatsApp |
| `CNAME` | Tells GitHub Pages your domain name |
| `.nojekyll` | Tells GitHub to serve the files as they are |
| `robots.txt`, `sitemap.xml` | Help Google find the site |

## Step 1. Connect the contact form (Web3Forms, free)

Free plan: 250 messages a month, spam protection included (checked on web3forms.com/pricing, Dec 2026).

1. Go to web3forms.com and create your free access key with the Gmail address you want leads sent to.
2. Copy the access key it emails you.
3. Open `index.html`, find `YOUR_WEB3FORMS_ACCESS_KEY` and replace it with your key.

The key is safe to put in the page; it only lets people send messages to you.
Until you add it, the form shows "The contact form is not connected yet."

## Step 2. Put the site on GitHub Pages (free)

1. Sign in to GitHub (or create a free account).
2. Create a new **public** repository, for example `akshaysdigitalforest-site`.
   (GitHub Free only serves Pages from public repos. Nothing private is in these files.)
3. Click **Add file > Upload files** and drag in everything from this folder,
   including `CNAME`, `.nojekyll` and the `assets` folder. Commit.
4. Go to **Settings > Pages**. Under "Build and deployment", choose
   **Deploy from a branch**, branch `main`, folder `/ (root)`. Save.
5. After a minute the site is at `https://<your-username>.github.io/akshaysdigitalforest-site/`.

Recommended before Step 3: verify the domain in GitHub
(**Profile Settings > Pages > Add a domain**). GitHub gives you a TXT record to add in GoDaddy.
This stops anyone else from using your domain on GitHub.

## Step 3. Point your GoDaddy domain at the site

1. In the repo, **Settings > Pages > Custom domain**: type `akshaysdigitalforest.in` and Save.
   (Do this before the DNS step.)
2. In GoDaddy: **My Products > akshaysdigitalforest.in > DNS** (Manage DNS).
3. Delete GoDaddy's default **A** record for `@` (the "Parked" one) and any **Forwarding** set on the domain.
4. Add four **A** records, Name `@`, TTL default:
   - `185.199.108.153`
   - `185.199.109.153`
   - `185.199.110.153`
   - `185.199.111.153`
5. Edit (or add) the **CNAME** record: Name `www`, Value `<your-username>.github.io`
   (your GitHub username only, no repo name).
6. Do **not** add a wildcard `*` record.
7. Wait. It usually works within an hour, and can take up to 24 hours.
8. Back in **Settings > Pages**, tick **Enforce HTTPS** once GitHub allows it.

Check: `https://akshaysdigitalforest.in` and `https://www.akshaysdigitalforest.in` both open the site with a padlock.

## Step 4. After it's live

- Send yourself a test message through the form and check it arrives in Gmail (check Spam the first time).
- Paste the link in a LinkedIn post draft to see the preview image.
- Add the site to Google Search Console (free) and submit `sitemap.xml`.

## Editing later

Everything is in `index.html`. Open it on GitHub, click the pencil icon, edit the text, commit.
The site updates in about a minute.

## If you later sell online

GitHub Pages is meant for portfolio and project sites, not online shops or payment pages.
If the business grows into selling products or taking payments on the site, move the same files
to Cloudflare Pages (also free). That needs your domain's nameservers moved from GoDaddy to Cloudflare.

Sources: GitHub Docs "Managing a custom domain for your GitHub Pages site" and "GitHub Pages limits";
web3forms.com/pricing; Cloudflare Pages docs "Custom domains".

## Brand

Logo files, PNGs for LinkedIn and documents, and the brand guide are in the `brand` folder next to this one.
Colours: Canopy Blue #0B6FB8, Forest Green #1F7A4D, Grove Teal #16857F, Deep Root #0E2A23, Signal Cyan #19B5C9, Mist #EEF5F1. Typeface: Inter (Google Fonts).
