# Budget App — OAuth redirect site

This tiny static site exists only to make Plaid OAuth work on iOS. Plaid requires the
OAuth **redirect URI** to be a real HTTPS **Universal Link** on a domain you control,
backed by an Apple App Site Association (AASA) file. See Phase 3 in `../STATUS.md`.

## Files
- `.well-known/apple-app-site-association` — ties the domain to the iOS app (no extension,
  must be served as JSON over HTTPS with **no redirects**).
- `plaid/index.html` — fallback page at the redirect path `https://<domain>/plaid/`.

## Before hosting — fill in two placeholders
1. In `.well-known/apple-app-site-association`, replace **`REPLACE_WITH_TEAMID`** with the
   Apple Developer **Team ID** (10 chars, e.g. `A1B2C3D4E5`). Find it at
   developer.apple.com → Membership, or in Xcode → Signing. Final appID looks like
   `A1B2C3D4E5.com.harshstacy.budget.app`.
2. In `../ios/project.yml`, replace **`REPLACE_WITH_DOMAIN`** with the bare domain
   (e.g. `budget.example.com`), then re-run `xcodegen generate` in `../ios`.

## Hosting — GitHub Pages on a subdomain (fits our setup: portfolio on GH Pages, DNS at Squarespace)

Use a **dedicated repo** so the `.nojekyll` file here can't affect the Jekyll portfolio repo.
Subdomain used below: `link.<domain>` (pick any; keep it consistent everywhere).

1. Create a new **public** GitHub repo (e.g. `budget-oauth`).
2. Put the contents of this `web/` folder at the **repo root**:
   `.well-known/apple-app-site-association`, `plaid/index.html`, `.nojekyll`, and `CNAME`.
   - `.nojekyll` (empty) makes GH Pages serve the dot-folder `.well-known/`.
   - `CNAME` must contain exactly one line: `link.<domain>`.
3. Repo **Settings → Pages**: Source = Deploy from branch, `main` / root.
4. Repo **Settings → Pages → Custom domain**: enter `link.<domain>`; tick **Enforce HTTPS**
   (available once DNS resolves + the cert is issued — can take minutes to ~1 hour).
5. **Squarespace DNS** (where this domain is managed) → add a **CNAME** record:
   Host/Name `link`  →  Value `<github-username>.github.io`  (TTL default).
6. Verify (give it a few minutes after DNS + HTTPS):
   - `https://link.<domain>/.well-known/apple-app-site-association` → the JSON, **200, no redirect**.
     (Modern iOS accepts plain JSON; content-type need not be exact.)
   - `https://link.<domain>/plaid/` → the fallback page.
   - Apple's CDN copy (after the app is installed once):
     `https://app-site-association.cdn-apple.com/a/v1/link.<domain>`

## Register with Plaid
- Plaid Dashboard → **Build → API → Allowed redirect URIs → Configure → Add New URI**
- Enter exactly: `https://<domain>/plaid/`  (match this string everywhere — trailing slash matters)
- Set the Supabase function secret so the server passes it:
  `supabase secrets set PLAID_OAUTH_REDIRECT_URI=https://<domain>/plaid/`

## Notes
- Universal Links are unreliable on the iOS **Simulator** — test OAuth on a **physical device**.
- Removing/breaking the AASA file breaks OAuth until restored.
