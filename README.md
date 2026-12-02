# The Super Monkey — website

Website for The Super Monkey and its apps (**thesupermonkey.app**). No build step — plain HTML/CSS, ready to serve as-is.

## Structure

```
index.html              home: hero, apps, about, contact
moneymap/index.html     MoneyMap: features, screenshots, questions
moneymap/privacy.html   MoneyMap Privacy Policy (the link for Google Play and for inside the app)
privacy.html            website privacy + list of app policies
terms.html              Terms of Service
404.html                page-not-found
styles.css              all styling (navy #11131A / cream #F4F6F9)
assets/                 logos and icons; assets/moneymap/ holds app images
sitemap.xml, robots.txt, site.webmanifest, favicons
CNAME                   custom domain for GitHub Pages
.nojekyll               tells GitHub Pages to skip Jekyll
```

No build step. Page links are relative (except in `404.html`). Header and footer are
repeated in each page, so a change to them has to be made in all of them.

Preview locally with `python -m http.server 8000`, then open http://localhost:8000.

## Keeping the MoneyMap policy true

`moneymap/privacy.html` was checked against MoneyMap 1.7.0+22 on 1 December 2026.
Update it (and its date), and Play Console's Data safety form, before releasing a change
to: SDKs, permissions, crash reporting, Android backup settings, sharing or exports, or
anything that sends data off the phone. Keep the privacy wording on the home and
MoneyMap pages in step. It is not legal advice.

## Adding a new app

1. In `index.html`, copy the `<article class="app-feature">` block and edit it.
2. Create `<app>/index.html` and `<app>/privacy.html` from the MoneyMap pages, with
   images in `assets/<app>/`. Write the policy from what that app really does.
3. Add the policy to the list in `privacy.html` and the new pages to `sitemap.xml`.
4. Check `terms.html`, which names MoneyMap in places.

## Deploying to GitHub Pages

1. Create a GitHub repository (public on the free plan) and push this folder to `main`.
2. **Settings → Pages**: Source = "Deploy from a branch", `main`, `/ (root)`.

### With the custom domain `thesupermonkey.app`

Only if you own the domain. Set it under **Settings → Pages → Custom domain**, then at
your registrar replace any existing records for `@` with:

- **A** records: `185.199.108.153`, `185.199.109.153`, `185.199.110.153`, `185.199.111.153`
- optional **AAAA**: `2606:50c0:8000::153`, `2606:50c0:8001::153`, `2606:50c0:8002::153`, `2606:50c0:8003::153`
- for `www`: **CNAME** to `<your-github-username>.github.io`

When DNS has propagated, turn on **Enforce HTTPS** (`.app` domains only work over HTTPS).
GitHub also recommends verifying the domain in your account settings.

### Without a custom domain

Name the repository `<username>.github.io` (this keeps `404.html` working), delete
`CNAME`, and replace `https://thesupermonkey.app` with `https://<username>.github.io`
in the HTML files, `sitemap.xml` and `robots.txt`.
