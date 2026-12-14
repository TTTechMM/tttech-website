# tttech-website

Static public site for TT Tech, TT Fuel and TT Voucher, deployed on Vercel. See `README.md` for pages and how to update them.

- Plain HTML and CSS, no build step. Every page carries its own header and footer markup: change them on every page of that section.
- Link with root paths (`/ttfuel/...`), never relative ones.
- One stylesheet: `assets/styles.css`.
- Each app keeps its own privacy policy, terms and deletion page. Never merge them: the apps collect different data.
- `/ttfuel/reset-password/` receives a Password Reset Link token. It must never send the token over the network, show it, or load third-party scripts.
- Use the terms in the umbrella `GLOSSARY.md` (`../GLOSSARY.md`), e.g. "TT Fuel", "TT Voucher", "sell", "buy", "expense".
