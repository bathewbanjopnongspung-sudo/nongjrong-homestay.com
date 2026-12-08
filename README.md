# Nongjrong Homestay – Banjop Backpackers

SEO-optimized single-page website for **Nongjrong Homestay (Banjop Backpackers)** in East Khasi Hills, Meghalaya.

**Target keywords:** Nongjrong Homestay · Nongjrong backpackers · Banjop Homestay · sea of clouds Nongjrong

---

## Features

- Clean, mobile-friendly design focused on the main keyword **“Nongjrong Homestay”**
- Strong on-page SEO (title, meta description, headings, FAQ, schema.org LodgingBusiness)
- Open Graph + Twitter cards for good social sharing
- WhatsApp booking button (floating + multiple CTAs)
- Photo gallery
- How to Reach section
- FAQ section (helps long-tail searches)
- Simple admin panel (localStorage) to update prices, about text, and upload photos
- Ready for **GitHub Pages** (zero build step)

---

## How to Publish on GitHub Pages (Recommended)

### 1. Create a new repository
1. Go to [GitHub](https://github.com/new)
2. Repository name suggestion: `nongjrong-banjop-homestay` or `nongjrong-homestay`
3. Make it **Public**
4. Do **not** initialize with README (we already have one)

### 2. Upload the files
**Option A – Drag & drop (easiest)**
1. Open the new empty repository
2. Click “uploading an existing file”
3. Drag the entire contents of this folder (`index.html`, `robots.txt`, `sitemap.xml`, `README.md`, and the `images/` folder)

**Option B – Git command line**
```bash
git init
git add .
git commit -m "Initial Nongjrong Homestay website"
git branch -M main
git remote add origin https://github.com/YOUR-USERNAME/nongjrong-banjop-homestay.git
git push -u origin main
```

### 3. Enable GitHub Pages
1. Go to the repository → **Settings** → **Pages**
2. Under “Source” select **Deploy from a branch**
3. Branch: `main` / folder: `/ (root)`
4. Click Save

Your site will be live at:
```
https://YOUR-USERNAME.github.io/nongjrong-banjop-homestay/
```

### 4. Important: Update the domain placeholders
After the site is live, replace every occurrence of:

```
YOUR-USERNAME.github.io/nongjrong-banjop-homestay
```

with your real GitHub Pages URL in these files:
- `index.html` (canonical, Open Graph, Twitter, JSON-LD)
- `robots.txt`
- `sitemap.xml`

Then commit and push the changes.

---

## Custom Domain (Optional but recommended for SEO)

1. Buy a domain (e.g. `nongjronghomestay.com` or `banjophomestay.in`)
2. In GitHub Pages settings, add the custom domain
3. Create a `CNAME` file in the root with your domain name
4. Update DNS (A records or CNAME as shown by GitHub)
5. Update the canonical / OG / schema URLs to the new domain

A custom domain ranks better than a github.io subdomain.

---

## Admin Panel

Three login accounts (stored only in browser localStorage):

| Username          | Password      |
|-------------------|---------------|
| admin_banjop      | banjop2024    |
| admin_nongjrong   | clouds123     |
| admin_homestay    | meghalaya500  |

You can:
- Change bed price and breakfast price
- Edit the About text
- Upload new photos (automatically compressed)
- Delete uploaded photos

**Note:** All changes stay in the browser of the person who logged in. For a real multi-device / permanent solution you will need a simple backend later.

---

## Contact Information (on the site)

- **Phone / WhatsApp**: 6009843587, 9863319736
- **Email**: bathewbanjopnongspung@gmail.com
- **Location**: Nongjrong, East Khasi Hills, Meghalaya
- **Price**: ₹500 per bed / ₹700 with breakfast

---

## SEO Tips after publishing

1. Submit the sitemap in [Google Search Console](https://search.google.com/search-console)
2. Create a Google Business Profile for “Nongjrong Homestay” / “Banjop Homestay”
3. Ask happy guests to leave Google reviews
4. Share the website link on Instagram, Facebook groups, and travel forums
5. Post photos of the real sea of clouds with the website link

---

Made for easy self-publishing on GitHub Pages.
