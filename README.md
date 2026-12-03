# Qualified Carpentry LLC – Free Estimate Lead Form

A 3-step lead form and landing page for Google Ads, Meta (Facebook/Instagram) Ads and the website.

## Files
- `index.html` – the landing page with the form (works on phones and computers)
- `thank-you.html` – backup thank-you page
- `assets/logo.png` – logo
- `assets/photos/` – job photos used on the page
- `site-updates/` – privacy page (`privacy.html`) and the text-message wording used on it

## How it works
1. **Your project** – pick a service (auto-advances)
2. **Project details** – ZIP, property type, timeline, budget, optional notes
3. **Contact info** – name, phone, email, best way to reach, optional text-message opt-in

## Where leads go
Built for **Netlify Forms**. The form is live on the main site at `qualifiedcarpentryllc.com/estimate`.
Each lead is saved in Netlify (form name `lead-form`) and emailed to the business inbox.

## Ad tracking
The form saves `utm_*`, `gclid`, `gbraid`, `wbraid` and `fbclid` from the ad link, so each lead shows which ad it came from.
On success it fires `gtag('event','generate_lead')`, a Google Ads conversion if `window.QC_GOOGLE_ADS_SEND_TO` is set,
and `fbq('track','Lead')` if the Meta Pixel is installed.

## Use on the website
Link to the page, or embed just the form with `index.html?embed=1` inside an iframe.

## Compliance built in
- Privacy Policy and Terms links next to the submit button
- Text-message opt-in is a separate, unchecked, optional box naming the business, with frequency, rates, STOP/HELP
- The exact consent wording shown is saved with each lead (`consent_text_shown`)
- No sensitive data asked (no SSN, finances, health, etc.)
- Spam honeypot field
