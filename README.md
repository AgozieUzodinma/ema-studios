# Em & A Studios website

A single-page website for Em & A Studios. Visitors browse website and brand identity designs, choose a package or branding tier, and send an enquiry on WhatsApp.

## Files

- `index.html` holds the whole site: layout, styles, content and scripts.
- `logo.jpg` is the Em & A Studios logo.
- `cofounder-1.jpg` and `cofounder-2.jpg` are the co-founder headshots shown on the hero pass.

- The `*-desktop.jpg` and `*-mobile.jpg` files are a desktop and mobile hero screenshot of each full demo, shown in the gallery and detail view.

- `custom-reel.mp4` is the scrolling video of the custom demo sites in the Custom Website Design card, and `solutions-reel.mp4` is the dashboard video in the Custom Web Solutions card (each with a `-poster.jpg`).

Keep all these files together in one folder. There are no subfolders.

## Hosting

The site is plain HTML with no build step. Upload the folder to GitHub Pages, Netlify, Vercel or any web host, and open `index.html`.

On GitHub Pages: push these files to a repository, then go to Settings > Pages and choose the main branch.

## Editing content

Everything you'd normally change is near the top of the script in `index.html`:

- `CONFIG`: the two WhatsApp numbers (websites and brand identity), the optional form backend (`formEndpoint`) and the site address used by the "Copy link" button (`siteUrl`). Change `siteUrl` to your own domain once the site is live.
- `PKG`: package and branding tier prices, names and deliverables.
- `DEMO_URLS`: the full demo website for each gallery design, just above `DESIGNS`. Paste a full `https://` address between the quotes to show a "View full demo" button on that card and in its detail view (it opens in a new tab). A design left as `''` stays marked "Preview only". Every demo is labelled as a fictional template by Em & A Studios, not a live client website.
- `DESIGNS`: website designs in the gallery. Add `image: 'screenshot.jpg'` to show a real screenshot instead of the built-in preview. A `live: 'https://...'` value on a design still works and takes priority over `DEMO_URLS`.
- `BRANDS`: brand identity concepts.
- `WHY` and `FAQ`: the "Why Em & A Studios" points and the FAQ.

## Shareable collection links

Add one of these to the end of the site address:

- `#basic-websites`
- `#standard-websites`
- `#brand-identity`
