# hm-email-assets
Public image host for Haut Monde email campaigns (Brevo), served by the jsDelivr CDN straight from this repo.
Only put images here that will be public in an email anyway.

How to add images
1. Drop files in a folder per campaign and `git push`.
2. Copy the new commit id (`git rev-parse HEAD`) into `BASE` in haut-monde-hotels/marketing/EMAIL/schedule.mjs.
3. Run `node marketing/EMAIL/build.mjs`.
URLs look like https://cdn.jsdelivr.net/gh/Gyan-Ratan/hm-email-assets@<commit>/<folder>/<file>.
Pinning to the commit means a URL never changes under a scheduled email. (Using @main caches 404s for new files.)
