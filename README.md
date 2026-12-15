# The Practical Controller site

Static site for thepracticalcontroller.com. Everything served lives in `public/`.

- Push to `main` and Cloudflare deploys it (once the Git connection is set up).
- New guide: add `public/guides/<slug>/index.html`, then update `public/guides/index.html`, `public/sitemap.xml` and `public/llms.txt`.
- Drafts that should not go live stay out of `public/`.
