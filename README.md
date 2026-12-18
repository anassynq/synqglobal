# SYNQ free strategy call landing page

Static site, ready for GitHub Pages.

## Go live on GitHub Pages
1. Create a new repository on GitHub, for example `synq-audit`.
2. Upload `index.html`, `thank-you.html`, `sarosh-waiz.jpg`, `favicon.svg`, `favicon-32.png`, `apple-touch-icon.png` and this README to the root of the repository.
3. Open Settings > Pages. Under "Build and deployment", choose "Deploy from a branch", branch `main`, folder `/ (root)`. Save.
4. After about a minute, the site is live at `https://<your-username>.github.io/synq-audit/`.
5. Optional: to use a custom domain such as `audit.synqglobal.com`, enter it in Settings > Pages and add a CNAME DNS record pointing to `<your-username>.github.io`.

## Before sending ad traffic
- In `index.html`, find `CONFIG` near the bottom and set:
  - `WHATSAPP`: the number with country code and no + (this turns on the WhatsApp buttons)
  - `FORM_ENDPOINT`: your GoHighLevel inbound webhook URL (without this, leads are NOT saved)
- Replace `GTM-XXXXXXX` with your GTM container ID in both files and uncomment the snippet.
- In GTM, fire GA4 `generate_lead`, Meta `Lead` and the Google Ads conversion on the `generate_lead` event (thank-you page).
- Keep sarosh-waiz.jpg in the same folder as index.html (it is the founder photo).
