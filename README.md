# Luminate Online Donor Portal and Service Centre

A re-brandable donor self-service portal for **Blackbaud Luminate Online** (PageBuilder).
A product shell that can be re-skinned per brand by editing one config file.

## What it does

A logged-in donor portal with three tabs — **My Giving**, **My Contact Information**,
**My Communication** — running on Luminate's `luminateExtend` JS against the Convio
Open APIs:

- Update contact information and password
- Manage email subscriptions / interest categories
- Email opt-in / opt-out with unsubscribe feedback survey
- Request a tax receipt
- Update recurring-gift credit card (via Blackbaud secure checkout)

## Structure

```
.
├── INSTALL.md               start here to deploy
├── brand.config.md          the {{TOKEN}} vocabulary; fill in per brand
├── theme.css                styles; edit :root vars to re-colour
├── blocks/                  meta · header · footer · js · page-wrapper · content
└── partials/region-select.html   shared province/state + country lists
```

## Re-brand in three moves

1. Fill in `brand.config.md` and find-replace the `{{TOKENS}}`.
2. Set your colours/font in `theme.css` `:root`.
3. Follow `INSTALL.md` to create the LO content blocks & page.

## Notes

- Luminate S-tags are preserved — the shell drops into PageBuilder; re-brand is a config swap.
- English-only (bilingual support can be layered back in via locale conditionals).
- Font Awesome 6 Free (no Pro license required).
- The API key is supplied by the server S-tag `[[S0:CONVIO_API_KEY]]` — never hardcode it.
