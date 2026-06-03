# Donor Portal — Install & Brand Guide

A generic, re-brandable Luminate Online (LO) "Supporter Centre" — a logged-in donor
self-service portal. This guide takes you from the templated files in this repo to a
working portal in your Luminate Online instance.

---

## 0. What this package is

A Luminate Online Supporter Centre with three tabs: **My Giving**, **My Contact
Information**, **My Communication**. Built entirely from PageBuilder reusable content
blocks + a template wrapper, driven by the `luminateExtend` JS library against the
Convio Open APIs.

```
.
├── INSTALL.md               ← you are here
├── brand.config.md          ← the {{TOKEN}} table — fill this in first
├── theme.css                ← styles (edit :root vars to re-colour)
├── blocks/
│   ├── meta.html            → reusable block: reus_supporter_centre_meta
│   ├── header.html          → reusable block: reus_supporter_centre_header
│   ├── footer.html          → reusable block: reus_supporter_centre_footer
│   ├── js.html              → reusable block: reus_supporter_centre_js
│   ├── page-wrapper.html    → the PageBuilder template body
│   └── content.html         → the page content (rendered via [[S63:N]])
└── partials/
    └── region-select.html   ← province/state + country <select> lists
```

---

## 1. Fill in the brand config

Open `brand.config.md` and complete the **"Your value"** column for every token.
Then find-and-replace each `{{TOKEN}}` → your value across all files. (Tokens are
intentionally invalid in LO until replaced — they will not render as-is.)

Minimum you must set before anything works:

- `{{LO_SECURE_DOMAIN}}` / `{{LO_NONSECURE_DOMAIN}}` — your LO secure/non-secure hostnames
- `{{PAGENAME}}` — the PageBuilder page short name you'll create in step 4
- `{{LO_SERVLET_PATH}}` — your servlet cookie path (e.g. `/<clientname>/site/`)
- `{{CONTENT_BLOCK_ID}}` — the numeric ID of the content block from step 3
- Group / survey / interest IDs (step 5)

For colour/font only, you can skip tokens and just edit `theme.css` `:root`.

---

## 2. Edit the theme

`theme.css` `:root` holds every visual brand value:

```css
--brand-primary: #0066cc;   /* your primary colour */
--brand-font: "Open Sans", sans-serif;
--brand-radius: 50px;       /* button corner */
```

Change those and the whole portal re-colours.

---

## 3. Create the reusable content blocks in LO

In **Content > Documents/Reusable Content** (or PageBuilder reusable content),
create one block per file and paste the (token-replaced) contents:

| LO reusable content name              | File                |
|---------------------------------------|---------------------|
| `reus_supporter_centre_meta`          | `blocks/meta.html`  |
| `reus_supporter_centre_header`        | `blocks/header.html`|
| `reus_supporter_centre_footer`        | `blocks/footer.html`|
| `reus_supporter_centre_stylesheet`    | `theme.css` (wrap in `<style>…</style>`) |
| `reus_supporter_centre_js`            | `blocks/js.html`    |

Then create the **page content** block and note its numeric ID — that number is
your `{{CONTENT_BLOCK_ID}}` (referenced as `[[S63:N]]`):

| LO content                            | File                  |
|---------------------------------------|-----------------------|
| Supporter centre page content         | `blocks/content.html` |

Before saving `content.html`, paste the two `<select>` lists from
`partials/region-select.html` into the four marked `<!-- PASTE: … -->` slots
(province/state + country, in both the billing form and the contact form — note
the differing `name`/`id` per the partial's header comment).

---

## 4. Create the PageBuilder page

1. Create a PageBuilder page; set its **short name** = your `{{PAGENAME}}`.
2. In the page's **config / head injection**, add the meta block:
   `[[S51:reus_supporter_centre_meta]]` (this pulls in CSS, JS, fonts, Bootstrap, FA).
3. In the page **body**, paste `blocks/page-wrapper.html` (token-replaced).
   The wrapper pulls in the header/footer and injects the content via
   `[[S63:{{CONTENT_BLOCK_ID}}]]`.

---

## 5. Map the Luminate object IDs

These are instance-specific — get them from your LO admin and set the tokens:

| Token                       | What it is                          | Where to find it |
|-----------------------------|-------------------------------------|------------------|
| `{{GROUP_MONTHLY_DONORS}}`  | Group ID for sustaining/monthly donors | Constituent360 > Groups |
| `{{SURVEY_RECEIPT}}`        | Survey ID for the receipt request   | Data Management > Surveys |
| `{{SURVEY_UNSUB_FEEDBACK}}` | Survey ID for unsubscribe feedback  | Data Management > Surveys |
| `{{INTEREST_NEWSLETTER/EVENTS/WAREHOUSE}}` | Interest category IDs | Email > Interests |
| `{{DONATION_FORM_ID}}`      | Donation form for the sidebar/CTA   | Fundraising > Donations |

> **Survey question IDs caveat:** the feedback/receipt forms in `content.html` use
> literal Luminate question field names (`question_1364`, `select_question_1364`,
> `radio_question_1364`, `question_3041`, `question_1400`). These are generated by
> your survey when you build it — rebuild the receipt + feedback surveys in your
> instance and replace these field names to match.

---

## 6. Dependencies & notes

- **API key:** the JS uses the server S-tag `[[S0:CONVIO_API_KEY]]` — never paste a
  literal key.
- **Font Awesome:** uses **FA 6 Free** via CDN (no Pro license). Icons use `fas`
  classes. If you have a Pro/Kit license you can swap the CDN line in `meta.html`.
- **jQuery 1.12.4, Bootstrap 3.3.4, Modernizr 2.8.3:** these versions are referenced
  for behaviour parity with the legacy portal. Modernize later as a separate,
  tested step.
- **Bilingual:** this shell is **English-only**. To add French, wrap user-facing
  strings in Luminate's `[[?xfr_CAx::x[[S72:locale]]x:: … :: … ]]` conditional.
- **Credit-card update:** depends on Blackbaud `bbCheckout.2.0.js` + a configured
  merchant account / `{{BLACKBAUD_ZONE}}`. Only renders for monthly donors.
- **Region lists:** standard ISO data. Re-order if your primary market differs.
- **Tax-year list:** hard-coded in `content.html` — update the `<option>` years on
  each deploy (marked with a TODO).

---

## 7. Smoke test checklist

After deploying to your instance, verify logged-in:

- [ ] Page loads styled (CSS block resolved), no console errors
- [ ] Tabs switch; `#giving` / `#contact` URL hashes deep-link correctly
- [ ] Contact form pre-fills `[[S1:…]]` values and saves (check `updateConsResponse`)
- [ ] Interest checkboxes reflect `CAT_*` state and save
- [ ] Opt-in/out toggles; unsubscribe opens the feedback modal
- [ ] Receipt request submits to the survey
- [ ] (Monthly donor) CC update button enables and opens Blackbaud checkout
- [ ] Footer links, social links, logo, favicon all point to your brand
- [ ] Session keep-alive fires (cookie path = your `{{LO_SERVLET_PATH}}`)
