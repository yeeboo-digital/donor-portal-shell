# Brand Configuration — Token Vocabulary

**This is the single swap point for branding the donor portal.**

To stand up the portal for a brand: fill in the "Your value" column, then
find-and-replace each `{{TOKEN}}` across the repo with that value.
(The CSS design tokens live in `theme.css` `:root` — edit them there directly.)

Tokens use `{{HANDLEBARS}}` style. They are **not valid in Luminate until replaced** —
the tokenized blocks are templates, not drop-in code.

The "Example" column uses an illustrative placeholder brand ("Evergreen Foundation")
to show the expected format. Replace with your real values.

---

## A. Organization identity

| Token | Example | Your value | Used in |
|---|---|---|---|
| `{{ORG_NAME}}` | Evergreen Foundation | | footer |
| `{{ORG_SHORT_NAME}}` | Evergreen | | wrapper, content, js |
| `{{ORG_LONG_NAME}}` | The Evergreen Foundation | | wrapper |
| `{{ORG_LOGO_URL}}` | ../custom/general/images/logo.png | | header, footer |
| `{{ORG_LOGO_ALT}}` | Evergreen Foundation logo - home link | | header |
| `{{ORG_FAVICON_URL}}` | ../custom/general/images/favicon.ico | | meta |
| `{{ORG_HOME_URL}}` | https://www.example.org | | header |
| `{{ORG_ADDRESS}}` | 123 Example Street, Anytown, Region A1B 2C3 | | footer |
| `{{ORG_PHONE}}` | 1 (800) 555-0100 | | footer |
| `{{ORG_CHARITY_REG}}` | 12345 6789 RR0001 | | footer |
| `{{ORG_META_DESCRIPTION}}` | Evergreen Foundation supports communities in need. | | meta |
| `{{ORG_OG_SITE_NAME}}` | Evergreen Foundation | | meta |
| `{{ORG_TWITTER_HANDLE}}` | @evergreen | | meta |
| `{{ORG_SHARE_IMAGE}}` | [[S51:reus_general_wrapper_shareimage]] | | meta |
| `{{PORTAL_TITLE}}` | Supporter Centre | | wrapper |
| `{{BANNER_IMAGE_URL}}` | ../images/content/pagebuilder/portal-banner.jpg | | wrapper |
| `{{BANNER_IMAGE_ALT}}` | Supporter centre banner image | | wrapper |

## B. Domains & paths (Luminate Online instance)

| Token | Example | Your value | Used in |
|---|---|---|---|
| `{{LO_SECURE_DOMAIN}}` | secure.example.org | | wrapper, js, content |
| `{{LO_NONSECURE_DOMAIN}}` | www.example.org | | js, content |
| `{{LO_SERVLET_PATH}}` | /clientname/site/ | | wrapper (keepAlive cookie path) |
| `{{LO_JSESSION_COOKIE}}` | JSESSIONID | | wrapper |
| `{{BLACKBAUD_ZONE}}` | p-xxx01 | | js (CC update) |

## C. Luminate IDs & assets

| Token | Example | Your value | Used in |
|---|---|---|---|
| `{{PAGENAME}}` | supportercentre | | wrapper, js |
| `{{API_KEY_TAG}}` | [[S0:CONVIO_API_KEY]] | (keep S-tag; never hardcode) | js |
| `{{CONTENT_BLOCK_ID}}` | 3 | | wrapper |
| `{{GROUP_MONTHLY_DONORS}}` | 00000 | | content |
| `{{SURVEY_RECEIPT}}` | 0000 | | content, js |
| `{{SURVEY_UNSUB_FEEDBACK}}` | 0000 | | content, js |
| `{{INTEREST_NEWSLETTER}}` | 0000 | | content |
| `{{INTEREST_EVENTS}}` | 0000 | | content |
| `{{INTEREST_WAREHOUSE}}` | 0000 | | content |
| `{{DONATION_FORM_ID}}` | 0000 | | wrapper (sidebar Donate) |

## D. Navigation & marketing links

| Token | Example | Your value |
|---|---|---|
| `{{LINK_DONATE}}` | https://www.example.org/donate |  |
| `{{LINK_FUNDRAISE}}` | https://www.example.org/fundraise |  |
| `{{LINK_MORE_WAYS}}` | https://www.example.org/ways-to-give |  |
| `{{LINK_DONOR_FAQS}}` | https://www.example.org/faqs |  |
| `{{LINK_DONOR_SERVICES}}` | https://www.example.org/donor-services |  |
| `{{LINK_REGISTER}}` | https://www.example.org/register |  |
| `{{LINK_TERMS}}` | https://www.example.org/terms |  |
| `{{LINK_PRIVACY}}` | https://www.example.org/privacy |  |
| `{{LINK_COOKIES}}` | https://www.example.org/cookies |  |
| `{{LINK_ACCESSIBILITY}}` | https://www.example.org/accessibility |  |
| `{{LINK_CONTACT}}` | https://www.example.org/contact |  |

## E. Social media

| Token | Example | Your value |
|---|---|---|
| `{{SOCIAL_FACEBOOK}}` | https://facebook.com/yourorg |  |
| `{{SOCIAL_INSTAGRAM}}` | https://instagram.com/yourorg |  |
| `{{SOCIAL_LINKEDIN}}` | https://linkedin.com/company/yourorg |  |
| `{{SOCIAL_TWITTER}}` | https://twitter.com/yourorg |  |

## F. Design tokens → see `theme.css` `:root`

These are CSS custom properties, not find-replace tokens:

| CSS var | Example | Notes |
|---|---|---|
| `--brand-primary` | `#0066cc` | primary brand colour — buttons, links, tab active, headings |
| `--brand-primary-dark` | `#004f9e` | button hover |
| `--brand-ink` | `#000` | body text |
| `--brand-ink-soft` | `#222` | secondary text / hover |
| `--brand-muted` | `#444` | footer copyright, idle icons |
| `--brand-tab-idle` | `#eee` | inactive tab background |
| `--brand-font` | `"Open Sans", sans-serif` | global font |
| `--brand-radius` | `50px` | pill buttons |
| `--brand-border` | `#ccc` | inputs/checkboxes |

---

## Deploy notes
- **Bilingual:** this shell is English-only. To add a second language, wrap
  user-facing strings in Luminate's `[[?xfr_CAx::x[[S72:locale]]x:: … :: … ]]` conditional.
- **API key:** never hardcode — keep the `[[S0:CONVIO_API_KEY]]` server S-tag.
- **Stale data to refresh on deploy:** tax-year `<option>` list (in `content.html`),
  region/country lists (in `partials/region-select.html`).
- **Survey question field names** (`question_1364`, `question_3041`, etc. in
  `content.html`) are generated per-survey — rebuild your surveys and match the names.
