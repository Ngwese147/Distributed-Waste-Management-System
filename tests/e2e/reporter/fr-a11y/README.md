# Feature 44 TEST: PWA, i18n and accessibility (Objective 1)

| | |
|---|---|
| **Author** | Ngwese Amande Ebwe Fidel (GitHub: `Ngwese147`), matricule 20261685 |
| **Group / feature / role** | Group 9 Reporter frontend, Feature 44, TEST |
| **Claim** | issue #39 |
| **Feature 44 team** | IMP: Odile-hol (#41) · DOC: Izuchukwu271 (#40) · TEST: Ngwese147 (#39) |
| **Contract under test** | `docs/api/reporter-pwa.yaml` by Feature 44 IMP (first published in #73; to be re-submitted on `feat/obj1/fr-pwa` after the 1 Dec reset) |
| **Requirements** | `docs/requirements/citizen-field-agent-app.md` (first published in #7): FR-REP-091, NFR-REP-040, 043, 045, 046, 050, 051 |
| **Code under test** | `frontend/reporter/` |

## How to run

```bash
cd tests/e2e/reporter/fr-a11y
pnpm install
pnpm test                      # file checks; browser checks are skipped
```

Browser checks (once the Reporter app can be served):

```bash
pnpm exec playwright install chromium
# start the app first, e.g. in frontend/reporter: pnpm dev  (http://localhost:5173)
REPORTER_URL=http://localhost:5173 pnpm test
# optional: REPORTER_FORM_PATH=/report (default; to confirm with Feature 43 IMP)
```

No Docker is needed.

## For the IMP: what your code must do to pass

A checklist of what these tests check, so Feature 44 IMP (and Feature 43 IMP for the form) can build against it. When you finish, tell me in #102 and I run the tests against your branch: each failing test names the item below that is missing.

### Files in `frontend/reporter/public/`

- [ ] `manifest.webmanifest`: valid JSON with `name`, `short_name` (12 characters max), `start_url`, `display` (`standalone`, `fullscreen`, `minimal-ui` or `browser`) and `icons`
- [ ] Optional `theme_color` / `background_color` as `#RRGGBB`, optional `lang` as `en` or `fr`
- [ ] Icons: at least one `192x192` and one `512x512`, at least one with `"purpose": "maskable"`; each has `src`, `sizes`, `type`
- [ ] Each icon is real: a file that exists in `public/`, or a `data:` URI whose type equals `type`; a PNG really has the size in `sizes`; an SVG really contains `<svg`
- [ ] `locales/en.json` and `locales/fr.json`: every section and key of `TranslationBundle` in the contract (`meta`, `form`, `amount_bucket`, `waste_type`, `location_source`, `errors`, `sync`)
- [ ] `meta.lang` is the file's language, `meta.version` is a whole number of 1 or more
- [ ] No empty label, and `en.json` and `fr.json` have exactly the same keys
- [ ] `offline.html` exists and shows some text
- [ ] `sw.js` installs: every file it pre-caches must exist

### The running form (opened at `/report`)

- [ ] A language selector whose label contains "Language" or "Langue", with options `en` and `fr`; choosing one sets `<html lang>` and is kept after a reload
- [ ] The submit button's text is `form.submit` from the locale file
- [ ] axe finds no WCAG 2.2 A/AA violation, in English and in French (this includes contrast 4.5:1 for text, 3:1 for large text)
- [ ] Every visible field has a visible label linked to it (`<label for>` or `aria-labelledby`)
- [ ] Every button, link and field is at least 24 × 24 px
- [ ] Tab reaches every control and the submit button, with a visible focus (outline or shadow) on each
- [ ] Submitting the empty form sets `aria-invalid="true"` on the wrong fields, each with `aria-describedby` pointing to its error text
- [ ] A live region exists (`aria-live`, `role="status"` or `role="alert"`) for status messages
- [ ] No sideways scrolling on a 320 px wide screen
- [ ] The service worker controls `/report` after the first visit; with no network the form still opens with its labels
- [ ] Offline, a page that is not cached shows `offline.html`
- [ ] Nothing from `/v1/api/locations/reports` is stored in the cache

If a name above does not suit your design (form path, selector label, button text), tell me in #102 and I change the test; don't work around it.

## What is tested

Tests are written **before** the feature is finished (TEST role: "failing tests against the spec before the IMP delivers"), so they fail at first. They must pass once Feature 43 and Feature 44 IMP deliver.

| File | Checks | Rule | Status on `test/obj1/fr-a11y` (1 Dec) |
|---|---|---|---|
| `manifest.spec.ts` | Required fields, `short_name` ≤ 12, allowed `display`, valid colours/`lang` when present, 192×192 + 512×512 icons with one `maskable`, every icon (file in `public/` or `data:` URI) is a real image of its declared `type`, and PNGs **really have the declared size** | `WebAppManifest` schema, NFR-REP-051 | **Fails**: no `manifest.webmanifest` yet (removed by the 1 Dec reset) |
| `locales.spec.ts` | `public/locales/en.json` and `fr.json` exist, contain every `TranslationBundle` key, `meta.lang` matches the file, no empty labels, `en` and `fr` have the same keys | `TranslationBundle` schema, FR-REP-091, NFR-REP-046 | **Fails**: packs not added yet |
| `a11y.spec.ts` | In `en` and `fr`: **axe WCAG 2.2 A/AA scan with zero violations** (includes contrast 4.5:1 / 3:1), every field has a visible linked label. Also: touch targets ≥ 24×24 px, full keyboard use with visible focus, empty submit sets `aria-invalid` + `aria-describedby`, `aria-live` status region, no sideways scrolling at 320 px, language kept after reload and `<html lang>` follows it | Contract "Accessibilité", NFR-REP-040, 043, 045, 050 | **Skipped**: Feature 43 form not merged, app cannot be served |
| `pwa-offline.spec.ts` | The service worker installs and controls the form page; **cold start with no network** opens the form with its translated labels (agreed with Feature 43 TEST in #137); an uncached page shows `/offline.html` offline; `/v1/api/locations/reports` is never cached | Contract `/sw.js` and `/offline.html` (#126) | **Skipped**: needs the served app |

### Cross-check of the tests themselves

To make sure the tests can pass and that they catch real bugs, they were run (outside this PR) against:

- a small **accessible** sample page with correct icons and translation files: **26/26 passed**;
- a **broken** sample page (light amber `#F9A825` text, unlabelled field, 16 px button, `outline: none`, no live region, 600 px wide content, language not saved): **all 10 accessibility tests failed**, each with the expected reason;
- a manifest whose "512x512" icon is really 100×100: **caught**.
- `pwa-offline.spec.ts` (6 Dec) against small sample apps: a correct service worker **4/4 passed**; no service worker **4/4 failed**; a service worker that caches report API calls failed only the "never cached" test; the `sw.js` from #126 **4/4 failed** because `cache.addAll` pre-caches `/offline.html`, which doesn't exist yet, so the install fails (**4/4 passed** once an `offline.html` was added).

### Still to add

1. Screen-reader flow: a report can be completed using only accessible names (NFR-REP-045).
2. Sync states (`offline`, `queued`, `syncing`, `synced`, `failed`) are actually announced in the live region.
