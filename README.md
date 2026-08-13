# Peplix legal website

Static, Vercel-ready website for Peplix by Edge Hog.

## Public routes

- `/` — legal/support landing page
- `/privacy/` — Privacy Policy
- `/terms/` — Terms of Use
- `/delete-account/` — external Google Play account/data deletion resource
- `/support/` — support and subscription help

## Deploy to Vercel

Import this GitHub repository in Vercel. No build command or output directory is required.

After deployment, replace the relative entries in `sitemap.xml` with the production origin and
set these app environment values:

```text
EXPO_PUBLIC_PRIVACY_POLICY_URL=https://your-domain/privacy/
EXPO_PUBLIC_TERMS_URL=https://your-domain/terms/
```

Use `https://your-domain/delete-account/` for Google Play's account deletion URL and
`https://your-domain/support/` for the store support URL.

## Before production

The current public contact address is `qubsetups@gmail.com`. Replace it everywhere if Edge Hog
adopts a dedicated support/privacy address. Have qualified counsel review the policy and terms for
the operator's legal entity, jurisdiction and target markets.
