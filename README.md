# Ten True Stories — Bread & Bayonets reader

Live site: https://skuzu7.github.io/bread-and-bayonets-reader/

- `index.html` — landing page with a direct PDF download, an optional e-mail signup, and YouTube subscription CTA.
- `read.html` — the full online reader (10 chapters).
- `download/Ten-True-Stories.pdf` — 16-page print-ready PDF (cover, introduction, contents, 10 chapters, closing page, audiobook page, back cover).
- `privacy.html` — privacy note including the optional FormSubmit email signup.
- `assets/` — Bread & Bayonets avatar and a cover preview generated from the PDF.
- `sitemap.xml`, `robots.txt` — discovery basics.

## Sources & editorial note

The chapters are original condensed adaptations of the ten most-viewed public Bread & Bayonets Shorts in the 26 Dec 2026 analytics snapshot. Facts and caveats follow the channel’s own public descriptions; the original video links and sources are reproduced inside each chapter. No third-party photographs are used beyond the channel’s own avatar for branding.

## Optional email signup

The landing page posts to FormSubmit’s opaque endpoint, which forwards signups to the Bread & Bayonets owner inbox. The first real signup will arrive as a “New Ten True Stories reader subscriber” email; reply-to works via the submitted address only if supported by FormSubmit. The form asks for explicit consent and the PDF stays accessible without entering an email.

## Deployment

This folder is a GitHub Pages site served from the `main` branch root. To update: edit files, commit, push, then confirm the Pages build under the repository’s Actions/Pages status. All URLs are relative, so it also works under a custom domain later.
