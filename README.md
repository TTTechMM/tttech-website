# TT Tech Website

The public static site for TT Tech and its two apps, TT Fuel and TT Voucher. Plain HTML and CSS: no build step, no framework.

## Pages

| Path | Page |
|---|---|
| `/` | TT Tech home: both apps and contact |
| `/ttfuel/` | TT Fuel overview, APK download (placeholder until a signed APK exists) and a link to the Web App |
| `/ttfuel/version.json` | Latest Android version of TT Fuel, read by the installed app (see "Updating") |
| `/ttfuel/privacy-and-policy/` | TT Fuel privacy policy |
| `/ttfuel/terms-and-conditions/` | TT Fuel terms |
| `/ttfuel/data-deletion/` | TT Fuel company data deletion request |
| `/ttfuel/reset-password/` | Fallback page for a Password Reset Link when the app does not open by itself; on an iPhone or a computer it offers only "Reset in your browser" (the Web App) |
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

### The TT Fuel Web App

The TT Fuel page (`#web-app-open`) and the reset page (`#open-web-app`) link to the Web App at `https://ttfuel-app.vercel.app`, its own Vercel project deployed from `ttfuel_app`. If its address changes, change both links and ttfuel-api's `CORS_ORIGINS` together.

### Placeholders to fill in

The site runs on its custom domain, `tttech-myanmar.com`. TT Fuel's App Links intent filter (`ttfuel_app`, prod manifest), its Android download link (`ttfuel_app`, `lib/features/web/use_android_app_screen.dart`) and `PASSWORD_RESET_URL` in ttfuel-api's `.env` all use it, so change them together if it ever changes; the app then needs a new build. `.well-known/assetlinks.json` holds the SHA-256 of TT Fuel's release signing certificate (`keytool -list -v -keystore <release.jks>`); add Play's app signing key there too if the app goes on Google Play.

| Placeholder | Where | Replace with |
|---|---|---|
| TT Fuel APK | `ttfuel/index.html` download card | Put the signed prod APK at `ttfuel/assets/apks/ttfuel-v1-0-0.apk`, then follow the comment beside the button |

Check the App Links file with Google's Statement List tester: https://developers.google.com/digital-asset-links/tools/generator. It must answer at `https://tttech-myanmar.com/.well-known/assetlinks.json` with no redirect.

## Updating

- New APK version: add the file under `<app>/assets/apks/`, update the download link, the `download` attribute and the version text on that app's page.
- TT Fuel only: in the same commit, set `version` and `build_number` in `ttfuel/version.json` to the APK's (`version: 1.0.0+2` in `ttfuel_app/pubspec.yaml` is version `1.0.0`, build number `2`). Installed Android apps read it to offer the update, so never raise it before the APK is there.
- Legal pages: each app has its own. Update the "effective as of" date when the text changes.
