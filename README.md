# hearth-www

Public website for [Hearth](https://hearth.murcur.io), a privacy-first AI journal for Android.

Deployed on **Cloudflare Pages**, served at **https://hearth.murcur.io** (custom domain bound from `murcur.io` zone). Auto-deploys on push to `main`.

## Pages

- `/` — placeholder landing page (will grow into a proper marketing site closer to launch).
- `/privacy/` — privacy policy. **This is the URL the Hearth Play Store listing links to and the URL the app opens from Settings → About → Privacy policy.** Update both the Play listing and `SettingsLinks.kt` in lockstep if the path here ever changes.

## Stack

Plain HTML + CSS. No build step, no JS, no analytics, no tracking. Fonts loaded from Google Fonts (Newsreader for headings, Geist + Geist Mono for body and code) to match the Hearth in-app brand.

## Editing the privacy policy

The canonical source-of-truth lives in the (private) Hearth app repo at `docs/store/privacy-policy.md`. When that doc changes, the HTML here needs to be re-rendered manually — there is no automation between the two repos. Two reasons it stays manual:

1. The HTML here is rendered with public-facing wording (drops the "this is source text" internal preamble that lives in the markdown).
2. Cross-referencing a private repo from a public Pages build would require giving Cloudflare a token; not worth the security surface for a doc that updates once or twice a year.

When you update the policy:

1. Edit `docs/store/privacy-policy.md` in the Hearth repo.
2. Re-render the HTML at `privacy/index.html` here (preserving the existing structural changes — eyebrow nav, no internal preamble, footer link back to home, fonts).
3. Bump the "Last updated" date in both.
4. Commit + push here. Cloudflare Pages deploys within ~30 seconds.

## Local preview

Open `index.html` or `privacy/index.html` directly in a browser. No server needed.
