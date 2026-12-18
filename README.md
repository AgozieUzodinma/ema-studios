# Em & A Studios website

A single-page website for Em & A Studios. Visitors browse website and brand identity designs, choose a package or branding tier, and send an enquiry on WhatsApp.

## Files

- `index.html` holds the whole site: layout, styles, content and scripts.
- `logo.jpg` is the Em & A Studios logo.
- `cofounder-1.jpg` and `cofounder-2.jpg` are the co-founder headshots shown on the hero pass.

Keep all four files in the same folder.

## Hosting

The site is plain HTML with no build step. Upload the folder to GitHub Pages, Netlify, Vercel or any web host, and open `index.html`.

On GitHub Pages: push these files to a repository, then go to Settings > Pages and choose the main branch.

## Editing content

Everything you'd normally change is near the top of the script in `index.html`:

- `CONFIG`: the two WhatsApp numbers (websites and brand identity), the optional form backend (`formEndpoint`) and the site address used by the "Copy link" button (`siteUrl`). Change `siteUrl` to your own domain once the site is live.
- `PKG`: package and branding tier prices, names and deliverables.
- `DESIGNS`: website designs in the gallery. Add `image: 'screenshot.jpg'` to show a real screenshot instead of the built-in preview, and `live: 'https://...'` to add a "View Live Site" button.
- `BRANDS`: brand identity concepts.
- `WHY` and `FAQ`: the "Why Em & A Studios" points and the FAQ.

## Shareable collection links

Add one of these to the end of the site address:

- `#basic-websites`
- `#standard-websites`
- `#brand-identity`
