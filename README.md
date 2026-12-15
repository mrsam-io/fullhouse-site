# Fullhouse website (one page, English)

Open `index.html` in a browser to see it. No build step, no frameworks, no outside requests.

## Put it online (you do this, nothing was uploaded)
1. Buy the domain, then choose a host that serves static files (for example Cloudflare Pages, Netlify or GitHub Pages) and upload this whole folder.
2. Point the domain to the host (the host explains how).
3. The link-preview tags in `index.html` already use `appfullhouse.com`. If you ever change domain, replace it in the 2 `og:` lines.

## Email list ("Notify me")
Right now the page shows a "Launching soon" badge and collects nothing. To switch on the email box, put one address in `assets/config.js` (a Formspree form, a Make/Zapier webhook, or your own server that accepts `{"email": "..."}`). Decide where emails are stored and add a short privacy line before you do.

## Files
`index.html` the page · `assets/` font (Rubik, free SIL OFL licence) and `config.js` · `favicon.svg`, `apple-touch-icon.png` browser/phone icons · `og-image.png` link-preview picture (1200x630).

## Not done
No Privacy Policy or Terms page (the app stores will want a privacy page later). No social links, no real app-store buttons, no analytics. The phone picture is a drawn mock-up with sample names, not the real app. Page text about features is the plan for the app, not a finished product, so check it before launch.
