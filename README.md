# The Benner Team — bennerre.com

Website for The Benner Team (Mitch & Ashley Benner), RE/MAX Alliance, Fort Collins, CO.
A single static page (`index.html`) with images in `images/`, hosted on GitHub Pages.

## Before launch
- Fill in the remaining placeholders: team email, license numbers, Formspree form ID.
- Remove `<meta name="robots" content="noindex">` from `index.html` so search engines can list the site.

## Going live
1. Settings → Pages: deploy from the `main` branch, root folder. Custom domain: `bennerre.com` (the `CNAME` file sets this).
2. DNS for bennerre.com:
   - A records for `@`: 185.199.108.153, 185.199.109.153, 185.199.110.153, 185.199.111.153
   - CNAME for `www` → shattereddarkness.github.io
   - If the DNS is in Cloudflare, set these to "DNS only" (grey cloud).
3. Once the certificate is issued, tick "Enforce HTTPS" in Settings → Pages.
4. Only after the new site loads on bennerre.com, ask The Group to cancel the old site.
