# KYC Gateway — Deployment Guide

Your unified KYC form is ready. Here are your options for getting it online so you can share a link with investors.

---

## Option 1: GitHub Pages (Free, Easiest)

**Setup (5 min):**

1. Create a GitHub account at https://github.com (if you don't have one)
2. Create a new **public** repository named `kyc` 
3. Upload three files to the repo root:
   - `KYC_Gateway.html` (the main entry page)
   - `KYC_Investor_Form.html` (individual form)
   - `KYC_Corporate_Form.html` (corporate form)
4. Go to **Settings > Pages** → select "Deploy from a branch" → choose `main` branch → Save

**Your link:**
```
https://yourusername.github.io/kyc/KYC_Gateway.html
```

**Pros:** Free, no maintenance, always up
**Cons:** Public repo (but forms don't auto-submit anywhere yet)

---

## Option 2: Aresta Website (If You Have Hosting)

If Aresta already has a domain (e.g., `aresta-capital.com` with hosting):

1. Ask your hosting provider for FTP/SFTP or file manager access
2. Create a `/kyc/` folder in the public directory
3. Upload all three HTML files there
4. Your link becomes:
```
https://aresta-capital.com/kyc/KYC_Gateway.html
```

**Pros:** Professional, on your domain, integrated with company branding
**Cons:** Requires existing hosting setup

---

## Option 3: Netlify Drop (Free, No Account Needed)

**Fastest option:**

1. Zip the three HTML files together
2. Go to https://app.netlify.com/drop
3. Drag and drop the .zip file
4. You get a live URL instantly (like `https://unique-name-12345.netlify.app/`)

**Pros:** Instant, no setup, no account required
**Cons:** URL is random; you can upgrade to custom domain

---

## Option 4: Google Drive (Temporary/Testing Only)

1. Upload `KYC_Gateway.html` to Google Drive
2. Right-click → Share → Change to "Anyone with the link"
3. Right-click → Open → Open with → Google Apps Script (or similar viewer)

**Cons:** Not recommended for production; sharing feels clunky

---

## What to Do After Deployment

Once your form is online:

1. **Test it** — Open the link in incognito mode on desktop and mobile
2. **Share the main gateway link** with investors — they select individual or corporate
3. **Forms currently display on-page** — they fill them out but don't auto-submit anywhere yet

---

## Next Steps (Form Submission)

Currently the forms display but don't submit. If you want submissions emailed to you:

**Option A: Add email submission**
- Update each form's `<form>` tag to use Formspree (free):
  ```html
  <form action="https://formspree.io/f/YOUR_ID" method="POST">
  ```
  Setup takes 2 min at https://formspree.io

**Option B: Use Typeform instead**
- Recreate forms in Typeform (faster for collection)
- Embed link in gateway page instead of iframes

**Option C: Keep as PDF download**
- Add a "Download as PDF" button
- Investors email you the completed form

---

## Recommendation

**For now:** Use **GitHub Pages** (Option 1) — it's free, reliable, and scales.

If you want submissions auto-emailed, add **Formspree** (2 min setup).

Let me know which option works best, and I can help you set it up or adjust the forms.
