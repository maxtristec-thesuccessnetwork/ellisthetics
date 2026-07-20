# ellis.thetics — deploy notes

Single-file build: `index.html` + `assets/`. No build step.

## Before it goes live (2 things)

1. **Form backend** — create a free form at [formspree.io](https://formspree.io) (use Ellis's email),
   then in `index.html` replace `YOUR_FORM_ID` in the form's `action` with the real ID.
   Until then the form shows the error message with the DM fallback — nothing is lost, but do it before launch.
2. **OG URL** — after deploy, swap the `og:image` / `og:url` meta tags to the absolute live URL
   so link previews work on socials.

## Deploy (GitHub → Vercel)

```bash
cd "02 Clients/Ellis Brown/website"
git init && git add -A && git commit -m "ellis.thetics v1"
git branch -M main
git remote add origin https://github.com/<user>/ellisthetics.git
git push -u origin main
```

Vercel → Add New → Project → import the repo → framework **Other**, no build command → Deploy.
Free `*.vercel.app` preview URL; custom domain only once Ellis approves.

## Still to come from Ellis

- **Transformation photos** (with written permission to publish) — swap into the three
  placeholder frames in `#proof`; each is marked with a `⚠️ Placeholder` comment.
- Case-study / publish rights in writing (per the baseline doc).

## Notes

- Brand: the Volt system — Coal `#0F1215` / Steel `#1E232A` / Volt `#D7F94E`, Archivo Black
  headlines, one volt dot per composition, B&W photography (baked into the hero JPG).
- Motion: Lenis + GSAP + ScrollTrigger from CDN, run on GSAP's ticker. Everything degrades
  gracefully — reveals and count-ups are dependency-free, and `prefers-reduced-motion` gets a
  fully static page.
- Scope guard: coaching brand only — nothing on this site touches or links the peptide store.
