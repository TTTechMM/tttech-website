# TT Tech Website

The public static site for TT Tech and its two apps, TT Fuel and TT Voucher. Plain HTML and CSS: no build step, no framework.

## Pages

| Path | Page |
|---|---|
| `/` | TT Tech home: both apps and contact |
| `/ttfuel/` | TT Fuel overview and APK download (placeholder until a signed APK exists) |
| `/ttfuel/privacy-and-policy/` | TT Fuel privacy policy (**draft**, needs review before release) |
| `/ttfuel/terms-and-conditions/` | TT Fuel terms (**draft**, needs review before release) |
| `/ttfuel/data-deletion/` | TT Fuel company data deletion request |
| `/ttfuel/reset-password/` | Fallback page for a Password Reset Link when the app does not open by itself |
| `/ttvoucher/` | TT Voucher overview and APK download |
| `/ttvoucher/privacy-and-policy/` | TT Voucher privacy policy |
| `/ttvoucher/terms-and-conditions/` | TT Voucher terms |
| `/ttvoucher/station-data-deletion/` | TT Voucher station data deletion request |
| `/.well-known/assetlinks.json` | Android App Links verification for TT Fuel |

Links between pages use paths from the site root (`/ttfuel/...`), so preview from the repo root.

## Local preview

```bash
python3 -m http.server 3000
```

Then open http://localhost:3000. Python doesn't apply `vercel.json`, so headers and clean URLs only behave exactly as in production on Vercel (`npx vercel dev`).

## Deploy on Vercel

1. Import `TTTechMM/tttech-website` as a new Vercel project.
2. Root Directory: the repo root. Framework preset: `Other`. No build command, no output directory.
3. Deploy, then attach the domain.

### Placeholders to fill in

| Placeholder | Where | Replace with |
|---|---|---|
| Domain `tttech.example` | Vercel project settings; TT Fuel's App Links intent filter and reset emails | The real domain |
| `PLACEHOLDER:REPLACE_WITH_TT_FUEL_RELEASE_SIGNING_CERT_SHA256` | `.well-known/assetlinks.json` | SHA-256 of TT Fuel's release signing certificate (`keytool -list -v -keystore <release.jks>`), or Play's app signing key if distributed through Google Play |
| TT Fuel APK | `ttfuel/index.html` download card | Put the signed prod APK at `ttfuel/assets/apks/ttfuel-v1-0-0.apk`, then follow the comment beside the button |

After the domain and fingerprint are in, check the App Links file with Google's Statement List tester: https://developers.google.com/digital-asset-links/tools/generator. It must answer at `https://<domain>/.well-known/assetlinks.json` with no redirect.

## Updating

- New APK version: add the file under `<app>/assets/apks/`, update the download link, the `download` attribute and the version text on that app's page.
- Legal pages: each app has its own. Update the "effective as of" date when the text changes.
