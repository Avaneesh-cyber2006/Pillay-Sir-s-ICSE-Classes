# Pillay Sir's ICSE Classes — New Website

This ZIP contains the approved PCC interactive website, prepared for the existing GitHub Pages repository:
https://github.com/Avaneesh-cyber2006/Pillay-Sir-s-ICSE-Classes

## Deployment into your existing Git folder

**Important:** Keep the hidden `.git` directory inside your existing repository. Do **not** delete the repository folder itself. You can remove the existing website files and folders, but don't remove `.git`.

1. Extract this ZIP **directly inside the repository's top-level directory** (not into a new subfolder).
2. Check that `index.html` and `assets/` are at the same level as `.git`.
3. Open a terminal in that directory and run:

```bash
git status
git add -A
git commit -m "Deploy final PCC website redesign"
git push origin main
```

GitHub Pages should be set to **Settings → Pages → Deploy from a branch → main → /(root)**.
The expected published site is: https://avaneesh-cyber2006.github.io/Pillay-Sir-s-ICSE-Classes/

## Local preview

Open `index.html` in a browser, or serve locally for the most consistent experience:

```bash
python -m http.server 8000
```

Then visit `http://localhost:8000`.

## Files

- `index.html`: new single-page website, styles and JavaScript included (no build tools needed).
- `assets/`: logo, crest image, orientation photo, and all 12 topper photos, plus favicon.
- `courses.html`, `about.html`, `location.html`, `contact.html`: redirects for older incoming links.
- `google9654c7d37e578f32.html`: preserves existing Google Search Console verification.
- `robots.txt`, `sitemap.xml`, `sitemap.txt`: SEO files updated for the new website.
- `.nojekyll`: prevents GitHub Pages from treating the website as a Jekyll project.

## Enquiry form (important)

The **Send via email** action opens the visitor's email application with an enquiry addressed to `chandrakantpillay11@gmail.com`.
The **Send via SMS** action opens the visitor's SMS application and attempts to address the draft to the existing three published institute numbers. The visitor must review the recipients and press Send. Some phones do not support multi-recipient SMS links. The website does **not** automatically send enquiries; doing so requires a secure email/SMS backend and service credentials.

## External resources

Google Fonts are requested over the internet; system fallback fonts are included. A Three.js decorative enhancement is requested from a CDN, while the main PCC logo, book transitions, and content remain CSS/JavaScript-driven.
