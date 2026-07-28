# Mooncircle Site

The marketing and legal site for [mooncircle.app](https://mooncircle.app) — the
companion to the Mooncircle iOS app (`../Moon Circle`).

Plain static HTML. No build step, no framework, no dependencies. Each page is a
single self-contained file with its CSS inlined in a `<style>` block.

## Pages

| File | URL | Purpose |
|---|---|---|
| `index.html` | `/` | Landing page |
| `support.html` | `/support` | Support contact + FAQ. Linked from the App Store listing. |
| `privacy.html` | `/privacy` | Privacy Policy. **Required by App Store Connect to submit the app**, and used on the Google OAuth consent screen. |
| `terms.html` | `/terms` | Terms & Conditions, leading with the entertainment-purposes-only disclaimer. |

`vercel.json` sets `cleanUrls`, which is what makes `/privacy` work rather than
`/privacy.html`.

## Deploying

```bash
npx vercel deploy --prod
```

The folder is linked to the Vercel project `mooncircle-site`, which owns the
`mooncircle.app` domain. Deploying replaces the whole site, so keep every page in
this folder — a deploy that's missing `support.html` would take that page down.

## Keeping the legal copy in sync

`privacy.html` and `terms.html` mirror the in-app screens at
`../Moon Circle/app/privacy.tsx` and `../Moon Circle/app/terms.tsx`. The copy is
duplicated, not shared, so **edit both** when it changes — a user comparing the
app's policy to the website should not find two different documents.

## Design

Matches the app: EB Garamond for headings, DM Sans for body, cream `#F6E9CB`
background, ink `#0F0404`, gold `#B8997B` accent. Inner pages use a 560px column.
