# AGROAI

**Farm to buyer. Direct. Fresh. In your language.**

AGROAI is a browser-based prototype marketplace connecting farmers directly with buyers and helping farmers discover local agricultural service providers.

## Included
- `index.html` — the complete single-file application (HTML, CSS and JavaScript).

## Run locally
Open `index.html` in a modern browser. Some browser features (such as location, speech recognition, and clipboard access) may require HTTPS or browser permission.

## Publish with GitHub Pages
1. Create a GitHub repository named `AgroAI`.
2. Upload `index.html` and this `README.md` to the repository's root.
3. In the repository, open **Settings → Pages**.
4. Under **Build and deployment**, choose **Deploy from a branch**.
5. Select the `main` branch and `/ (root)`, then save.
6. Wait for GitHub Pages to publish the site. The Pages URL will appear in the same settings section.

## Important prototype notes
- The app stores its demo state in the browser's `localStorage`; data is not shared across devices or users.
- The OTP/login flow is a demonstration only. The displayed demo OTP is not real authentication.
- Sample users, listings, orders, and community posts are included for demonstration.
- There is no production backend, database, payment gateway, SMS service, or real multi-user synchronization configured.
- Do not use this prototype to collect real personal, banking, identity, or payment information.
- Before a real launch, add server-side authentication, authorization, database storage, input validation, secure payment processing, and verified operational data.

## External services used by the prototype
- Google Fonts
- OpenStreetMap/Nominatim for location lookup
- Wikipedia REST API for an informational lookup

Please review each service's terms and usage policies before production use.
