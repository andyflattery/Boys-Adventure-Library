# boysadventurelibrary.com

Static site, no build step required to deploy. Everything in this folder is the site.

## Deploy (GitHub Pages)
1. Create repo, push the contents of this folder to the main branch root.
2. Repo Settings → Pages → Deploy from branch → main, / (root).
3. CNAME file is included (boysadventurelibrary.com). At Namecheap, point the
   apex A records to GitHub Pages IPs (185.199.108.153 / .109. / .110. / .111.)
   and www CNAME to <username>.github.io. Enforce HTTPS once the cert issues.

## Editing
Page copy lives in the markdown files in the source workspace; the site was
assembled by build.py (kept alongside the markdown, not needed on the server).
For quick fixes, edit the HTML directly; each page is self-contained.

## Build-time TODOs still open
- every-boys-library-boy-scouts: attach a Gutenberg/Archive/HathiTrust link per
  title (Classics section all confirmed on Gutenberg).
- early-detective-adventures: attach individual ebook links per volume
  (catalog page link is live); add volume 9 when digitized.
- radio-serials: replace Archive search link with the chosen Jack Armstrong
  item and add the archive.org iframe embed after comparing the two uploads.
- Every January 1: add newly public-domain volumes (Sky Train, Jan 2027).
