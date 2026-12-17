# AREFIN CO. Portfolio V2

A responsive, static website built with plain HTML, CSS, and JavaScript. No framework, package install, or build step is required.

## Before publishing

1. Open `index.html`.
2. Find the two contact settings near the bottom of the file:
   - `CONTACT_WHATSAPP`
   - `CONTACT_EMAIL`
3. Replace the placeholder values with your real WhatsApp number (country code + number, digits only) and email address.
4. Check all wording and project descriptions to make sure they accurately represent your current work.

## Deploy with GitHub + Cloudflare Pages

1. Create a new GitHub repository, for example `arefin-co-portfolio-v2`.
2. Upload `index.html` and `README.md` to the repository root.
3. In Cloudflare, open **Workers & Pages** and create a Pages project connected to that GitHub repository.
4. Use these settings:
   - Framework preset: **None**
   - Build command: leave blank
   - Build output directory: `/` (repository root)
5. Deploy. Cloudflare will provide a preview/live URL.
6. Test the site on your phone, especially the menu and contact links.

## Notes

- This is a separate V2 package. It does not modify your existing website.
- The project cards are explicitly described as personal concepts/learning projects, not paid client case studies.
- There are no fabricated testimonials, client logos, prices, or performance claims.
- The contact buttons will prompt you to add your real details until you update the settings.
- All styles and scripts are included in `index.html`; there are no external dependencies.
