# NorthStar Procurement Consultants — website

A static marketing site for NorthStar Procurement Consultants, founded by
Goodluck Kioko. No build step, no dependencies: plain HTML, CSS and a small
vanilla JavaScript file.

## Preview locally

- Double-click `index.html`, or
- Serve the folder (recommended, so relative paths behave exactly as in production):

```powershell
cd "C:\Users\admin\Documents\Default Project"
python -m http.server 8080
# then open http://localhost:8080
```

## Pages

| File | Purpose |
| --- | --- |
| `index.html` | Home: positioning, services overview, founder teaser, process |
| `services.html` | Six service lines, engagement models, FAQ |
| `about.html` | Founder profile, principles, first-30-days timeline |
| `contact.html` | Contact details and enquiry form |
| `privacy.html` | Privacy policy |
| `terms.html` | Terms of use |
| `robots.txt` | Crawler permissions |

Assets live in `assets/css/styles.css` and `assets/js/main.js`.

## Before publishing — replace the placeholders

The copy and structure are ready, but several details are illustrative and must
be confirmed before the site goes live.

1. **Contact details** (all pages, header/footer and `contact.html`)
   - `kiokomutembei364@gmail.com`
   - `+254 700 000 000`
   - `Nairobi, Kenya`
   Replace these with the real email, phone, office address and hours.

2. **Statistics** — these are illustrative, not verified results:
   - Home hero strip: 12.4% average savings, 40+ projects, 3 weeks, 96% return rate.
   - Home outcomes: 8–18% cost reduction, 30 days, 100% traceability.
   Only publish figures you can substantiate. Update both the visible text and
   the `data-count`, `data-prefix`, `data-suffix` attributes in `index.html`.

3. **Testimonial** — the quote on `index.html` is a placeholder attributed to a
   role only. Replace it with a real, approved client quote and attribution, or
   remove the section.

4. **Founder profile** — `about.html` and the home page use a monogram ("GK")
   instead of a photograph. To use a photo, add the image to `assets/img/` and
   replace the `.portrait__monogram` span and background in the `.portrait`
   block with an `<img>`; update the CSS accordingly.

5. **Social links** — none are included yet. Add them to the footer when the
   accounts exist.

6. **Legal pages** — the privacy and terms text is a reasonable starting point
   but should be reviewed by a qualified adviser for the jurisdiction and the
   actual data practices (hosting, analytics, email provider).

7. **Domain** — `robots.txt` allows all crawlers. Add a `sitemap.xml` and set the
   canonical URLs once the production domain is known.

## Contact form

The form is intentionally backend-free. On submit, JavaScript validates the
fields and opens the visitor's email client with a pre-filled message to
`kiokomutembei364@gmail.com`. This means:

- Nothing is stored on the website.
- The visitor needs a configured mail app.

For a more reliable experience, point the form at a service such as Formspree,
Basin or Netlify Forms, or your own endpoint. Replace the submit handler in
`assets/js/main.js` (the `#contact-form` block) with a `fetch` POST and keep the
existing status-message UI.

## Deploying

The site is fully static, so any static host works:

- **Netlify / Vercel:** drag the folder into the dashboard, or connect the repo.
- **GitHub Pages:** push the folder to a repository and enable Pages.
- **Traditional hosting:** upload the files to the web root over FTP/SFTP.

No server-side runtime is required.

## Accessibility and performance notes

- Semantic landmarks, skip link, visible focus states and labelled form fields.
- Responsive from 360px upward; tested at 360, 390, 768, 1024 and 1440px.
- Respects `prefers-reduced-motion`; content is visible without JavaScript.
- Lighthouse (on the home page): Accessibility 100, Best Practices 100.
- Fonts load from Google Fonts. To avoid the third-party request, self-host
  Fraunces and Inter and replace the `<link>` tags with local `@font-face` rules.

## Brand reference

- Type: Fraunces (display), Inter (body)
- Colours: ink `#0a1a2b`, gold `#d3a24d`, warm paper `#f7f5f0`
- Motif: the four-point north star, used in the logo, favicon and hero compass
