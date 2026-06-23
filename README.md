# Ino-Tek — Field Service → Invoice (POC)

A proof-of-concept demo: a field-rep service report that auto-generates a
formatted mock invoice. Single self-contained HTML file, no build step,
no dependencies.

**Live demo:** open `index.html` in any browser, or deploy (see below).

> Rough demo build with placeholder data. The line-item types and rates are
> best-guess assumptions pending real Ino-Tek field-note samples.

## What it does
- Field-service intake form (site/visit, system serviced, work performed, observations)
- One click generates a branded, formatted mock invoice
- Gas-detection line items: calibration, inspection, sensor replacement, bump test, labor
- Mobile-friendly

## Deploy
It's a static file — host it anywhere.

**GitHub Pages:** push this repo, then Settings → Pages → deploy from `main` / root.

**Vercel:** import the repo at vercel.com, or run `vercel` from this folder.
