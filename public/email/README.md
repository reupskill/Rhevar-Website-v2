# Email signature assets

Served at `https://rhevar.com/email/<file>` once this site is deployed, because
Next.js maps `public/` to the site root.

These exist because the email signature previously hotlinked its images from
postimage, which blocks hotlinking into email on the free tier and substitutes
an advert in place of every image. Recipients saw ten copies of
"Upgrade to Premium! Want to embed images in emails?" instead of the branding.

| File | Size | Displayed at |
|---|---|---|
| `mark.png` | 112×112 | 56px (2× for retina) |
| `linkedin.png` and the other seven | 56×56 | 28px (2× for retina) |

Total: 24.4 KB.

## Rules for anything added here

- **PNG only.** Gmail and Outlook do not render SVG in email, so the `.svg`
  marks in `public/assets/` cannot be used in a signature.
- **Never move or rename these files.** Every signature already sent carries
  these exact URLs; a rename breaks mail that is already in people's inboxes.
- **No animated GIFs.** Gmail clips any message over ~102 KB and Outlook renders
  only the first frame.
- Every `<img>` in the signature carries `alt` text and real `width`/`height`
  attributes, so a client that blocks remote images degrades to a readable row
  of words rather than torn boxes.
