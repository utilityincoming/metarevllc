# Metarev, LLC

Static site for metarevllc.com. Serve this directory with `python3 -m http.server 8000` and visit http://localhost:8000.

## Before publishing

- Replace the two venture headings in `index.html` with the approved names.
- Replace each `[PLACEHOLDER]` paragraph in `privacy.html` and `terms.html` with reviewed legal copy. Remove the robots noindex tags when ready for indexing.
- Replace `[Your Name]` in the maintainer line below for internal attribution only. Keep personal names off the public pages.

Maintainer — [Your Name]

## Styling

The compiled `styles.css` is included. After changing Tailwind classes or `tailwind.css`, regenerate and commit the stylesheet.

```sh
npx --yes tailwindcss@3.4.17 -i tailwind.css -o styles.css --content './*.html' --minify
```

## Vercel

Import the GitHub repository into Vercel, select **Other**, leave the build command empty and set the output directory to `.` (repository root). Deploy and add `metarevllc.com` under Settings → Domains. Follow Vercel’s DNS instructions.
