# Landing page — Changelog

> Language: English. Proper names not translated. Every change logged here (Definition of Done).

## 2026-12-01 - Google Partner tab: no line under the bar, no hover underline

- **What (PM feedback on #58):**
  - **No line between the bar and the tab.** The tab used to start on the
    header's border row and cover it with a 1px inset shadow in the page
    color; over the translucent bar that row never matched and read as a
    line. Now, on pages with the tab, the header's own bottom border is
    transparent and the bar's edge is drawn as two segments left and right
    of the tab (`.brand-wrap::before/::after`, reaching past the viewport,
    clipped by `overflow-x: clip` on the header). Under the tab there is no
    edge at all, so the bar's frosted background runs straight into the
    tab's and the edge continues down the tab's sides. Behind
    `:has(.brand-wrap)`: a browser without `:has()` keeps the plain border.
  - **Phones:** while the tab tucks away, `app.js` adds `.tab-tucking` to
    `.brand-wrap` and the edge runs across the whole bar on top of the tab,
    so the tab slides behind the bar's edge; full edge once it is hidden.
  - **No underline on hover** (header tab and footer pill). Hover feedback
    is the hint; the footer pill keeps its accent border.
  - **Bar edge back to full strength everywhere** (incl. `/docs`): the
    frosted `.site-header::before` from #58 extended 1px under the border
    and, painted above it, washed it out. It now stops at the border
    (`inset: 0`).
- **Verified:** 20 pages x 7 widths (320 to 1920): header border
  transparent, segments end exactly at the tab's edges, tab starts on the
  edge row, no horizontal scroll; `/docs` keeps a solid 1px border. Light +
  Dark seam checked at 2x; hover (hint, no underline); phone tuck (edge over
  the sliding tab, hidden at full tuck, back at 0).

## 2026-12-01 - "Google Partner" tab on the header bar + shorter footer badge

- **What:**
  - **Header (PM 2026-12-01).** A small "Google Partner" tab hanging from
    the header bar under the logo, on all four page sources (home,
    `/pricing`, `/banners-generator`, `/form`) x5 locales. It is a piece of
    the bar: flat top merged into it (starts on the bar's border line and
    paints over it, so the bar's bottom edge runs into the tab's sides),
    rounded bottom corners (12px), the same frosted background, and it is
    sticky with the header. Shape after the PM's reference (a tab like
    "Financial Services"). **Exactly the logo's width** (PM): the logo link
    and the tab share a `.brand-wrap` that stretches to the bar's height, so
    the tab is `top: 100%; left: 0; right: 0` of it, content centered. The
    widest labels (fr "Partenaire Google", ca "Partner de Google", ~131px
    with the icon) fit the 149px logo with >= 6.8px to spare; at <= 360px
    (logo 136px) the tab uses 11.5px text, a 13px icon and 4px side padding.
    **Phones (<= 680px):** the tab tucks under the bar as the page scrolls
    down, 1:1 with the scroll offset (`app.js` sets `--tuck` on rAF;
    `translateY(-tuck)` + `clip-path: inset(tuck 0 0 0)` so it slides behind
    the bar's edge), `visibility: hidden` once fully tucked (out of the tab
    order), back at the top of the page. Desktop keeps it in place.
    Iterations: a free pill below the bar, then a tab at the bar's left edge;
    PM asked for it to be part of the navbar, then logo-wide.
  - **Header background moved to `.site-header::before`.** An element with
    `backdrop-filter` is a "backdrop root": a frosted child (the tab) would
    blur only the header, not the page under it. The pseudo-element carries
    the same `--header-bg` / `--header-blur` (extends 1px under the border
    like a normal background); look unchanged on every page incl. `/docs`.
    The mobile menus got `z-index: 2` so they cover the tab.
  - **Footer.** The badge + separate "View partner profile" link became one
    link: the "Google Partner" pill itself.
  - **One link component, `.partner-pill`** (header look `.partner-tab`,
    footer look = pill): badge-check icon + label, links to
    `https://cloud.google.com/find-a-partner/partner/signature-cat` (same
    tab, like the Status link). Hint `.partner-tip` ("View partner profile"
    and translations) shows under it on hover (pointer devices only,
    `@media (hover: hover)`) and on keyboard focus.
  - **i18n keys renamed** (no longer footer-only): `footer.partner` ->
    `partner.label`, `footer.partnerLink` -> `partner.hint`. Copy unchanged.
  - Old classes `.partner-badge` / `.partner-link` removed.
- **Why:** the partner status as a trust signal at the top of every page, not
  only in the footer; a cleaner footer.
- **A11y (WCAG 1.4.13):** the hint is a child of the link, so the accessible
  name reads "Google Partner, View partner profile"; it is hoverable (an
  invisible bridge spans the 8px gap), persistent, and dismissible with Esc
  (`app.js` adds `.tip-off` until the pointer or focus leaves). Visible
  `:focus-visible` ring in `--accent-ink`. Tab order: the header pill comes
  right after the header controls.
- **Verified:** 20 pages x 11 widths (320 to 1440, incl. 360/361 and
  680/681) x SF and Inter: the tab spans exactly the logo (left and right
  edge within 0.5px), the label fits, the tab starts exactly on the bar's
  border line, keeps
  >= 43px (mobile) / 64px (desktop) above the first content at scroll 0,
  never wraps, no horizontal scroll, the hints stay on screen, and the open
  mobile menu covers it. Phone tuck checked in a real 375px viewport
  (12px scroll = 12px tucked, hidden from 29px, back at 0; 681px stays).
  Sticky + frosted over scrolled content, hover,
  keyboard focus and Esc checked; Light + Dark, 320 to 1280px.

## 2026-11-30 - Pricing calculator fits a 320px viewport

- **What:** at 320px (WCAG reflow) the pricing block (home `#pricing` and
  `/pricing`) was wider than the screen on pl / fr / cat (348 / 327 / 325px
  with SF, +8px with Inter), so the whole page scrolled sideways. Cause: the
  calculator's total row (`.calc-total`, "20,00 USD / miesiąc") never
  wrapped, became the card's min-content, and the single `1fr` grid track
  grew to it; tier rows and CTA buttons then stretched to that width.
  Fixes in `style.css`:
  - `.calc-total` wraps (`/ month` drops under the amount) and `.amount`
    gets `min-width: 0; overflow-wrap: anywhere` as a last-resort guard, so
    it no longer dictates the track width.
  - `@media (max-width: 440px)`: calculator padding `24px 20px`, amount
    `2.2rem` (was 2.6rem), tier rows `14px 16px` with the unit (`/ user /
    mo`) on its own right-aligned line under the price, CTA buttons may wrap
    their label (`white-space: normal`) instead of widening the column.
  - `app.js` `renderPricing()`: the no-break space Intl puts before a
    trailing currency code ("55 032,00 USD", "55 032,00 $US") becomes a
    plain space, so a big total wraps before the currency instead of inside
    the number. Group separators stay no-break.
- **Why:** pre-existing bug found while re-measuring layouts for Inter
  (same PR as the font change, landingpage#57); PM asked to fix it here.
- **Scope:** landingpage only. Desktop / tablet (two-column pricing) look
  unchanged.
- **Verified:** 10 pages with a calculator x 13 widths (320 to 1280) x SF and
  Inter x 5 seat counts (1, 25, 400, 10 000, 100 000): no horizontal overflow;
  amount breaks only before the currency (100 000 seats on 320px). Light +
  Dark checked.

## 2026-11-30 - Inter outside Apple platforms + "Google Partner" badge in the footer

- **What:**
  - **UI font per platform (PM 2026-11-30).** New `--font-sans` token in
    `style.css`: `-apple-system, BlinkMacSystemFont, "Inter Variable",
    "Inter Fallback", ui-sans-serif, system-ui, "Segoe UI", sans-serif` +
    emoji fonts. macOS/iOS keep SF Pro exactly as before (the two Apple-only
    names resolve there and nowhere else); Windows, Linux and Android render
    Inter instead of Segoe UI / DejaVu / Roboto. Inter is self-hosted:
    `assets/fonts/inter-5.3.0-latin-wght.woff2` (47 KB) and
    `inter-5.3.0-latin-ext-wght.woff2` (83 KB), byte-identical to the app's
    `@fontsource-variable/inter` 5.3.0 files, OFL-1.1 license next to them.
    `body`, the hero's `.sig-hint`, the Worker's cookie banner
    (`var(--font-sans, ...)`) and the standalone `404.html` (inline
    `@font-face`, latin only) use the new stack. Docs and legal pages inherit
    it from `style.css`. Untouched on purpose: the banner generator's output
    fonts (user-chosen), the confirmation email (email clients), monospace
    snippets.
  - **"Google Partner" in the footer (PM 2026-11-30).** Under the footer logo
    on all four page sources (home, `/pricing`, `/banners-generator`,
    `/form`) x5 locales: a Lucide `badge-check` outline icon + "Google
    Partner" (`footer.partner`), and below it a link to
    `https://cloud.google.com/find-a-partner/partner/signature-cat`
    (`footer.partnerLink`: "View partner profile" / "Zobacz profil partnera" /
    "Partnerprofil ansehen" / "Voir le profil partenaire" / "Consulta el
    perfil de partner"), with an outline arrow-up-right icon. Same-tab like
    the footer's Status link. PM chose the footer over the header (no header
    height change) and a descriptive label over a bare URL.
- **Why:** consistent typography for non-Mac visitors; Google Cloud partner
  listing as a trust signal.
- **Scope:** landingpage (+ the Worker's banner CSS string). App counterpart:
  signaturecat/app#250.
- **Design impact:** body font only (no token/color change). New footer
  classes `.footer-partner`, `.partner-badge` (ink, 600), `.partner-link`
  (muted, accent underline like the other inline links, ink on hover).
  Light + Dark checked.
- **Performance impact:** Apple: zero (verified: 0 font requests on macOS).
  Other OSes: first visit downloads latin (47 KB, every page) + latin-ext
  (83 KB, only on pages with Polish/Catalan/... letters), then cached.
  `font-display: swap`; "Inter Fallback" = local Arial with next/font's
  metric overrides (size-adjust 107.89%), measured swap width delta 1.6%
  vs 5-6% for Arial/Segoe UI. No preload (would cost every Mac the bytes).
  CSP unchanged (`font-src 'self'`).
- **A11y:** badge icon `aria-hidden`, link has a text label (no bare URL),
  `:focus-visible` outline in `--accent-ink`; link text 5.3:1 (light) /
  6.9:1 (dark). The header layout tiers were re-measured with Inter (see
  README "Layout tiers").

## 2026-11-13 - Catalan landing pages at `/cat` (locale `ca`)

- **What:**
  - **New landing locale: Catalan.** All four landing pages are generated in
    Catalan: `/cat`, `/cat/pricing`, `/cat/banners-generator`, `/cat/form`
    (all three form modes: lead, `?topic=demo`, `?topic=help`). Copy: a full
    `ca:` block in `assets/js/i18n.js` (all 394 `en` keys), informal "tu"
    register, Catalan Gmail UI labels in the how-to answer (Configuració,
    Mostra tota la configuració, Signatura), "galetes" for cookies.
  - **Locale code vs path:** the code is the ISO `ca` (`<html lang>`,
    `hreflang="ca"`, `og:locale` `ca_ES`, JSON-LD `inLanguage`,
    `Content-Language`, `sigcat_locale=ca`, GTM `content_language: 'ca'`),
    the URL segment is `cat` (PM 2026-11-13). One map in three places:
    `SEGMENT` (`build.mjs`), `SEGMENT_LOCALE` (`app.js`), `LOCALE_PATH` /
    `pageLang()` (`worker.js`).
  - **Automatic language selection (Worker):** `/` 302s to `/cat` when the
    `sigcat_locale` cookie is `ca` or the first supported `Accept-Language`
    subtag is `ca` (`ca-ES`, `ca-ES-valencia`, `es-ES,ca;q=0.8` - there is no
    Spanish site), exactly like pl/de/fr.
  - **Language switcher:** `CA Català` added to the desktop menu and the
    in-menu list on every page (x4 sources); the reciprocal hreflang cluster,
    `og:locale:alternate` and `sitemap.xml` (4 new URLs, every entry now lists 5
    language alternates + x-default) cover Catalan on all pages of every locale.
  - **What Catalan links to instead (no Catalan version exists):** docs ->
    the English `/docs` (`DOCS_LOCALES`; `docs.desc` says the docs are in
    English); app login / trial links -> `lang=en` (`APP_LANG`; the app only
    knows en/pl/de/fr); cookie banner policy link -> `/en/policy`
    (`POLICY_LOCALES`); footer legal links -> `/legal` as on every locale.
    The app, the docs and the legal documents are NOT translated (PM scope).
  - **Worker:** Catalan cookie-banner copy (`BANNER_I18N.ca`) and Catalan
    confirmation emails for the contact/help form (`MAIL_COPY.ca`). New tests:
    root redirect to `/cat` (cookie + `Accept-Language` variants),
    `pageLang()` (`/cat` -> `ca`, `/ca` and `/catalog` -> `en`), Catalan banner
    + `/en/policy` link; the email suites now run x5. Fixed a latent test bug:
    the copy-in-HTML assertions escaped apostrophes as `&#39;` (first one
    only) while `esc()` emits `&#x27;` - invisible until Catalan, whose copy is
    full of apostrophes.
  - **Small fixes on the way:** the banner-generator lead sends the page
    locale from `<html lang>` (it sent the raw path segment, which would have
    been `cat`); `contact-form.js` `FORM_PATH_RE` knows `/cat/form` (keeps the
    form mode across a language switch).
- **Why:** PM request 2026-11-13 - a Catalan landing that opens on its own for
  Catalan browsers, same structure as the other translations.
- **Scope:** landingpage (pages, Worker, emails). Not the app, not `/docs`,
  not legal.
- **Design impact:** none - same markup and tokens (Light/Dark); Catalan uses
  the feature tiles like de/fr and the pl/de/fr header tiers (links collapse
  below 1180px; measured at 1181px: links end at 737px, buttons start at
  800px). No CSS/JS restamp beyond `app.js`, `contact-form.js`,
  `banner-generator.js` and `i18n.js` (`?v=` hashes changed on every page).
- **Performance impact:** `i18n.js` grows by the Catalan block (one more
  dictionary, same as each existing locale); nothing else.
- **A11y:** `<html lang="ca">` on every Catalan page (screen readers switch
  voice); no text clipped (checked for overflow on every `/cat` page at
  1280px) and no horizontal scroll at 320px on any of the six `/cat` page
  variants; the form errors and the help-form urgency labels are Catalan.

## 2026-11-12 - Navbar: "Try for free" first; app login links carry the page language

- **What:**
  - **Button order (PM):** "Try for free" (primary) now sits left of "Log in"
    (ghost) in every landing header, x4 locales. Same markup, swapped; the
    mobile tiers are unchanged ("Log in" still moves into the menu at 680px
    and below, so the bar keeps "Try for free").
  - **`lang=<page locale>` on app login links** (DevSecOps nit 1 from
    signaturecat/app#247): `build.mjs` appends `lang=en|pl|de|fr` to every
    `https://app.signature.cat/login` link (navbar, in-menu "Log in", trial
    CTAs), e.g. `/pl` -> `login?intent=signup&amp;lang=pl`. Idempotent (an
    existing `lang` is replaced, `&amp;` in the attribute). The app counterpart
    (signaturecat/app#248) renders the login screen and its "Book a demo" button in that language;
    before, both followed the browser language, so a visitor on `/pl` with an
    English browser got an English screen and the English demo form.
- **Why:** PM request 2026-11-12 (order) + review nit on app#247 (language).
- **Scope:** landingpage
- **Design impact:** none beyond the order (same tokens Light/Dark).
- **Performance impact:** none (HTML only, no CSS/JS change, no restamp).
- **A11y:** DOM order = visual order (Tab reaches "Try for free" first).
  Verified: sweep 16 widths x 7 pages (no header overflow, order correct at
  every tier), Light + Dark at 1440px.

## 2026-11-12 - Header "Log in" + "Try for free", docs band below the FAQ, `content_language` for GTM/GA4, `/form?topic=demo`

- **What:**
  - **Header (all landing pages, x4 locales):** the single "Get started"
    button is replaced by **Log in** (`nav.login`: Log in / Zaloguj /
    Anmelden / Se connecter, ghost) -> `app.signature.cat/login` and **Try
    for free** (`nav.trial`: Try for free / Wypróbuj bezpłatnie / Kostenlos
    testen / Essai gratuit, primary) -> `app.signature.cat/login?intent=signup`.
    Both open the same app login screen; `intent=signup` makes the app show
    the sign-up wording and a "Book a demo" button (signaturecat/app#247). The trial CTAs in the page body (hero "Get
    started", "Start free trial" x2 pricing tables, docs band, /pricing and
    banner-generator bands) point to the same sign-up URL; the footer "Open
    app" stays plain. `nav.cta` removed x4 (no longer used).
  - **Responsive header:** `.nav` may run wider than the content column
    (max-width 1280px, PM OK 2026-11-12). The primary links collapse into the
    hamburger menu below 1180px for pl/de/fr and 980px for en (measured
    full-bar widths: pl ~1100px, de/fr ~1075px, en ~910px of viewport). At
    680px and below "Log in" moves into the menu (`.nav-login-m`, next to the
    language picker); the button gets compact; at 440px and below it shows a
    short label (`nav.trialShort`: Try free / Wypróbuj / Testen / Essayer);
    360px and below tightens the wordmark and gaps. The hamburger no longer
    shrinks (`flex: none`; prod squeezed it to 18px wide at 375px in pl).
    Sweep over 23 widths (320-1600px) x 10 pages: no horizontal scroll from
    the header, nothing clipped or wrapped.
  - **Home page:** the "Take a look at the documentation" band (`#docs`) moves
    from before the FAQ to the very bottom of `<main>`, below the FAQ. Same
    ids, so `#docs` / `#faq` deep links keep working.
  - **`content_language` for GTM / GA4:** the consent script in the Worker
    pushes `{content_language: 'en'|'pl'|'de'|'fr'}` (page language from the
    path, same value as `Content-Language`) right before the `gtm.js` start
    event, so every tag can read it from the first `page_view`;
    `generate_lead` carries it too. Still nothing before opt-in. **GA4 gets
    it only after the container forwards it** (Data Layer Variable + Google
    tag configuration parameter + GA4 custom dimension, steps in
    `cloudflare/README.md`).
  - **`/form?topic=demo`:** new lead topic for the app's "Book a demo" button:
    own H1 / sub / page title (`cf.demo.*` x4, set before first paint like
    help mode), the language switch keeps the topic, Worker accepts `demo`
    (Slack header "New contact request: Book a demo"), confirmation email
    topic label + intro x4. Notion rows unchanged (topic is not a column).
  - `node build.mjs` + `node build-docs.mjs`: wide `?v=` restamp (`style.css`
    changed; docs pages only get the new stamp).
- **Why:** PM request 2026-11-12 (separate log-in and trial entry points,
  docs band order, page language in analytics, demo booking from the app).
- **Scope:** landingpage (+ Worker `cloudflare/`)
- **Design impact:** header buttons use the existing `.btn-ghost` /
  `.btn-primary` tokens (Light/Dark), nav buttons a bit tighter (10px 18px).
  New `.nav-login-m`, `.nav-trial-full/short`, `.cf-demo-only/.cf-nodemo`.
- **Performance impact:** CSS only + ~40 bytes of inline JS on `/form`; no
  new requests, no layout shift (all variants decided by CSS / before first
  paint).
- **A11y:** ink on cream for both buttons and the in-menu "Log in"
  (AA+); hidden label variants are `display:none`, so the accessible name is
  the visible label; browser default focus rings (no outline suppression);
  no new motion. Tests: `node --test cloudflare/worker.test.mjs` 48/48
  (new: content_language per locale + before gtm.js + not before consent,
  demo topic parity form <-> Worker <-> emails).

## 2026-11-10 - English home page gets the feature card deck (five graphics)

- **What:**
  - The English root (`/`) now presents the "Everything you need to manage
    email signatures across your company" section the way `/pl` does: the
    interactive six-tile grid is replaced by the fanned card-deck carousel
    (`.feat-deck`), filled with five English marketing graphics: "Set
    consistent signatures...", "Match signatures to department, job title,
    language or location", "Automatically update employee data from Google
    Workspace", "Delegate management of signatures...", "Signatures attach
    directly in Gmail". `/pl` keeps its four slides; `/de` and `/fr` keep the
    interactive grid.
  - **Locale gate generalized:** each deck carries its own `lang`
    attribute; `html:not(:lang(xx)) .feat-shots[lang="xx"]` hides a deck
    outside its locale and the grid is hidden on `pl` and `en`.
  - **Deck geometry follows the card count:** `--deck-rest` (cards - 1)
    replaces the hard-coded `3` in the card width; a five-card deck is
    detected with `:has(> .feat-card:nth-child(5))`. The deck grows wider
    instead of shrinking its cards (`max-width: 520px + rest * 56px`: 688px
    for /pl, unchanged; 744px for the English deck), so the active card is
    520px on both locales. Under 752px the five-card deck uses 24px slivers
    (four-card deck: 30px, unchanged) so the active card keeps about the same
    phone width (250px at a 390px viewport, no horizontal scroll).
  - **JS:** `initFeatDeck()` wires up every `.feat-deck` on the page (was:
    the first one only); the hidden deck stays inert (zero-width bail-out).
  - **Build (`build.mjs`):** the Polish-only `data-featsrc -> src` swap is
    replaced by an ownership rule: an image at
    `/assets/img/feat/<locale>-*.webp` gets a real `src` only in its own
    locale's render and `data-featsrc` everywhere else. The swap runs both
    ways because the en output overwrites the authored source (the English
    images come back with `src` set and must lose it for pl/de/fr).
    Idempotency assertion passes; the Polish branding banner
    (`pl-baner-employer-branding.webp`) follows the same rule, so its
    behaviour is unchanged.
  - **Assets:** five 1080x1080 PNGs from PM encoded as WebP q82
    (`assets/img/feat/en-*.webp`, 30-44 KB each, ~181 KB total).
  - `node build.mjs` restamped the `?v=` hashes of `style.css` / `app.js`
    on every page (the wide diff outside `index.html`).
- **Why:** PM request 2026-11-10 - align the English landing page with the
  Polish one using the English versions of the graphics.
- **Scope:** landingpage (English home page; /pl rendering unchanged, /de
  and /fr unchanged)
- **Design impact:** same deck component, card size and interactions as
  /pl (cursor zones now five, wheel, swipe, arrow keys). Graphics are baked
  light-theme (cream), as on /pl.
- **Performance impact:** +~181 KB of lazy WebP on `/` only (verified: /pl,
  /de and /fr request none of the English files; / requests none of the
  Polish ones). The six interactive tiles' demos stay idle on `/`
  (display:none never intersects).
- **A11y:** the deck is a focusable region (`aria-roledescription=
  "carousel"`, English label naming the five slides and the arrow keys);
  every slide has a descriptive English alt (headline + pictured UI).
  Note: slide 2 ("Match signatures...") shows a Polish UI dialog inside the
  graphic ("Nowy szablon", "Domyślny", "Dalej"...) - flagged to PM.

## 2026-09-27 - Google Tag Manager (GTM-PD5TQCBR) replaces the direct GA4 loader, same consent gate

- **What:**
  - The injected consent script loads the **Google Tag Manager** container
    `GTM-PD5TQCBR` (`GTM_CONTAINER_ID` in `cloudflare/worker.js`) instead of
    `gtag.js` for `G-8M16LHQXQP`; GA4 is now configured inside the container
    (Google tag). Same BASIC consent mode as before: `gtm.js` is appended ONLY
    after the analytics opt-in, preceded by `gtag('consent','default')`
    (analytics granted, every ad signal denied) and the `gtm.js` start event;
    withdrawal still fires the consent update to denied and deletes the
    `_ga` / `_ga_*` cookies.
  - Nonce-aware loader, as in Google's CSP guide: `gtm.js` carries the
    request nonce and GTM propagates it to the scripts it injects.
  - No `<noscript>` GTM iframe on purpose: it would load without consent.
  - Contact form: the `generate_lead` conversion is pushed to the dataLayer
    (`{event: 'generate_lead', form_topic}`) instead of `gtag('event')`; a GA4
    Event tag in the container sends it to GA4. `node build.mjs` restamped
    `contact-form.js?v=` on the form pages.
  - CSP per Google's "Use Tag Manager with a Content Security Policy" guide
    (container + GA4 without Ads features + Preview Mode): `connect-src`
    gets `*.google.com` (subsumes the previous `*.analytics.google.com` and
    adds `www.google.com`, which the container needs); Preview Mode hosts
    `tagmanager.google.com` (script + style), `fonts.googleapis.com` (style),
    `fonts.gstatic.com` + `data:` (font), `ssl.gstatic.com` +
    `www.gstatic.com` (img). Still no `'unsafe-inline'` scripts and no
    `'unsafe-eval'`; every other header (HSTS, X-Frame-Options, COOP,
    Referrer-Policy, Permissions-Policy, `frame-ancestors`) is unchanged.
  - Tests: 6 new in `cloudflare/worker.test.mjs` (CSP pins; the consent
    script run against a DOM stub: nothing before opt-in, consent defaults
    before the container, nonce on `gtm.js`, stored opt-in / opt-out,
    withdrawal; no noscript / gtag.js markup; the form event), each held by a
    negative control (7 mutants, all caught).
- **Why:** PM request 2026-09-27 - GA4 is to be managed from GTM
  (`GTM-PD5TQCBR`), with the consent behaviour and the security headers kept.
- **Scope:** landingpage (edge Worker, `assets/js/contact-form.js`, generated
  `/form` pages x4, docs)
- **Design impact:** none (banner markup and copy unchanged).
- **Performance impact:** only for visitors who opted in, loaded async after
  the banner script: one extra script, `gtm.js` (117 KB gzip for the still
  empty container, grows with the tags), on top of the gtag.js that GA4
  needs (195 KB gzip, as before). Visitors without consent still make no
  Google request at all.
- **A11y:** none.
- **Before merge (PM):** the published container is EMPTY today (the live
  `gtm.js?id=GTM-PD5TQCBR` has no tags). Add the Google tag (`G-8M16LHQXQP`)
  and the `generate_lead` GA4 Event tag and PUBLISH first, otherwise GA4
  stops collecting the moment this deploys (`cloudflare/README.md`,
  "Container rules").

## 2026-09-27 - Contact form v2: company field, help mode from the docs, Notion lead rows, confirmation emails (x4)

- **What:**
  - **Company name** (required, lead mode) sits right before organization
    size; the form grid is now Name / Email + Phone / Company + Size /
    description. `parseContact()` validates it (1-120 characters) and it
    reaches Slack, Notion and the confirmation email.
  - **Help mode** `/form?topic=help` - the **Help** button on every docs page
    (`helpFormHref()` in `build-docs.mjs`, localized per docs locale) opens it:
    full name, email, optional phone, urgency (low / normal / high / critical)
    and a required description (10-2000); no company, size or marketing
    opt-in. An inline `<head>` script sets `html[data-cf-mode="help"]` and the
    help `data-i18n-title` before first paint; `.cf-lead-only` /
    `.cf-help-only` are CSS-toggled, so both variants ship baked and localized.
    Dual-variant controls get `aria-labelledby`/`aria-describedby` pointed at
    the active variant. The same-origin docs referrer (path only) travels as
    ticket context. Help-mode `mailto:` fallbacks use their own subject
    (`data-subject-key`, new build.mjs rule).
  - **Worker `POST /api/help-requests`** (`parseHelp`, `helpSlackMessage`,
    `handleHelpRequest`): mandatory Turnstile bound to cData `help-form`,
    SEPARATE Slack webhook `SLACK_HELP_WEBHOOK_URL` (never falls back to the
    leads channel), no Notion, no marketing audience, no booking step.
  - **Notion** (`cloudflare/notion.js`): one row per lead via
    `POST /v1/pages` (Notion-Version 2026-03-11, data source or database
    parent), columns Klient / Info / Kanał / Phone / Email / Wielkość - osoby /
    Kontakt / Status / Data / Język exactly as specified, `Data` = Warsaw local
    time with `time_zone`, 5 s timeout, no retry. Insert-only token: never
    overwrites, cannot dedupe (documented). A lead is delivered when Slack OR
    Notion accepted it; a Notion failure is flagged in the Slack message.
  - **Confirmation emails** (`cloudflare/confirmation-email.js`): lead + help,
    4 locales, rendered in code on the app's email layout (team guidelines:
    tables, role=presentation, one h1, lang/dir x2, hidden preheader, dark
    mode, 320px stacked summary, text part, legal footer, no marketing, no
    unsubscribe), sent via Resend from `contact@signature.cat` in the
    background; `RESEND_SEND_API_KEY` (sending-only) preferred over
    `RESEND_API_KEY`. New `assets/img/email-logo.png` (80x80, 7.9 KB vs the
    812 KB logo the app emails load).
  - `User-Agent` on every Resend call (Resend rejects requests without one -
    also fixes the banner gate's audience call), timeouts on Slack/Notion/Resend.
  - Rate limits (`[[ratelimits]]`, optional in code): `CONTACT_RL` 5
    requests / 60 s per IP (IPv6 per /64) per endpoint, and `CONTACT_RCPT_RL`
    one confirmation email per recipient address per minute (over it only the
    email is skipped; the request is still delivered).
  - Hardening after a multi-agent review (17 confirmed findings): invisible
    and bidi characters stripped in both the Worker and the form (a test pins
    the shared regex), request body capped while streaming (not only via
    `Content-Length`), Slack text blocks `verbatim` (a plain `@channel` stays
    text), Notion timeouts / 5xx reported as UNCONFIRMED instead of FAILED
    (and a 503 with `committed_resource_id` counts as added), confirmation
    emails defang URL- and domain-like tokens in echoed free text, greet by
    first name only when it is letters, wrap long addresses at 320px and, with
    the marketing opt-in, tell a stranger how to get the address removed. The
    language switch on `/form` keeps `?topic=` (a help request stays a help
    request) and the docs page context survives it (sessionStorage).
  - Docs: `get-help.md` x4 points to the help form; public changelog
    "September 2026" x4 gains the help form, the confirmation email and the
    privacy policy update.
  - **Privacy Policy 1.3** (effective 27.09.2026, PL binding + EN/DE/FR
    line-aligned translations in `legal/src/`, pages rebuilt with
    `build-legal.mjs`): describes everything signature.cat does with personal
    data today - contact form (CRM rows, team notifications, booking calendar),
    help form, confirmation emails, banner generator + mailing list (consent
    under art. 6(1)(a) GDPR + art. 398 PKE), Turnstile and rate limits, status
    page, site hosting, the full cookie/storage table (art. 399 PKE), separate
    right-to-object and consent-withdrawal paragraphs, Cloudflare and Google as
    independent controllers, DPF/SCC wording, lead retention (12 months after
    the last contact without cooperation), a narrowly scoped same-day-effect
    rule in pkt 15; plus app-side corrections found on the way (GIF uploads
    20 MB, email outbox 90 days, app localStorage, email provider location
    USA). Reviewed by three independent lenses (code accuracy, GDPR/PKE,
    Polish) before translation; each translation verified separately.
  - Booking step: a note right below the embedded Google calendar says Google
    may store its own cookies (`cf.done.bookingNote` x4, links the policy).
  - Consent wording: the Polish marketing opt-ins (contact form, banner
    generator) now name the channel ("na podany adres e-mail", art. 398 PKE).
  - Confirmation emails x4: a separate footer line on the right to object
    (art. 21(4) GDPR - first communication).
  - **Resend Contacts API** instead of the legacy
    `POST /audiences/{id}/contacts` (removed from Resend's OpenAPI spec on
    2026-02-23, no longer documented, no sunset date): both opt-in paths create
    the contact with `POST /contacts` + `segments: [{id}]` and then make the
    membership explicit with `POST /contacts/{contact id}/segments/{id}` (the
    id from the create answer; the address only as the fallback - it stays
    out of URLs), because it is undocumented whether a create for an existing
    address applies `segments`. Names only when present, 8 s timeouts, log
    lines with the caller and Resend's error name (never the address). New
    variable names `RESEND_SEGMENT_ID` / `RESEND_CONTACT_SEGMENT_ID`; the
    `*_AUDIENCE_ID` names are still read (expected to be the same ids after
    Resend's rename - DevOps confirms with `GET /segments/{id}` before merge).
    Contract taken from the Resend docs and cross-checked against the official
    SDK sources and their recorded API traffic; reviewed by two independent
    lenses (0 confirmed defects; the hardening suggestions applied); 4 new
    tests plus a source guard, each part with a negative control.
- **Why:** PM request 2026-09-27 (four points: company field, Notion, confirmation
  email, help form from the docs with its own Slack channel).
- **Scope:** landingpage (`legal/src/*privacy*` + `/pl/policy`, `/{en,de,fr}/policy`,
  `form.html` + `/form` x4, `assets/js/contact-form.js`,
  `assets/js/i18n.js`, `assets/css/style.css`, `build.mjs`, `build-docs.mjs`,
  `cloudflare/*`, `docs-src/**/get-help.md`, `docs-src/**/changelog.md`,
  `assets/img/email-logo.png`, READMEs; regenerated pages/docs).
- **Design impact:** lead/help variants on existing `.cf-*` tokens; select
  placeholder colour no longer depends on `required` (`:has`). Email on the
  app's tokens (light/dark verified, 320px verified).
- **Performance impact:** Worker bundle 22 -> 65 KiB (email copy x4 +
  templates; 19 KiB gzip); `contact-form.js` still only on `/form`. Lead latency + one
  Notion call (<= 5 s timeout) before Slack.
- **Tests:** `node --test cloudflare/worker.test.mjs` - 40 tests; each
  review fix has a negative control (reverting it fails a test).
- **A11y:** required flags per mode, explicit label/description binding for
  dual-variant controls, localized page title per mode; emails: lang/dir,
  one h1, role=presentation, AA contrast in both schemes.

## 2026-09-26 - Contact form (/form) with Slack delivery + booking step, "Custom pricing" CTA, Founders banner removed (x4)

- **What:**
  - **New page `/form`** (`/pl|de|fr/form`, source `form.html`, 4th entry in
    `PAGES`, `ContactPage` JSON-LD, sitemap priority 0.5/0.4, `cf.*` keys x4).
    Step 1 is a form - full name, work email, phone, organization size
    (estimated headcount; ranges 1-50 / 51-120 / 121-300 / 301-1000 /
    1001-5000 / 5000+, aligned with the pricing tiers), optional description
    and a separate, unticked-by-default marketing opt-in. Step 2, after a
    successful submit, embeds the Google Calendar appointment schedule
    returned by the Worker (`BOOKING_URL`), full width, with an "open in a
    new tab" fallback; without `BOOKING_URL` the form ends on a thank-you
    note. Logic in the new `assets/js/contact-form.js` (validation mirrors
    the Worker, Turnstile explicit render + `interaction-only` + reset after
    a failed submit, 20 s timeout, GA4 `generate_lead` only with analytics
    consent).
  - **Worker:** `POST /api/contact-requests` (`handleContactRequest`):
    validation/normalization, canonical Turnstile siteverify (same widget as
    the banner gate) that is MANDATORY for this endpoint (PM follow-up
    2026-09-26: "zabezpiecz formularz TURNSTILE_SECRET"): it fails closed
    (`503 turnstile_unconfigured` without the secret, nothing forwarded),
    caps tokens at Cloudflare's 2048 characters, and binds every token to
    this host + the widget action `turnstile-spin-v2` + the form's `cData`
    `contact-form` (`403 turnstile_mismatch` otherwise - a token solved on
    another page or a dev host with the same sitekey cannot be replayed);
    the banner gate stays best-effort. Then a Slack Block Kit message to
    `SLACK_WEBHOOK_URL` (mrkdwn
    escaping, unfurl off; Slack failure = visible 502 so nothing is lost
    silently), Resend audience contact ONLY with the opt-in (background
    `waitUntil`, never fails the request), `booking` in the success answer.
    Shared helpers extracted (`jsonResponse`, `turnstileRejection`,
    `addResendContact`) - the banner-lead endpoint keeps its contract, and a
    siteverify or Resend network error now answers JSON (503/502) instead of
    an uncaught 500. CSP `frame-src` + `https://calendar.google.com`.
    `wrangler.toml`: `keep_vars = true` (see Why). New zero-dep tests:
    `node --test cloudflare/worker.test.mjs` (17 tests; negative controls
    run: dropping the opt-in guard, the Slack escaping, the fail-closed
    branch, the hostname or cData binding and the token cap each fail a
    test).
  - **CTAs:** "Book a call" (home band) no longer opens `mailto:` - it goes
    to `/form?topic=call`; the new "Custom pricing" button (`pricing.custom`
    x4: Custom pricing / Indywidualna wycena / Individuelles Angebot / Tarif
    sur mesure) sits right under "Start free trial" in the tier column on
    BOTH pricing sections (home `#pricing` + `/pricing`) and goes to
    `/form?topic=pricing`. The topic reaches the Slack message.
  - **Pricing column alignment:** the two CTAs live in `.tiers-cta`, pinned
    to the bottom of the tier column (`margin-top: auto`); with the grid's
    stretch, the calculator card's bottom edge equals the last button's
    bottom edge in every locale and width (measured 1440px: 1233 = 1233 on
    `/pl/pricing`, 5567 = 5567 on `/pl`).
  - **`/pricing`: Founders edition banner removed** (markup, `.founders*`
    CSS, `initFoundersBar()` in `app.js`, `pp.founders.*` x4). Founders
    wording also left `pp.meta.desc`, the EN og:description and the closing
    band (`pp.band.title/desc` x4 now sell the 14-day trial). The hero head
    lost its bottom margin so the gap to the next section is the standard
    section padding again.
  - `build.mjs`: cross-page link localization keeps query strings and knows
    `/form`; the mailto subject rule applies to every `mailto:` anchor (the
    two email fallbacks on `/form`); optional per-page sitemap `priority`.
  - `build-docs.mjs`: `llms.txt` "Optional" lists the contact page.
  - Public changelog `/docs/changelog` x4: new "September 2026" section
    (custom pricing, book a call via the form, and the technical/backend
    work since 2026-08-19 summarized as "Performance optimizations", per PM).
- **Why:** PM request 2026-09-26 - a real contact funnel instead of mailto
  (leads in Slack for the team, opted-in addresses in the Resend marketing
  audience, a booking step), a custom-pricing path for larger organizations,
  one consistent pricing block on both pages, and the end of the Founders
  banner. `keep_vars`: Workers Builds runs `wrangler deploy` on every push to
  `main`, which by default replaces plain-text dashboard variables with the
  config's (empty) `[vars]`.
- **Scope:** landingpage (`form.html` + generated `/form` x4,
  `assets/js/contact-form.js`, `assets/js/app.js`, `assets/js/i18n.js`,
  `assets/css/style.css`, `index.html`, `pricing.html`, `build.mjs`,
  `build-docs.mjs`, `cloudflare/*`, `docs-src/**/changelog.md`, READMEs;
  regenerated pages, docs and sitemaps - the wide HTML diff is mostly the new
  `?v=` stamps).
- **Design impact:** new `.cf-*` block (card + fields on existing tokens,
  Light/Dark verified); new token `--bad-ink` (red AS TEXT: light #b42318,
  6.2:1 on cream; dark = `--bad` #ff6b61, 5.4:1) - `--bad` #d6453d was 4.1:1
  as text; the banner gate's error line moved to `--bad-ink` too. Ghost
  button for "Custom pricing" (secondary to the trial CTA).
- **Performance impact:** `contact-form.js` (11 KB, 4 KB gzip, loaded only on `/form`);
  the Turnstile script loads only on the first interaction with the form; the
  booking iframe only after a successful submit. Founders JS/CSS removed.
  No new asset on the home or pricing pages.
- **A11y:** labels bound to every control, inline errors via
  `aria-describedby` + `aria-invalid`, focus moves to the first invalid field
  and, on success, to the step-2 heading; `role=alert` for send errors with a
  technical-details disclosure; ink-border + pink-halo focus ring with a
  transparent outline kept for forced-colors mode; mobile 375px: single
  column, no horizontal overflow; iframe has a localized `title`.

## 2026-09-17 - Docs: full-bleed layout (sidebar pinned to the screen edge, wider reading block)

- **What:** the `/docs` shell no longer sits in a centred 1440px box. The
  sidebar nav is pinned to the left edge of the viewport (like
  docs.railway.com) and the reading block (article + "On this page" TOC) is
  centred in the remaining width, capped by a token so line length stays
  readable on ultra-wide screens. Implementation in `assets/css/docs.css`
  only (no template change): `.docs-shell` is a five-track grid
  `sidebar | gutter | article | toc | gutter` with explicit `grid-column`
  placement; the two `1fr` gutters share leftover space (that centres the
  block) and the grid fills the article's fixed cap before the gutters, so
  when width runs out the gutters hit their minimum first and only then the
  article narrows. Tokens on `.docs-shell`: `--docs-sidebar-w` 264px (250px
  under 1180px), `--docs-article-max` 880px (was a hard `max-width: 780px`
  on `.docs-main`), `--docs-toc-w` 260px (220px list + 40px breathing room,
  the former column gap now lives in the TOC padding), `--docs-gutter-min`
  40px, `--docs-gutter-end-min` 24px. Topbar is full-bleed too, so the brand
  sits over the sidebar. Breakpoints unchanged in behaviour: under 1180px the
  TOC folds away (four tracks), under 860px the single-column drawer layout
  resets every item to track 1. Measured: 1920px -> article 880px starting at
  x=522 (Railway: x=534), TOC 220px at the block's right edge; 1440px ->
  article 800px; 1280px -> 656px (before 680px); 1024px -> 674px (before
  698px); 768px -> full width, drawer off-canvas. Sticky sidebar/TOC keep
  working (same row).
- **Also:** `build-docs.mjs` now stamps first-party `/assets/*.css|js`
  references with `?v=<sha256[0..10]>` exactly like `build.mjs` does since
  PR #36 - docs pages had no cache-busting, so this very stylesheet change
  would have paired fresh markup with the 4h-cached old `docs.css` at the
  edge. Deterministic and idempotent (rebuilding twice yields no diff); the
  wide HTML diff of this change is query strings only. The `style.css` hash
  matches the one `build.mjs` writes on the home pages (same algorithm, same
  bytes). Stamped output is what `assertClean` inspects, so the served bytes
  are the asserted bytes.
- **Why:** PM request 2026-09-17 - on large screens the docs shrank the
  content to a narrow strip in the middle with the nav floating 240px from
  the edge; it should use the screen like Railway's docs do (limits, but a
  rectangle of content under the navbar, nav pinned to the side).
- **Scope:** landingpage (docs only: `assets/css/docs.css`, `build-docs.mjs`,
  regenerated `/docs/**`, `/pl|de|fr/docs/**`).
- **Design impact:** layout only; tokens/colours untouched, Light/Dark
  verified. `--docs-article-max` is the knob if PM wants a narrower measure.
- **Performance impact:** none at runtime (pure CSS grid, no JS); the `?v=`
  stamps make CSS/JS deploys take effect immediately instead of after the
  edge/browser TTL.
- **A11y:** DOM order and focus order unchanged (sidebar, article, TOC);
  skip link, drawer and scroll-spy untouched. Line length at the cap is
  about 110 characters at 15.5px - within common docs practice, but wider
  than the 80-character comfort zone; flagged to PM.

## 2026-08-16 - Polish /pricing band headline: "Zdobądź swój rabat Founders"

- **What:** the Polish closing-band H2 on `/pl/pricing` (`pp.band.title`)
  changes from "Zablokuj swój rabat Founders" to "Zdobądź swój rabat
  Founders" (capitalized as a heading). Source edit in `assets/js/i18n.js` +
  `node build.mjs` rebuild (the wide diff is only the new `?v=` cache-busting
  stamp of `i18n.js` across pages). EN/DE/FR keep their current "Lock in..."
  equivalents - flagged to PM whether they should follow.
- **Why:** PM request 2026-08-16.
- **Scope:** landingpage (Polish pricing page copy)
- **Design impact / Performance / A11y:** none.

## 2026-08-12 - Polish deck: cards 1/4 smaller

- **What:** the deck narrows 860px -> 688px, so each card renders ~520px
instead of ~692px (exactly 75%); sliver width unchanged (still 56px / 30px
mobile), mobile layout untouched (viewport-bound below the new max-width).
- **Why:** PM request 2026-08-12.
- **Scope:** landingpage (Polish home page)
- **Design impact / Performance / A11y:** none beyond the size.

## 2026-08-12 - Polish branding mockup shows the real employer-branding banner

- **What:** On `/pl` the rotating three-slide text banner inside the branding
  section's signature mockup is replaced by the real employer-branding banner
  graphic ("Employer branding w każdym wysłanym mailu / Sprawdź
  signature.cat"), sized to the same slot (full card width, same top margin,
  radius and glass border; `width`/`height` attributes keep the aspect - no
  CLS). Same locale gate (`html:lang(pl)`) and `data-featsrc` mechanism as
  the feature deck: other locales keep the animation and never download the
  image. Asset: 1350x300 PNG resized to 1000px and encoded as WebP q82
  (14 KB) with a descriptive Polish alt.
- **Why:** PM request 2026-08-12 - show the real banner on the Polish page.
- **Scope:** landingpage (Polish home page; en/de/fr unchanged)
- **Design impact:** none outside /pl; the animated demo stays elsewhere.
- **Performance impact:** +14 KB lazy WebP on /pl; the banner animation
  (initAdBanner) stays idle there (its element is display:none, the
  IntersectionObserver never fires).
- **A11y:** static image with descriptive Polish alt replaces a decorative
  animation; reduced-motion users on /pl now see identical content to
  everyone else.

## 2026-08-12 - Wordmark reverted to "SignatureCat"

- **What:** The brand lockups go back to "SignatureCat" everywhere (landing
  header/footer x3 pages, docs header, legal header) - a clean revert of
  yesterday's wordmark change (PM decision; the deck changes from the same
  PR stay). The rebuilt pages also re-stamp the `?v=` asset hashes, which
  the plain revert had rolled back to pre-deck values (they would have
  pointed the pages at the stale cached stylesheet).
- **Why:** PM 2026-08-12: keep "SignatureCat" as the written logo.
- **Scope:** landingpage (all locales incl. docs and legal)
- **Design impact:** wordmark back to the product-name form.
- **Performance impact:** none.
- **A11y:** logo alts/aria-labels restored with the wordmark.

## 2026-08-11 - Polish feature tiles become a fanned card-deck carousel

- **What:** The four Polish marketing graphics no longer sit in a 2x2 grid:
  they form a horizontal deck of cards laid flat (`.feat-deck`). The active
  card is fully visible; every other card always peeks out as a
  `--deck-peek`-wide sliver (56px desktop / 30px under 752px) - cards
  before the active one anchored to the left edge, cards after it pinned to
  the right, like a fanned deck. Interactions (`initFeatDeck` in app.js):
  - **Cursor position picks the card**: the deck is split into four equal
    zones - far left shows the first card, far right the last. Zones do
    not move with the cards, so there is no feedback jitter.
  - **Wheel steps one card per gesture** (direction-aware, inertia tail
    swallowed); the page only stops scrolling when a step actually
    happens, so the deck never traps scrolling at its ends.
  - **Touch devices swipe horizontally** (42px threshold, multiple steps
    per long drag); vertical pans stay native via `touch-action: pan-y`.
  - **Arrow keys** work when the deck is focused (`tabindex="0"`, visible
    focus ring, `aria-roledescription="karuzela"` + Polish label).
  - Cards move with `translateX` + z-index only (one formula, no layout
    thrash); transitions are transform/box-shadow, so the global
    `prefers-reduced-motion` kill turns the glide into a snap.
  - Layout trick: the first card stays in flow (gives the deck its
    height), the rest are absolute; the deck clips overflowing right-hand
    cards to their slivers (`overflow: hidden` + bottom padding so the
    active card's drop shadow survives the clip).
- **Why:** PM request 2026-08-11 (follow-up to the 2x2 grid): a playful,
  browsable presentation of the four slides that keeps the section compact.
- **Scope:** landingpage (Polish home page only; en/de/fr untouched)
- **Design impact:** deck max-width 760px centred; active card lifted with
  a stronger shadow; same locale gate (`html:lang(pl)`) and data-featsrc
  image mechanism as before.
- **Performance impact:** no new assets; the same four WebP files; JS adds
  one mousemove/wheel/pointer listener set on a single element.
- **A11y:** keyboard operable with visible focus; each slide keeps its
  descriptive Polish alt text; wheel capture releases at the deck ends;
  reduced motion snaps instead of gliding.

## 2026-08-11 - Polish home page: feature tiles replaced with four marketing graphics

- **What:** On `/pl` only, the interactive feature grid (six tiles incl. the
  liquid-glass demos) is replaced by four self-contained marketing graphics
  (the PM's carousel slides 2-5, in the carousel's own order): "Ustaw spójne
  podpisy", "Dopasuj podpisy do działu...", "Automatycznie aktualizuj dane...",
  "Deleguj zarządzanie podpisami...". Implementation:
  - **Pure-CSS locale gate:** both grids ship in the one authored source;
    `html:lang(pl)` shows `.feat-shots` and hides the `.grid-3`, every other
    locale the inverse. No per-locale markup branching in the build beyond
    one attribute swap (below).
  - **No wasted bytes on other locales:** Chrome downloads `loading="lazy"`
    images even inside `display:none` subtrees, so the authored markup
    carries the URL in `data-featsrc` (no `src`) and `build.mjs`
    materializes the real `src` only in the Polish render - the served
    Polish HTML keeps real `src` for image SEO, en/de/fr fetch nothing
    (verified: 0 requests).
  - **Assets:** carousel PDF pages rendered at 1080x1080 and encoded as
    WebP q82 (28-40 KB each, ~140 KB total) at
    `assets/img/feat/pl-*.webp`; `width`/`height` + `loading="lazy"` +
    `decoding="async"` on every image (no CLS).
  - **SEO/A11y alt text (Polish)** on each image: the slide's visible
    headline plus a short description of the pictured UI.
  - Tiles are `.card.card-shot` (zero padding, image fills the rounded
    card); 2x2 grid on desktop, 1 column under 752px (existing `.grid-2`
    breakpoints).
- **Why:** PM request 2026-08-11 - the Polish market page tests the
  carousel graphics as the feature presentation; other locales keep the
  interactive tiles.
- **Scope:** landingpage (Polish home page; en/de/fr rendering unchanged)
- **Design impact:** graphics are baked light-theme (cream) - on dark mode
  /pl they render as bright cards, accepted for this test.
- **Performance impact:** +4 lazy WebP images (~140 KB) on /pl only; zero
  new requests on other locales; demo JS stays idle on /pl (its grid is
  display:none, observers never fire).
- **A11y:** descriptive Polish alt text on every graphic (the slides carry
  their text baked into the image, so alt restates it); no interactive
  content lost - the graphics are static and the veiled demos remain on the
  other locales.

## 2026-08-11 - Feature tiles: liquid-glass reveal, demo loops tied to reveal, constant tile height

- **What:** Home page feature tiles 1-3 (all four locales):
  - **Liquid-glass veil.** Each demo tile hides its content behind a frosted
    layer (`.tile-veil`: `backdrop-filter: blur(14px) saturate(150%)` over a
    translucent `--surface` wash) showing only the centred tile title.
    Hovering (or focusing - the tiles now carry `tabindex="0"` with a visible
    `:focus-visible` ring) melts the veil away and hides the title; leaving
    the tile brings the glass and the title back. On touch devices
    (`hover: none`) the tiles reveal themselves while scrolled into view
    (IntersectionObserver, threshold 0.55) and veil again on the way out.
    One controller (`initTileVeils` in `app.js`) owns the `.is-revealed`
    state and broadcasts a `tilereveal` CustomEvent the demos subscribe to.
  - **Demos run only while revealed.** Tile 1's fill demo and tile 3's
    conditional-tags demo start on reveal and freeze (and reset) when the
    tile is veiled; tile 2's variables marquee toggles
    `animation-play-state` and its value chips expand under `.is-revealed`
    (the old `:hover` / `(hover: none)` rules are gone). Under the veil
    nothing animates, so the permanent blur layers cost nothing extra.
  - **Tile 1 loops.** The `{{firstname}}/{{lastname}}` demo now cycles
    continuously while revealed: staggered fill -> hold ~2.4s -> revert to
    placeholders -> pause ~1.1s -> repeat (it used to fill once on hover and
    stop). Every pending timeout is tracked, so veiling the tile can never
    leave a stale half-swap behind.
  - **Tile 3 keeps a constant height.** The demo box is pinned at init to
    its tallest (raw) height, measured live (`block.offsetHeight`), so the
    "value absent" phase that collapses the phone line no longer shrinks the
    card or the whole grid row - correct for every locale and platform font
    without magic numbers.
  - **Guaranteed description/demo distance.** The demos sit at the card
    bottom via `margin-top: auto`, which collapsed to zero once a locale's
    copy filled the card; the description paragraph now carries
    `margin-bottom: 14px` as a floor (verified: 14px on the Polish tile 3).
  - **Tile 3 description rewritten** in all four locales to describe what
    the animation actually shows (conditional tags keeping or removing the
    phone section) instead of the old HTML-editor/versions copy.
- **Why:** PM batch 2026-08-11: tiles should read as calm glass cards until
  the visitor asks for the demo; the delete animation resized the grid row;
  tile 1's demo dead-ended after one fill; tile 3's copy did not match its
  animation.
- **Scope:** landingpage (home page x4 locales)
- **Design impact:** new `.tile-veil` glass layer (Light: translucent
  surface wash; Dark: same tokens over stone-800) consistent with the hero
  glassmorphism; `@supports` fallback to a near-opaque wash where
  `backdrop-filter` is unsupported.
- **Performance impact:** no new JS libraries; one IntersectionObserver on
  touch devices; demos pause under the veil (less continuous animation than
  before, when the marquee and the conditional loop ran whenever on
  screen); the veil fade is opacity-only.
- **A11y:** tiles are keyboard-focusable with a visible focus ring and the
  veil melts on focus; the veil layer is `aria-hidden` (SR users read the
  unchanged card content); reduced motion keeps the static presentations
  (filled values / "present" state) and the global transition kill makes
  the veil toggle instant.

## 2026-08-11 - Cache-busting for first-party CSS/JS in built pages

- **What:** `build.mjs` now appends a content-hash query string
  (`?v=<sha256[0..10]>`) to every root-absolute `/assets/*.css|js` reference
  in the pages it renders (stylesheet + preload + scripts, x4 locales x3
  pages). Hashes are deterministic, so the build stays idempotent; an
  existing `?v=` is replaced, never stacked. The edge Worker already passes
  query strings to the origin and GitHub Pages ignores them - no infra
  change.
- **Why:** documents are served `no-cache` by the Worker, but `/assets/*`
  sits under the zone's 4h browser TTL. Deploying PR #35 served the NEW
  markup with the STALE stylesheet for a while: the fresh H1 `<mark>`
  rendered with the UA's yellow highlight until the edge entry expired.
  With versioned URLs every asset revision is a cold cache key in the edge
  AND in browsers the moment the new HTML lands, closing this whole class
  of deploy mismatch (including clients that cached the stale file during
  the window).
- **Scope:** landingpage (build pipeline; served pages change only by the
  query strings)
- **Design impact:** none
- **Performance impact:** none at runtime (same files, same caching TTLs);
  first visit after a CSS/JS change re-downloads only the changed file.
- **A11y:** n/a

## 2026-08-11 - Home hero: accent highlight + possessive back, trial check dropped, scroll-following smudges, one-at-a-time FAQ

- **What:** Home page only, all four locales (PM batch 2026-08-11):
  - **Hero H1 accent highlight.** The key phrase ("Gmail signatures" / "podpisami
    Gmail" / "Gmail-Signaturen" / "signatures Gmail") sits on a marker-style
    accent bar with rounded corners (sample-driven; corners rounded on PM
    follow-up): a `<mark class="hl-accent">` whose background is a
    bottom-anchored rounded bar (0.48em tall, 0.13em radius). `border-radius`
    cannot round a bar that is only part of an inline box's background, so the
    rounded rectangle is composed from bottom-anchored background layers (two
    bands + four quarter-circle corners; same-color overlaps are invisible).
    A small inline bleed (`padding-inline` + negative margin) and
    `box-decoration-break: clone` give a wrapped phrase a complete rounded bar
    on each fragment. The build's `[data-i18n]` applier
    asserts text-only elements, so `hero.title` was retired and the H1 is now
    three fragments: `hero.titlePre` / `hero.titleHl` / `hero.titlePost`.
  - **Possessive restored in the H1** (PM decision, reverses the 2026-08-08
    tweak): "in your Google Workspace" / "w Twoim Google Workspace" /
    "in Ihrem Google Workspace"; French returns to its earlier word order
    "de votre Google Workspace de façon centralisée".
  - **Hero badge "No charge during the trial" (`hero.meta2`) removed** in all
    four locales; "14-day free trial" and "Servers in the EU" stay. The FAQ
    answer about trial billing is untouched (it is the fuller statement).
  - **Background smudges follow the scroll.** New `body.home::before` fixed
    layer (two subtle accent radial-gradients, 12% / 9% mix) keeps the colour
    wash in the viewport below the fold; the hero's own smudges got stronger
    (18/10% -> 26/15%) so the very top stays the most saturated. Scoped by the
    new `class="home"` on the home page body - /pricing and /banners-generator
    are untouched.
  - **FAQ opens one answer at a time.** The seven `<details>` share
    `name="faq"` - the native exclusive-accordion attribute, zero JS. Browsers
    without support just keep the previous multi-open behaviour.
- **Why:** PM request: stronger hero emphasis, less claim duplication in the
  trust row, colour presence while scrolling, FAQ that does not stretch the
  page while reading one answer.
- **Scope:** landingpage (home page x4 locales)
- **Design impact:** new `.hl-accent` highlight (light: `--accent` #f2a8ff
  under ink text, ~9.2:1; dark: #ad32c1 under stone-50 text, ~4.8:1 = AA);
  smudge layer defined for Light and Dark via the same `--accent` token.
- **Performance impact:** zero JS added; the fixed smudge layer is one
  composited element with two static gradients (no scroll repaints, no
  `background-attachment: fixed`); LCP element (H1) markup grew by two spans
  and one mark only.
- **A11y:** highlight contrast AA in both schemes (large heading text);
  `<mark>` is not announced by mainstream screen readers and the heading text
  is unchanged for AT; FAQ exclusivity is native `<details name>` semantics,
  keyboard and screen-reader flows unchanged; nothing animates, so there is
  nothing new to gate behind `prefers-reduced-motion`.

## 2026-08-08 - Trial is now 14 days (site, docs and Terms), trust row relabelled, band hovers

- **What:** PM follow-ups on top of the copy rewrite.
  - **Trial length 7 -> 14 days everywhere we publish it:** hero badge, FAQ
    answer 2 (and therefore the FAQPage JSON-LD, which is generated from the
    same key), `/pricing` plan bullet and closing band, and the `/docs` pages
    that state it (`index`, `invoices` incl. its heading and front-matter
    description, `connect-google-workspace`) in all four languages. Every other
    "7 days" on the site is a different fact (session lifetime, account-deletion
    grace period, notice periods, notification throttle) and was left alone.
  - **Terms: the trial length is no longer pinned to a number.** § 1 pt 9 and
    § 7(1) in all four language versions now say the length follows the
    Provider's current offer as presented on signature.cat and in the Platform
    at the moment of activation, and that a later change to the offer neither
    shortens nor extends an already active trial. **No version bump** (PM has
    this agreed with tenants), so `TERMS_VERSION` in the app stays untouched and
    no acceptance screen is triggered. The Privacy Policy needed no change - it
    describes the trial but never states its length.
  - **Hero H1** dropped the possessive ("w **Twoim** Google Workspace" ->
    "w Google Workspace", same in en/de/fr). `<title>`, OG and the footer
    tagline keep their wording.
  - **Trust row relabelled from API names to what they mean:** Gmail API ->
    Gmail, Admin SDK Directory -> Admin Directory, Domain-Wide Delegation ->
    Google Workspace integration (new link icon), GCP Secret Manager -> Least
    privilege (shield icon, freed by the previous pill). Names are localized now
    that they are no longer product names.
  - **Pink kicker back above "Designed by a Google Workspace Administrator"**,
    this time reading Environment / Środowisko / Umgebung / Environnement, so
    the section matches every other one.
  - **Band CTAs got a real hover:** `.band .btn-primary` lifts 2px and gains an
    accent glow, `.band .btn-ghost` fills in and takes an accent border. Both
    the documentation band and the new "book a call" button use it; the old
    hover (a slightly softer pink, invisible on the dark panel) is gone.
- **Why:** PM batch 2026-08-08. The trial is being extended to 14 days, and the
  Terms should not need a legal edit the next time it changes - the staff panel
  can already set the trial length per environment.
- **Scope:** landingpage (+ legal sources, no version bump)
- **Design impact:** two new hover rules on `.band .btn` (transform + box-shadow
  only, flattened by the global reduced-motion rule); two swapped trust icons;
  the admin kicker reuses `.kicker` (`--accent-ink`, AA in both themes).
- **Performance impact:** none - copy, two inline SVG paths and one CSS block.
- **A11y:** hover states are colour + elevation + border, never colour alone;
  the trust pills keep their text labels; no motion added beyond a 2px
  transform.

## 2026-08-08 - Home page copy rewrite, new section order, "book a call" band (x4 languages)

- **What:** The home page was rewritten section by section from PM's copy deck
  and re-ordered; `/pricing` got a new hero subtitle; the language switcher lost
  its flag emoji.
  - **New section order** (the numbering PM asked for): hero -> trust ->
    features -> how it works -> **contact (new)** -> employer branding ->
    Workspace admin -> security -> pricing -> docs -> FAQ. Only the section
    blocks moved; each keeps its own `id`, so `#features`, `#branding`,
    `#security`, `#faq` links and the nav stay valid. Vertical rhythm
    (`padding-top:0` on continuation sections) was re-balanced so the full-size
    gaps now fall before branding, security and pricing.
  - **Copy** (all four languages, English authored in `index.html` + `i18n.js`,
    Polish is PM's wording verbatim): new hero lede (create, assign by
    department or role, update from one place - the title itself stays as it
    was, PM dropped the "and branding" half on review); features head plus all
    six cards rewritten as second-person
    outcomes (one-click updates, self-updating employee data, different
    signature versions, consistent company image, no manual fixes, control and
    change history); employer branding got a new title/subtitle and a **fifth**
    bullet (`brand.p5`, banner hosting on your own domain); the "Designed by a
    Google Workspace Administrator" section lost its purple **Built by** kicker
    (`admin.kicker` deleted in all locales) and all three cards were rewritten;
    security subtitle now leads with least privilege + EU storage; the three
    steps are "Set up company email signatures in three steps"; pricing head is
    "One plan. Every feature. Simple billing." with the "no bill ballooning"
    sentence dropped per PM; docs band is now "Take a look at the
    documentation"; `/pricing` hero subtitle shortened to one sentence.
  - **New contact band** (`#contact`, reuses the existing `.band` component):
    "Questions before you roll it out?" with a single primary CTA that is a
    `mailto:contact@signature.cat` link. The subject line lives in the
    dictionary as copy (`contact.subject`) and `build.mjs` percent-encodes it
    per locale, so `/pl` ships the Polish subject in the served HTML, not only
    after `app.js` runs.
  - **FAQ keywords:** the four phrases PM listed (central email signature
    management, Gmail signatures, Gmail signature management, email signature
    management across Google Workspace) are woven into answers 1, 4, 5 and 7 as
    natural sentences. The FAQPage JSON-LD is generated from the same keys, so
    schema and markup cannot diverge.
  - **Language switcher without flags:** flag emoji removed from both switchers
    (header dropdown + mobile menu) on all three page sources and from
    `app.js`; each language is now labelled with a `.lang-code` badge (EN / PL /
    DE / FR) in `--muted` so 11px text still passes AA. Windows has no flag
    glyphs and renders a regional-indicator pair as bare letters ("GB EN"),
    which read as broken.
  - **Mobile footer:** `.footer-bottom` stacks below 680px, so the copyright,
    "Servers in the EU" and "Made in Poland" each own a line and share one left
    edge (they used to be right-aligned with ragged starts).
  - **Translation and typo pass** over the rest of the landing copy: Polish
    "reconciliacja" (not a word) -> "synchronizacja", "Szyfrowanie at rest" ->
    "Szyfrowanie przechowywanych danych", "customowe templatki stopek" ->
    "szablony podpisów na zamówienie", "Imiona" -> "Imiona i nazwiska";
    French "Chiffré at rest" -> "Chiffrement des données stockées",
    "Résistant au code injection" -> "Résistant à l'injection de code",
    "fonctions" -> "fonctionnalités" on /pricing; German "Verschlüsselt at
    rest" -> "Verschlüsselung gespeicherter Daten", "Hergestellt in Polen" ->
    "Entwickelt in Polen"; "append-only audit log" localized in pl/de/fr
    (it stays English only in the English copy). One `U+2019` apostrophe left
    in English copy replaced with the ASCII one (anti-AI-tell rule).
- **Why:** PM's copy deck (2026-08-08): the previous wording described
  mechanisms ("smart variables", "conditional blocks"), not outcomes, and read
  as translated marketing text. The new copy speaks to a Workspace admin in
  their own words, adds the missing "talk to us" step before the branding
  pitch, and carries the keyword phrases the page should rank for.
- **Scope:** landingpage
- **Design impact:** no new tokens. One new rule pair (`.lang-code` badge,
  Light/Dark via `--muted`/`--border`) and the mobile `.footer-bottom` stack;
  the contact section reuses `.band` and `.btn-primary` exactly as the docs band
  does. Feature card order in row 1 was rearranged so each existing demo sits
  under the copy it illustrates (name auto-fill, variable carousel, conditional
  tags); the dead `.varlist-hidden` block in the third card was removed.
- **Performance impact:** none measurable - copy-only plus one extra card demo
  moved. No new assets, no new requests, no JS added (one dead `LANG_NAMES`
  constant removed from `app.js`).
- **A11y:** the locale-code badge uses `--muted` (5.3:1 on cream, AA at 11px)
  rather than `--muted-2` (3.4:1); `aria-current` on the switcher links is
  unchanged and now also tints the badge. The contact CTA is a real link with
  visible text. No motion added.

## 2026-08-02 - Free banner generator at /banners-generator (x4 languages)

- **What:** New public tool page `/banners-generator` (+ `/pl`, `/de`, `/fr`
  variants): a free, client-side banner generator for email signatures.
  - **Generator (`assets/js/banner-generator.js`, loaded only on this page):**
    canvas-based live preview with three background modes - solid colors with
    an optional left accent bar (default look: cream + coral, per PM's
    reference shot), a two-color linear/radial gradient with color pickers and
    angle, or an uploaded photo with drag-to-reposition and a zoom slider
    (cover-crop to the banner size; the photo never leaves the browser -
    FileReader data: URL, which the Worker CSP `img-src` already allows).
    Custom width/height (default 450 x 100 px, recommended in the UI), title +
    description with per-text color and size, eight email-safe font stacks,
    corner radius and an optional solid/dashed/dotted border with width and
    color. Export: PNG download at exact pixel size, copy-image to the
    clipboard, and - for color/gradient banners - copy of email-ready
    table-based HTML (copied as both `text/html` and `text/plain`).
  - **Email gate:** the first download/copy opens a modal asking for an email
    address with a mandatory marketing-consent checkbox (links the Privacy
    Policy). Submit POSTs `{email, consent, locale, source}` to the new Worker
    endpoint `POST /api/banner-leads`, which creates the address as a Resend
    audience contact; the `sigcat_bg_lead` cookie (12 months) suppresses the
    gate afterwards. Lead capture is best-effort by design: a transport or
    configuration error never blocks the export. The endpoint requires
    `RESEND_API_KEY` (secret) + `RESEND_AUDIENCE_ID` set on the Worker in the
    Cloudflare dashboard (DevOps); until then it answers 503.
  - **SEO:** localized title/description targeting "email signature banner
    generator" (PL "generator banerów do podpisów email"), self-canonical +
    reciprocal hreflang like every landing page, JSON-LD graph with a
    WebApplication node (price 0 - the "free" claim machine-readable), a
    WebPage node and a FAQPage built from the same `bg.faq.*` keys the visible
    FAQ renders from; how-to steps and two SEO copy cards; sitemap now carries
    12 landing URLs. Footer "Resources" on all pages links the tool
    (internal linking).
  - **build.mjs:** third entry in the PAGES manifest; `/banners-generator`
    added to the localized cross-page link rewrite; per-page FAQ key
    assertion for `bg.faq.*`.
  - **PM review follow-ups (same PR):** neutral sample copy ("Title" /
    "Example Description", localized); side-by-side inputs share one
    baseline (spacing selectors scoped with child combinators so a field
    inside a row never inherits the stacked margin, plus bottom-anchored
    controls so a wrapping label cannot push its input down); PNG export
    at 2x resolution (retina-sharp, note added under the actions;
    filename carries `@2x`); "Choose a photo" icon+text laid out in one
    row; new text-position control (top/middle/bottom, middle default;
    carried into the HTML export as vertical-align + padding); context
    menu disabled on the preview canvas ("Save image as" no longer
    bypasses the email gate in mainstream browsers).
  - **Bot protection:** Cloudflare Turnstile on the gate - a managed
    widget mounts inside the modal (lazy-loaded on first open, so regular
    visitors never fetch the challenge script; empty
    `TURNSTILE_SITE_KEY` = widget off) and the Worker enforces canonical
    siteverify whenever `TURNSTILE_SECRET` is set, rejecting token-less
    or failed requests with 403 before touching Resend. CSP extended
    with `challenges.cloudflare.com` (script-src + new frame-src, which
    keeps `'self'`). The lead endpoint path is additionally assembled at
    runtime so it never appears verbatim in served HTML/JS (anti-scraper
    hygiene; the URL is public by nature - Turnstile is the actual gate).
- **Why:** PM request: a free SEO tool page to attract organic traffic around
  Gmail/email signature banner searches, funneling to SignatureCat (bottom
  CTA band) and collecting marketing leads (Resend) behind a consent gate.
- **Scope:** landingpage + cloudflare worker
- **Design impact:** new `bg-*` component styles on existing tokens
  (Light/Dark verified); segmented control, form fields, color inputs, modal.
  No token changes.
- **Performance impact:** zero-dependency vanilla JS (~14 KB raw, page-scoped
  script tag; other pages unaffected). No new external origins - CSP
  untouched. Canvas renders at devicePixelRatio for crisp preview.
- **A11y:** labelled fields/fieldsets, segmented control is real radios,
  canvas has role="img" + localized aria-label, status line is
  role="status"/aria-live, gate modal is role="dialog" with Escape close and
  focus restore, focus-visible states on custom controls.

## 2026-08-02 - Docs: August refresh (user data, Gmail trimming, mail client preview) + privacy 1.2

- **What:** Public docs and the legal documents brought up to date with
  everything the app shipped between 2026-07-27 and 2026-08-02 (app PRs
  #189-#216), plus corrections of published statements that had become false.
  - **Four new pages (x4 languages).** `/docs/user-data` (Advanced setup) -
    the /data feature: the directory-first nudge, the consent screen, the nine
    overridable fields with their directory fallbacks and length caps, the
    display-only nature of Email/Domain, the per-field directory toggle, the
    three post-save outcomes, removal, the self-service padlock, Admin-only
    access, turn-off-and-delete, and the lifecycle/audit rules.
    `/docs/user-data-import` (Advanced setup) - the CSV contract: columns,
    replace semantics, 2000 rows / 1 MB, dry-run then confirm, all-or-nothing
    with a per-row error table, and the skippable **Sync signatures now**.
    `/docs/gmail-sanitization` (Support) - why Gmail can store a trimmed copy
    of a signature that applied successfully, the **trimmed by Gmail** badge,
    the test-apply warning, reading the mailbox back, and the separate 10,000
    character limit. `/docs/mail-client-preview` (Reference) - the five client
    profiles, light/dark behaviour per client, the Word engine caveat, what
    the simulation does not reproduce, and **Render as**.
  - **Changelog page:** new "August 2026" section (Gmail trimming check,
    mailbox signature lookup, image ALT text, custom images, dividers,
    conditional columns, better HTML import, privacy policy update) and eight
    additions to July (user data, mail client preview, Outlook-safe starters,
    draggable column widths, formatting on variable chips, deleted-image
    warning, Workspace access banner, guided tour).
  - **Corrections of published statements that were wrong:** the custom image
    domain needs ONE CNAME, not two (the button is **Generate DNS record**;
    the TXT record is now documented as the fallback the wizard reveals), and
    active domains are re-checked automatically; deleting a SignatureCat-hosted
    library image DOES release the file, so images in already-delivered mail
    break (both `images` and `banners-and-logos` promised the opposite);
    **Reset to saved** is **Discard changes**; the font size picker offers seven
    fixed values, not a range; the Logs page lives at `/logs`; there is no
    "Re-run failed" button on a finished job (the feature does not exist in the
    app - verified); support access DOES now unlock reading a user's current
    Gmail signature, so the "never reads your mailboxes" bullet was rewritten
    to the still-true "holds no mail content scopes".
  - **Additions to existing pages:** terms acceptance as a real onboarding step
    (connect-google-workspace, with every later step renumbered), dividers,
    custom images, conditional columns, draggable column widths, round/square
    photo and chip formatting (visual-editor, templates, template-variables),
    image ALT text (images, banners-and-logos, template-variables), the
    deleted-image notification and the third app-wide banner (notifications),
    the mailbox signature lookup and the **trimmed by Gmail** badge (logs,
    verify-assignments), **Execution details** (apply-jobs, verify-assignments),
    the **My signature data** popup (self-service), user data in the access
    table (user-management), the OU-vs-OU precedence tie-break (assignments),
    signature read-back on the `gmail.settings.basic` scope row
    (domain-wide-delegation), and the new pages in the index.
  - **Legal:** Privacy Policy **1.2** (effective 02.08.2026, PM decision) in all four
    languages - section 3(b) now covers storing the values the Customer enters
    under User data and reading the signature back from Gmail, with two new
    explanatory paragraphs; section 8 gains a retention row and drops the
    unqualified "employee data is not stored" claim; section 12 states that
    Gmail settings cover writing AND reading; section 13 records that the
    support-access switch also gates the mailbox signature preview and narrows
    the data-minimization bullet. Terms: the clause naming the version in force
    still said 1.1 / 17.07.2026 while the header said 1.2 / 02.08.2026 - fixed
    in all four languages (authoring miss from the 2026-07-19 bump).
  - **Generator fix:** `inline()` unwound its placeholder stash in a single
    pass, so a link wrapped in bold left the raw sentinel bytes in the output.
    Three links on `/docs/legal` (Terms, Privacy Policy, DPA) and one on
    `/docs/service-status` were rendering as a literal "0" in production. The
    unwind now loops until no placeholder is left.
- **Why:** A whole tenant-facing area (/data) was undocumented, several
  published statements had become false (some of them cost customers data or
  money), and the Privacy Policy contradicted the product in three places once
  user data overrides shipped.
- **Scope:** landingpage (docs-src x4 languages, legal/src x4, build-docs.mjs)
- **Design impact:** none - no new components, tokens or styles.
- **Performance impact:** docs sitemap 100 -> 116 URLs (29 pages x 4 locales);
  search index and llms.txt regenerated.
- **A11y:** none beyond the restored links (a bold link on `/docs/legal` was
  not reachable at all before the generator fix).

## 2026-07-26 - Docs: visual editor page + editor-related refresh (app PRs #184/#185/#186)

- **What:** Public docs updated for the app's new Lexical-based visual
  signature editor (app PRs #184, #185, #186 - all merged+deployed
  2026-07-26):
  - **New page `/docs/visual-editor`** (x4 languages, NAV: Reference after
    Templates): editing modes (Visual | HTML tabs, one-way import, downgrade
    warning), text/fonts/colors (7 web-safe families + default, sizes
    10-24 px), 2-3 columns (email-safe single-row tables), variable chips
    (insert/format/drag/trash), image chips with per-template resize handles
    (logo/photo 24-300 px, banner 24-600 x 24-400 px; keyboard support;
    double-click reset), per-template click-link override, visual
    conditional blocks + del/delete education, Gmail 10k budget counter,
    reset-to-saved and specific validation errors.
  - **Templates**: "The editor" section rewritten around the two tabs;
    validation copy notes named tokens/counts + the 10k counter.
  - **Template variables**: `{{photo}}` row documents BOTH usages -
    standalone (circular photo, per-template size, disappears entirely for
    users without a Directory photo) and attribute position (unchanged URL
    substitution); image-token table carries default sizes + resize ranges;
    click-link override cross-referenced.
  - **Banners and logos**: banner library entries' own size (24-600 x
    24-400), new "Image sizes: library default vs per-template" section
    (precedence: template pair > entry pair > defaults), per-template link
    override under Click-through links, sizing table refreshed.
  - **Create your first template**: points the reader at the Visual tab +
    chips.
  - **Changelog page**: four new July bullets (visual editor, per-template
    image resize, smarter standalone `{{photo}}`, clearer validation).
  - All six touched pages carry `updated: 2026-07-26` across the four
    languages; docs sitemap grows 96 -> 100 URLs.
- **Why:** PM 2026-07-26 - the public docs must reflect the shipped visual
  editor, including the `{{photo}}` behavior change.

## 2026-07-25 - /pricing subpage: Founders banner, calculator, Workspace compatibility table (4 languages)

- **What:** New landing subpage at `/pricing` (+ `/pl/pricing`, `/de/pricing`,
  `/fr/pricing`), sharing the home page's navbar and footer 1:1:
  - **Founders edition banner** - lifetime 10% discount on the plan price for
    every workspace registered before signature.cat serves its first 1000
    users (counted across all workspaces). Progress bar seeded at 169/1000
    (17%); the count is maintained MANUALLY as `data-count` on `#founders-bar`
    in `pricing.html` (one attribute; `initFoundersBar()` in app.js derives
    the width/count/percent, the baked values are the no-JS fallback). Update
    = change the attribute + `node build.mjs`. "Start free trial" CTA next to
    the bar.
  - **Cost calculator + one-plan message** - the calculator/tier-table markup
    is shared with the home page (same element ids and `pricing.*` i18n keys;
    app.js drives whichever page it finds them on) under a "one plan,
    everything included, zero hidden costs" section with 4 ticked bullets.
  - **Google Workspace compatibility table** - 16 rows (auto deployment,
    unlimited updates/templates, on-demand updates, aliases/send-as,
    per-department languages, Groups, OUs, whole-workspace assignment,
    Workspace-based access management, live Directory variables, conditional
    blocks, banner/logo hosting + custom image domain, self-service control,
    job logs/audit, EU hosting + RODO/GDPR + DPA) with brand-style tick pills
    (`.tick` pattern) and `.sr-only` "Included" labels for screen readers.
  - **CTA band** ("Lock in your Founders discount") reusing the `.band`
    pattern.
- **Build/i18n mechanics:** `build.mjs` is now MULTI-PAGE: a `PAGES` manifest
  (src + slug + per-page title/desc keys + JSON-LD graph builder) drives
  rendering, hreflang clusters, canonicals and the sitemap (8 landing URLs +
  3 legal). New `pp.*` key set x4 locales in i18n.js. Subpages declare their
  runtime title key via `<html data-i18n-title>`; app.js falls back to
  `meta.title` on the home page. Cross-page links are localized at build time
  (`/#section`, `/`, `/pricing` -> `/pl#section`, `/pl`, `/pl/pricing`;
  language-switcher anchors with `data-lang` are exempt). JSON-LD on /pricing
  = Organization + WebSite + WebPage(about) + SoftwareApplication (shared
  `@id`s with the home graph; no FAQPage - the page has no FAQ markup).
- **No Worker changes:** `routePath()` already rewrites extension-less paths
  and the consent banner/nonce injection covers every HTML page.
- **PM follow-up (same PR):** no kicker labels on the pricing sections
  (pp.*.kicker keys dropped x4 locales); the HOME page navbar + footer
  "Pricing" links point at `/pricing` (localized per language at build time)
  instead of the on-page `#pricing` section; `.section.pricing-hero`
  double-class keeps the hero's bottom padding at 0 across breakpoints so
  the Founders-banner-to-heading gap equals the standard section rhythm.
- **Why:** PM 2026-07-25 - dedicated pricing page with the Founders promo,
  billing-simplicity message and a Workspace compatibility table, translated
  and SEO-complete.

## 2026-07-25 - "What's new" section moved to the top of the docs sidebar

- **What:** The "What's new" section (the changelog tab) now renders FIRST in
  the docs sidebar, in all 4 languages. Implemented as a display-only flag
  (`sidebarTop: true` on the NAV section + a stable-sorted `SIDEBAR_NAV` used
  exclusively by `sidebarHtml()`), so the NAV manifest keeps being the
  canonical reading order: `/docs` still lands on Introduction, prev/next
  still starts at Introduction and ends at the changelog, and the search
  index / llms.txt / sitemap are byte-identical.
- **Why:** PM 2026-07-25 - surface the changelog at the top of the tabs
  without changing the default docs page.

## 2026-07-24 - Public product changelog at /docs/changelog (all 4 languages)

- **What:** New docs page `/docs/changelog` (+ `/pl`, `/de`, `/fr` variants)
  with reader-facing product highlights grouped by month (May-July 2026),
  curated from the app and landing changelogs - internal-only changes
  (backend hardening, staff panel, audits) deliberately excluded. Wired as a
  new sidebar section "What's new" (localized: Co nowego / Neuigkeiten /
  Nouveautés) at the bottom of the NAV manifest in `build-docs.mjs`, so the
  page joins prev/next, search index, docs sitemap (92 -> 96 URLs), hreflang
  cluster and llms.txt automatically. Front matter carries `published:
  2026-07-24` in addition to `updated:` - JSON-LD `datePublished` stays
  stable while `dateModified`/sitemap `lastmod` move with each monthly
  update (PM request: dateModified present).
- **Why:** PM 2026-07-24 - a public, SEO-friendly changelog tab in the docs;
  copy written around the signature / Google / Workspace keyword set.
- **Maintenance:** append new months at the top of `docs-src/changelog.md`
  (+ the 3 translations, same `updated:` date in all four), then
  `node build-docs.mjs`.

## 2026-07-23 - Docs language dropdown in the footer + language-consistent docs links + straight quotes

- **What (PM follow-up to the docs i18n release):**
  - **Language switcher is now a design-system `<select>` in the docs
    footer**, left of the contact link (which is shortened from the full
    e-mail address to a localized "Contact"/"Kontakt"). The sidebar link
    group from the first iteration is removed. Options carry the same page
    in the target language; `docs.js` navigates on change and stores the
    choice in the `sigcat_locale` cookie (the contract the Worker's root
    redirect honors). Crawlability of the variants is unaffected - the
    hreflang cluster in `<head>` and the sitemap remain the discovery path.
    Select styling mirrors the app's selects: bordered 10px-radius surface,
    custom outline chevron (per-theme color), accent focus ring,
    reduced-motion safe.
  - **The landing links to the docs in the page's own language**
    (`/pl` -> `/pl/docs` etc., 4 anchors per page: nav, hero CTA, docs
    section CTA, footer). English stays `/docs`; the JSON-LD SearchAction
    entrypoint deliberately stays canonical. Applied at build time in
    `build.mjs` (idempotent).
  - **Typographic quotes in the translated docs normalized to straight
    keyboard quotes**: French guillemets (`« »`) and Polish/German low-9
    openers (`„`) are now plain `"` across all 57 affected source files
    (and the regenerated pages).
- **Why:** PM 2026-07-23 - dropdown fits the design system better than the
  sidebar link list, cross-surface language consistency, and more natural
  keyboard punctuation in translated content.

## 2026-07-23 - Multilingual docs (pl/de/fr) + JSON-LD entity graph on the landing

- **What:**
  - **Docs translated into Polish, German and French** (all 22 pages + the
    index, full metadata: title/navTitle/description per language, `updated`
    inherited from the English source). URL structure per PM:
    `/pl/docs/...`, `/de/docs/...`, `/fr/docs/...`; English stays canonical
    at `/docs/...`. Sources live in `docs-src/<locale>/*.md` with the same
    front-matter contract; a missing translation file fails the build, and
    the build asserts `updated` parity with the English source.
  - **`build-docs.mjs` is now locale-aware**: reciprocal hreflang cluster
    (en/pl/de/fr + x-default -> en) on every page, `og:locale` (+alternates),
    localized page chrome (sidebar sections, breadcrumb, pager, search UI,
    callout titles, aria labels), JSON-LD `inLanguage`/breadcrumbs per
    locale, internal `/docs/...` links in translated bodies rewritten to the
    language cluster at build time. One docs sitemap with `xhtml:link`
    alternates (92 URLs); per-locale `search-index.json`; llms.txt stays
    English-only.
  - **Language switcher below the sidebar table of contents** (PM request):
    crawlable `<a>` links to the same page in every language + the
    `sigcat_locale` cookie on click (same contract as the landing switcher),
    styled on the existing nav tokens (active language gets the pink dot).
  - **Landing JSON-LD rebuilt as a localized `@graph`** (SEO audit):
    `Organization` (@id, logo, a contactPoint; `sameAs` is intentionally
    OMITTED until the brand profiles exist - PM decision 2026-07-23. The
    `SAME_AS` list in `build.mjs` is the single place to add them),
    `WebSite` (domain-to-name + `SearchAction` targeting `/docs?q=...`,
    backed by a real search prefill in docs.js), `SoftwareApplication`
    completed with `logo`, `image` and `areaServed: "EU"`, and `FAQPage`
    built from the same i18n keys the visible 7-question FAQ section renders
    from, so markup and structured data cannot diverge.
  - `docs.js`: locale-aware search-index path, `?q=` deep link opens the
    search overlay pre-filled, switcher cookie handler.
- **Why:** open the docs to the app's three non-English locales with a
  correct hreflang/canonical setup, and close the structured-data gaps
  (brand entity, FAQ rich results, site-name association) flagged in the
  2026-07-23 SEO audit.
- **No Worker/CSP changes:** `routePath` already handles the new paths
  generically; no new external origins.

## 2026-07-19 - Legal v-bump (job-log retention 30 days, support access) + support-access docs article

- **What:**
  - **Legal sources + rebuilt /legal pages** (all 4 locales): Privacy Policy
    v1.1 and Terms v1.2 (both effective 02.08.2026, per the 14-day change
    notice in the documents themselves). Two changes: (1) signature deployment
    (job log) history retention extended 3 -> 30 days in the processing
    description and the retention table; (2) new description of **service
    access with the Customer's consent** - the support-access switch in
    Settings (admin-only), audit-log visibility of every support action with
    the staff member's name, and read-only diagnostics regardless of the
    switch (Terms § 6.7, Privacy § 13 security measures). Mirrors the app-side
    D9 consent switch shipping in app PR #123 (internal staff panel epic).
  - **New docs article `/docs/support-access`** (Support section): where the
    switch is, what it unlocks per area, what staff can never do, and how the
    activity log shows "Name (SignatureCat Support)" entries.
  - **Retention copy updated 3 -> 30 days** in `/docs/logs` (Retention) and
    the `/docs/verify-assignments` note.
- **Why:** PM decisions 2026-07-19 accompanying the internal staff panel epic:
  the 30-day retention env flip (`JOB_LOG_RETENTION_DAYS=30`) is gated on
  these document updates, and the D9 consent switch requires a terms/privacy
  mention plus a help-docs article.
- **Scope:** landingpage (legal/src + generated legal pages, docs-src + generated docs)
- **Design impact:** none (content only; new article uses existing docs layout)
- **Performance impact:** none (static pages; sidebar gained one link)
- **A11y:** article follows existing heading/list/table conventions; no em/en
  dashes in rendered copy (build assertion green)
- **Note for PM/legal:** the DPA template (`legal/dpa.en.md`, kept outside this
  repo) was bumped to v1.1 (Annex 1 + § 9: deployment history 30 days) in the
  workspace `legal/` folder; customer notification per the DPA change process
  and the in-app policy popup/notice for the 02.08.2026 effective date remain
  PM actions before/at publication.

## 2026-07-18 - Docs OG image, status pill hardening, underline = hover color

- **What:**
  - **Every docs page now carries the PM-designed OG image**: og:image /
    twitter:image point at the new `/assets/img/og-docs.png` (1200x630, with
    og:image:type/width/height). The PNG was rasterized from the provided
    `og-docs-nolink.svg` in Chrome with the design's fonts (Inter, Inter
    Display, JetBrains Mono) inlined as data-URI @font-face - local
    rasterizers (QuickLook) fell back to serif and cropped the canvas, so
    the browser render is the faithful one. The source SVG is committed as
    `assets/img/og-docs.svg` for future edits; crawlers get the PNG (most
    OG scrapers do not render SVG).
  - **Status pill hardening**: it already mapped all four Better Stack
    states (operational / degraded performance / service disruption /
    maintenance); now, when status.signature.cat is unreachable (offline,
    blocked, >6s timeout via AbortController) or reports an unknown state,
    the pill **hides itself** instead of showing a stale neutral "Status".
    Includes `.status-pill[hidden] { display:none !important }` - the
    author `display:inline-flex` would defeat the UA [hidden] rule (same
    trap as the consent banner, PR #13). Without JS the static pill stays
    as a plain link to the status page.
  - **Docs link underline color = hover text color**: in light mode the
    underline was the lighter brand pink while hovered text swept to the
    darker `--accent-ink`; both now use `var(--accent-ink, var(--accent))`
    (dark mode unchanged - both resolve to the brand pink). Also applied
    to the search "no results" link.
- **Why:** PM review 2026-07-18 round 4: social sharing previews for docs,
  resilience of the status indicator, underline/hover color consistency.
- **Scope:** landingpage (build-docs.mjs meta template + regenerated docs
  pages, docs.css, docs.js, new assets).
- **Design impact:** none beyond the underline tone; og-docs.png follows
  the design system (cream bg, accent gradient, dark glass signature card).
- **Performance impact:** og-docs.png (322 KB) is fetched only by link
  scrapers, not by page visitors; pill adds one AbortController timer.
- **A11y:** pill keeps its accessible name; hidden state removes it from
  the a11y tree entirely (no phantom link when status is unknown).

## 2026-07-18 - Accent contrast token (--accent-ink), uniform link underline, {{del}} chip clipping fix

- **What:**
  - New design token **`--accent-ink`** - the accent color used AS TEXT.
    Light mode: `#ad32c1` (same hue as the brand pink, 4.9:1 on cream /
    5.2:1 on surface - AA for normal text; picked via a WCAG contrast
    sweep). Dark mode: the brand `#f2a8ff` (8.5:1, unchanged). Defined in
    `style.css` (:root + dark) and mirrored in docs.css forced-theme blocks.
  - Applied everywhere accent was used as text/indicator: docs wordmark,
    sidebar active dot, TOC scroll-spy indicator, heading-anchor hover,
    IMPORTANT callout title, pager arrows, link hover sweep target; landing
    `.kicker`, FAQ +/- marker, `.pers-var` demo tokens. This also collapsed
    nine per-theme override rules into the single token. Backgrounds/tints
    keep the brand `--accent` (selection, chips, hovers) - the brand hue is
    unchanged, only text usage darkens in light mode.
  - **Docs link underline** is now one solid `var(--accent)` in every state
    (was a 75% color-mix that rendered as a multi-tone line over descenders
    until hover). The hover sweep targets `--accent-ink` with an
    `--accent-soft` fallback, so a stale cached style.css can never produce
    invisible link text.
  - **Landing conditional-block demo**: `{{del}}`/`{{/del}}` chips had their
    right borders clipped - root cause: the tags are flex items in the
    nowrap `.cond-line` and shrank below content width (default
    flex-shrink), the `overflow: hidden` wrapper then cut the border. Fixed
    with `flex: none` on `.cond-tag` (only `.cond-text` may shrink/ellipsis)
    plus 1px horizontal wrapper padding so the border never sits on the clip
    edge (verified geometrically: +1px gap both sides, was -1.5px).
- **Why:** PM review 2026-07-18: #f2a8ff as text in light mode had ~1.7:1
  contrast; underline looked tri-colored before hover; chip borders were
  visibly cut in the features card.
- **Scope:** landingpage CSS only (style.css + docs.css); no HTML/build
  changes.
- **Design impact:** new token `--accent-ink` documented in the space
  DESIGN_SYSTEM.md; brand accent for fills/tints unchanged in both themes.
- **A11y:** accent-as-text now passes WCAG AA in light mode (4.9:1+);
  dark mode unchanged (8.5:1).

## 2026-07-18 - No-trailing-slash URLs site-wide; docs UX polish (pill, link sweep, scrollbars)

- **What:**
  - **Canonical URLs now carry NO trailing slash** across the whole site
    (`/pl`, `/legal`, `/pl/terms`, `/docs/templates`, ...; the root `/` is the
    only exception). The edge Worker gained `routePath()`: slashed requests
    and `/index.html` requests get a cacheable **301** to the canonical form,
    and extension-less paths are internally rewritten to the origin's
    `<path>/index.html` (GitHub Pages would otherwise 301 them BACK to the
    slashed form). Unit-tested in Node (18 cases). All three generators
    (`build.mjs`, `build-legal.mjs`, `build-docs.mjs`) emit no-slash
    canonicals, hreflang, sitemaps, breadcrumbs, pager/sidebar links and
    llms.txt links; `build-docs.mjs` also normalizes internal links inside
    the Markdown sources at render time (sources may still write `/docs/x/`).
    Source hrefs updated (`index.html` language switcher, footer legal links,
    404 quick links, consent-banner links in the Worker). The
    `verify-worker.yml` smoke check polls `/pl` now.
  - **Docs status pill** is quiet by default (navbar background, no border);
    the button look (subtle ink-tint pill) appears only on hover/press.
  - **Docs article links** get a left-to-right color sweep to the underline
    (accent) color on hover - two text-clipped gradient layers, pure CSS,
    with a plain-color fallback when `background-clip: text` is unsupported.
  - **Scrollbars**: macOS-like overlay style everywhere (style.css - no
    track, semi-transparent rounded thumb via `--ink`, thin on Firefox);
    the docs sidebar hides its scrollbar entirely (still scrollable).
  - Cookie-consent naming: the last "analytics/marketing" leftover in
    worker.js comments aligned to "analytics" (the policy already only
    denies marketing cookies; no legal-source changes needed).
- **Why:** PM review 2026-07-18: URL consistency (one canonical shape,
  no slash), quieter status affordance, better link hover UX, native-feeling
  scrollbars on Windows, no scrollbar noise in the sidebar.
- **Scope:** landingpage (all three builders + generated pages), cloudflare
  worker (routing + banner links), docs CSS/JS, workflows.
- **SEO note:** slashed URLs 301 to the no-slash canonicals, sitemaps and
  hreflang all point at the new forms; Google will transfer the (day-old)
  /docs indexing via the redirects. GSC sitemaps should be (re)submitted.
- **Design impact:** docs.css (status pill, link sweep), style.css
  (scrollbars, Light+Dark via tokens). No landing layout changes.
- **A11y:** pill keeps a visible :focus-visible state; link sweep respects
  `prefers-reduced-motion` (global transition kill switch); sidebar remains
  keyboard/wheel scrollable without a visible bar.

## 2026-07-18 - Docs theme toggle (system/light/dark), no GENERATED banners, cookie banner label

- **What:**
  - **Manual theme toggle on /docs**: a navbar button cycling
    system -> light -> dark (icons: monitor / sun / moon). "system" =
    no `data-theme` attribute on `<html>` (the `prefers-color-scheme`
    rules apply as before); "light"/"dark" force the full token set via
    `html[data-theme=...]` overrides in `docs.css` (mirrors of the
    style.css token blocks + the docs component-level dark rules, with
    `color-scheme` set accordingly). Choice persists in
    `localStorage['sigcat-theme']`; a tiny inline `<head>` script applies
    it before first paint (no flash; the edge Worker stamps its CSP nonce
    on every `<script>`, so the inline script passes CSP on prod).
    Docs-only - the landing keeps system-only theming.
  - **GENERATED HTML banners removed** from all build outputs (PM
    request): `build-docs.mjs`, `build.mjs` locale pages and
    `build-legal.mjs` pages/redirect stubs no longer emit the
    `<!-- GENERATED ... -->` comment. `build.mjs` keeps stripping the
    historical banner so re-renders stay idempotent. The
    "generated - do not edit" rule still lives in README + the .mjs
    headers; served HTML is cleaner.
  - **Cookie banner checkbox label** narrowed from
    "Analytics / marketing (Google Analytics)" to
    **"Analytics (Google Analytics)"** in all four locales
    (en/pl/de/fr, `BANNER_I18N` in `cloudflare/worker.js`). Accurate:
    our GA config keeps all ad signals denied (`ad_storage`,
    `ad_user_data`, `ad_personalization`), so the category is analytics
    only. Consent cookie semantics unchanged.
- **Why:** PM feedback 2026-07-18 (manual theme switch; cleaner page
  source; no aggressive-marketing connotation in the consent UI).
- **Scope:** landingpage /docs (generator, docs.css, docs.js), build.mjs +
  build-legal.mjs outputs, cloudflare worker (banner copy).
- **Design impact:** toggle reuses the pill/button styles; forced themes
  render identically to the media-query themes (same tokens).
- **A11y:** toggle is a real button with `aria-label`/`title` announcing
  the current mode; icons are `aria-hidden`; contrast unchanged (AA).
- **Note:** DESIGN_SYSTEM.md allows a manual switcher as an extension of
  `prefers-color-scheme` detection; default remains "system".

## 2026-07-18 - Docs navbar polish: own status pill, wider centered search, "/" shortcut

- **What:** (PM review feedback on PR #16, same branch)
  - **Status badge replaced with an own status pill.** The Better Stack
    badge iframe rendered an oversized opaque white box with invisible
    light text on dark pages in production (cross-origin iframe canvas;
    the vendor `color-scheme: normal` hint did not help). The iframe is
    gone; `.status-pill` is our own component on design-system tokens
    (surface/border/dot), fed by `fetch('https://status.signature.cat/en/index.json')`
    -> `aggregate_state`, mapped to: operational "All services online"
    (green), degraded (amber), downtime (red), maintenance (pink). It
    links to the status page; without JS or on fetch failure it degrades
    to a neutral "Status" link. GOTCHA: the bare `/index.json` answers
    with a 302 that carries no CORS header and the fetch dies - the
    `/en/`-prefixed URL must be used (same trap as `/badge`).
  - CSP (`cloudflare/worker.js`): `frame-src` allowance dropped (no more
    iframe), `https://status.signature.cat` added to `connect-src`.
  - **Search trigger wider and centered** in the free navbar space
    (`flex: 1 1 auto; max-width: 480px; margin-inline: auto`).
  - **Search shortcut is now "/" only** (more intuitive; Ctrl/Cmd+K
    removed, kbd hint shows "/", Esc still closes).
  - **Mobile (<=860px): Help button hidden**, the search trigger docks to
    the right edge next to "Open app".
  - **Scroll-spy bottom fix:** at the very end of the page the last
    heading can never cross the 25%-viewport reading line, so the TOC
    indicator never reached it; when the page is scrolled to the bottom
    and the last heading is on screen, it now becomes active.
- **Why:** PM review of PR #16 (badge unreadable on prod dark mode +
  four UX nits).
- **Scope:** landingpage /docs (build-docs.mjs template, docs.css,
  docs.js) + cloudflare worker (CSP).
- **Design impact:** status pill uses existing tokens (Light/Dark OK);
  navbar layout rebalanced around the centered search.
- **Performance impact:** one small same-purpose fetch replaces a whole
  iframe document (net win); no new dependencies.
- **A11y:** pill is a regular link with visible text; dot is
  `aria-hidden`; "/" shortcut ignores typing contexts and modifier
  combos; kbd hint updated.

## 2026-07-17 - Public documentation at /docs (22 pages, EN)

- **What:**
  - New zero-dep static generator `build-docs.mjs` (same philosophy as
    `build.mjs`/`build-legal.mjs`): Markdown sources in `docs-src/*.md`
    (front matter: title/description/updated) render to `/docs/<slug>/`
    pages. Railway-docs-like layout: left sidebar nav (active item gets a
    pink dot + tinted background), right "On this page" scroll-spy TOC with
    a sliding indicator, Previous/Next pager cards, breadcrumb.
  - Top bar: brand + DOCS wordmark, search trigger (Ctrl/Cmd+K or `/`,
    client-side index over generated `/docs/search-index.json`), the
    Better Stack status badge iframe (theme-aware: `?theme=light|dark`
    follows `prefers-color-scheme`; note the bare `/badge` redirect drops
    the query - `/en/badge` is used), a Help button
    (`mailto:contact@signature.cat`) and a distinct "Open app" CTA.
  - Content: 22 English pages per the PM's structure (Getting started,
    Advanced setup, Billing, Reference, Support), written from the app
    repo's canonical docs + code-verified facts (exact UI labels, scopes,
    limits). Deep links into `app.signature.cat/*` throughout. Warnings in
    styled callouts (`> [!NOTE|TIP|IMPORTANT|WARNING|CAUTION]`).
  - Headings h2-h4 get stable ids + hover anchor-link buttons (click
    copies the deep link, "Link copied" tip).
  - SEO: per-page `<title>TOPIC | SignatureCat Docs</title>`, meta
    description, self-canonical, OG/Twitter, JSON-LD TechArticle +
    BreadcrumbList; `/docs/sitemap.xml` (second `Sitemap:` line in
    `robots.txt`); `llms.txt` + `llms-full.txt` at the root; explicit AI
    crawler allows in `robots.txt`; 404.html links popular docs pages.
    AI-tell character guard asserted at build time (docs are EN-only, no
    hreflang cluster).
  - `cloudflare/worker.js` CSP: added
    `frame-src 'self' https://status.signature.cat` for the badge iframe
    (auto-deploys with the merge; without it the badge is blocked).
- **Why:** PM request 2026-07-17: publish real product documentation under
  signature.cat/docs (the header/footer "Docs" links already pointed
  there), SEO-first per the provided guidelines.
- **Scope:** landingpage (new /docs generator + pages), cloudflare worker
  (CSP one-liner).
- **Design impact:** new `assets/css/docs.css` built entirely on the
  existing style.css tokens (Light + Dark, warm minimalism, pink accent);
  no changes to landing styles. New `assets/js/docs.js` (plain JS, no deps,
  ~7 KB): search, scroll-spy, anchor copy, mobile drawer, badge theme.
- **Performance impact:** system fonts, no external assets (CSP-safe), one
  extra CSS + one deferred JS file on /docs only; search index fetched
  on demand (first search open). Static HTML, zero client rendering.
- **A11y:** semantic landmarks (nav/main/aside), skip-link, aria-current
  on the active sidebar item, dialog semantics + keyboard support for
  search (Esc/arrows/Enter), focus-visible states, `prefers-reduced-motion`
  disables the TOC indicator animation and drawer transition, AA contrast
  in both themes.
- **Verification note:** checked locally (light/dark, desktop/mobile,
  search, drawer, per-page metas). The status badge renders transparently
  in light; dark-theme transparency should be spot-checked on production
  after the Worker CSP deploy (the embedded preview browser could not
  composite the cross-origin iframe reliably).

## 2026-07-17 - Status page link in the footer; Terms v1.1 (status page as the SLA reference)

- **What:**
  - Footer "Resources" column gains a **Status** link to
    `https://status.signature.cat/` (new i18n key `footer.f.status`:
    en/pl/de "Status", fr "Statut"), baked into `/`, `/pl/`, `/de/`, `/fr/`
    via `node build.mjs`.
  - **Terms of Service bumped to v1.1 (effective 17.07.2026)** in all four
    language versions (`legal/src/regulamin.md` + en/de/fr translations),
    rebuilt with `node build-legal.mjs`. § 9 now states that availability is
    measured and published on the provider's status page ("Strona Statusu" /
    "Status Page") and that its readings are the basis for determining the
    99% monthly availability target - excluding: (a) planned technical
    breaks and maintenance announced in advance at
    `https://status.signature.cat/maintenance`, (b) failures attributable to
    external providers (hosting, CDN, payment operator, Google APIs),
    (c) force majeure, (d) causes on the customer's side. Old § 9(3)-(4)
    renumbered to (4)-(5); the only cross-reference in the documents
    (§ 7 -> "§ 9(1)") is unaffected. Final § 15(4) records the version
    history (1.1 from 17.07.2026, 1.0 from 16.07.2026).
  - Cleanup: removed a stray `</script>` right after `<head>` in
    `index.html` (slipped in with the ASCII-art easter-egg commit pushed
    straight to main on 2026-07-16; the easter egg itself stays).
- **Why:** PM request 2026-07-17: publish the status page and make it the
  SLA reference in the Terms, with provider-fault incidents and pre-announced
  maintenance windows excluded from the availability measure.
- **Scope:** landingpage (footer + baked locale pages) + legal sources.
- **Design impact:** none - the link reuses the existing footer link styles
  (verified identical computed styles to sibling links in dark mode; same
  tokens in light mode).
- **A11y / typography:** plain text link, AA contrast inherited; content uses
  ASCII hyphens only (build-legal.mjs AI-tell assertion passes).
- **Deploy note:** the legally binding PL wording changed - per § 14(2)(2)
  functional changes need 10 days' notice to existing customers; publication
  timing/notification is a PM decision (see report).

## 2026-07-16 - Google Analytics 4 wired through the consent banner (basic consent mode)

- **What:** The Worker-injected consent script now carries the GA4 loader
  (`GA_MEASUREMENT_ID = G-8M16LHQXQP` in `cloudflare/worker.js`; empty string
  disables). `gtag.js` is appended to `<head>` ONLY after analytics opt-in
  (stored cookie `a1` on load, or the moment of acceptance), preceded by
  `gtag('consent','default')` with all ad signals denied. Withdrawing consent
  fires `gtag('consent','update')` to denied and deletes `_ga` / `_ga_*`
  cookies. No page/static-file changes - GA ships via the same injection as
  the banner, on the landing and all legal subpages.
- **Why:** PM request 2026-07-16 (GA property ready). Basic - not "advanced" -
  consent mode on purpose: advanced loads gtag before consent and sends
  cookieless pings to Google for behavioral modeling, which contradicts the
  Privacy Policy ("analytics runs only after consent") and is legally
  contested under ePrivacy/GDPR in the EU. Trade-off accepted: no modeled
  data for declining visitors.
- **Scope:** cf-worker.
- **Privacy:** consistent with the published Privacy Policy (GA listed as
  consent-based, 14-month event retention to be set in the GA4 property).
- **CSP:** no changes needed - GA hosts were pre-allowlisted in `buildCsp()`.
- **Deploy:** automatic via Workers Builds on merge; verify-worker smoke check
  unaffected (banner/nonce assertions unchanged).

## 2026-07-16 - Fix: banner delivery (304 revalidation), [hidden] override; deploy docs

- **What:**
  1. `cloudflare/worker.js`: documents are now fetched from the origin WITHOUT
     `If-None-Match`/`If-Modified-Since`, and HTML responses drop
     `ETag`/`Last-Modified` + get `Cache-Control: no-cache`. Root cause: a
     browser that cached a page under an older Worker revalidated it, GitHub
     Pages answered `304 Not Modified` (origin content unchanged), the edge
     injection had no body to rewrite, and the stale cached body (no banner)
     was reused indefinitely - the ETag kept matching.
  2. Banner CSS: `#sigcat-cookies[hidden] { display: none !important; }` - the
     author-level `display: flex` on the container silently defeated the UA
     `[hidden]` rule, so the banner would never hide after a choice.
  3. Deploy docs corrected: the Worker auto-deploys via **Cloudflare Workers
     Builds** (dashboard Git integration, root `cloudflare/`) - the previous
     changelog/README instruction to run `wrangler deploy` after merge was
     wrong and caused the 2026-07-16 stale-deploy incident (manual deploy
     overrides Git builds). Manual wrangler is documented as emergency-only.
  4. New `.github/workflows/verify-worker.yml`: after each push to `main` it
     polls the live site (up to ~5 min, waiting out the Workers Builds deploy)
     and fails unless the CSP header is present, the banner markup is injected
     and the CSP nonce matches the script nonce. Verification only - it never
     deploys, so it cannot race Workers Builds.
- **Why:** banner reported missing on prod with the correct Worker deployed
  (PR #11); two stacked defects masked each other; deploy docs described a
  manual flow that fights the existing Git integration.
- **Scope:** cf-worker + CI + docs.
- **Performance impact:** HTML loses 304 revalidation (full 200 each fetch) -
  acceptable: documents are small, assets keep normal caching.

## 2026-07-16 - Cookie consent banner, security headers (CSP), FAQ & copy updates

- **What:**
  1. `cloudflare/worker.js` extended from a pure language router into the edge
     layer: security headers on every response (HSTS 2y incl. subdomains,
     nosniff, X-Frame-Options DENY, Referrer-Policy, Permissions-Policy, COOP)
     plus an ENFORCED Content-Security-Policy with a per-request nonce stamped
     on every `<script>` via HTMLRewriter; and a localized (en/pl/de/fr) cookie
     consent banner injected before `</body>` on every HTML page. Necessary
     cookies are always-on; analytics/marketing is an opt-in toggle (default
     OFF). The choice is stored in `sigcat_consent` (12 months) so the banner
     shows only once; `.js-cookie-settings` footer links re-open it. Exposes
     `window.sigcatConsent.analytics` + `sigcat-consent` event + a
     `gtag('consent','update')` bridge for the upcoming Google Analytics.
  2. New "Cookie settings" footer link on the landing (all locales) and on
     every legal page (`build-legal.mjs` footer).
  3. Copy: FAQ a1 simplified (no Gmail API / DWD / sendAs jargon; plain "the
     tool connects to your Workspace via API"); "GCP Secret Manager" renamed to
     "Secret Manager" (sec.i1); the "No marketing cookies" security badge
     removed (GA is coming, consent-gated); two new FAQ entries: multi-language
     signatures per branch (q6) and implementation support + custom templates
     via contact@signature.cat (q7). All four locales.
- **Why:** GDPR/ePrivacy consent before Google Analytics goes live on the
  landing; GitHub Pages cannot set security headers, the Worker can; marketing
  copy asked to be less technical (PM request 2026-07-16).
- **Scope:** landingpage + cf-worker.
- **Design impact:** banner card styled with its own scoped tokens mirroring
  the design system (cream/ink/pink accent, Light/Dark via
  `prefers-color-scheme`); no changes to existing components.
- **Performance impact:** banner adds ~4 KB inline HTML/CSS/JS per page (no
  extra request); headers add no weight. CSP nonce disables no existing
  functionality (all scripts nonce-stamped at the edge).
- **A11y:** banner is `role="dialog"` (non-modal) with labelled controls,
  visible focus states, AA contrast in both schemes; disabled checkbox
  communicates the always-on necessary category.
- **CSP allowlist warning:** any NEW external origin must be added to
  `buildCsp()` in `cloudflare/worker.js` + `wrangler deploy`, or the browser
  will block it (console `Refused to load...`). GA4 hosts
  (googletagmanager.com, google-analytics.com, analytics.google.com) are
  pre-allowlisted; the GA loader must check
  `window.sigcatConsent.analytics === true`.
- **Deploy note:** the Worker change requires `cd cloudflare && wrangler
  deploy` after merge (page changes deploy with GitHub Pages as usual).

## 2026-07-16 - Legal pages: /legal hub, per-locale terms & privacy policy, SEO

- **What:** Published the legal documents on the landing site. New zero-dep
  generator `build-legal.mjs` renders `legal/src/*.md` (PL binding originals +
  EN/DE/FR automatic translations with supremacy banners) into: `/legal/` hub
  (all versions + DPA note), `/pl/terms/`, `/pl/policy/` (binding, indexable),
  `/{en,de,fr}/{terms,policy}/` (noindex,follow), and `/terms/` + `/privacy/`
  meta-refresh stubs to the Polish versions so the short URLs used inside the
  documents keep working. Footer "Legal" column now points to `/legal/#terms`,
  `/legal/#privacy`, `/legal/#dpa`; the dead `/subprocessors` link was removed
  (the named sub-processor list is confidential under the DPA - only categories
  are public, in the Privacy Policy). `build.mjs` sitemap now includes the three
  indexable legal URLs (`LEGAL_URLS`).
- **Why:** Terms of Service, Privacy Policy (PL binding + EN/DE/FR translations)
  and the English-only DPA were finalized on 2026-07-16; the footer legal links
  previously 404'd.
- **Scope:** landingpage.
- **Design impact:** New `assets/css/legal.css` document layout built on the
  existing tokens (Light/Dark via `prefers-color-scheme`, warm minimalism, pink
  accent for link underlines). No changes to landing components.
- **Performance impact:** Static pre-rendered HTML, one extra small CSS file on
  legal pages only; no JS on legal pages (except the redirect stubs' one-line
  `location.replace`).
- **A11y:** Semantic landmarks (`header`/`nav`/`main`/`article`/`footer`),
  `scope="col"` table headers, per-item `lang` attributes on the hub list, AA
  contrast in both schemes, no motion.
- **SEO:** Only `/legal/` + Polish originals indexable (self-canonical, in
  sitemap); machine translations `noindex,follow`; no hreflang cluster on legal
  pages (alternates are not indexable); redirect stubs `noindex` with canonical
  to their targets. Worker already tags `Content-Language` from the first path
  segment, so `/pl/terms/` etc. are covered without Worker changes.

## 2026-07-01 - Pricing calculator: true graduated total + slider reaches 400

- **What:** The calculator now computes the monthly total the GRADUATED
  (marginal) way - each seat is billed at its OWN tier's rate and the brackets
  are summed - matching the tier table and the "each seat is billed at its
  tier's rate" note. Previously `computeTotal` applied a single flat tier rate to
  the whole headcount (e.g. 400 users -> $220.00 = 400 x $0.55). It now sums the
  brackets: 400 users -> $252.00 = 50x0.80 + 70x0.70 + 180x0.60 + 100x0.55.
  Driven off the existing `TIERS` array; the flat `rateForCount` helper is
  removed. The result line now shows the headcount estimate (`pricing.estimate`)
  plus the blended effective rate (`pricing.tierLabel` + total/n), since there is
  no single per-seat rate once the headcount spans tiers.
- **What (slider):** `#seat-slider` `max` 300 -> 400 so dragging to the end
  reaches the 301+ tier (it was capped at 300, so the top bracket was never
  reachable by the slider). The number input `max` (100000) is unchanged.
- **Why:** PM: the calculator must use the graduated method (sum of tier rates),
  and the slider at max must reach into the higher (301+) tier.
- **Scope:** landingpage only (en/pl/de/fr). No new i18n keys (reuses
  `pricing.estimate` / `pricing.tierLabel` / `pricing.perUser` /
  `pricing.user(s)`). Tier rates and JSON-LD AggregateOffer unchanged. ASCII-clean.
- **Verify:** graduated math + per-locale result strings simulated against the
  real `i18n.js` dict (400 -> $252.00, eff $0.63; 100 -> $75.00, eff $0.75; 51 ->
  $40.70; en/pl/de/fr). Regenerated /pl /de /fr + sitemap.xml via `build.mjs`
  (idempotent).
- **Cross-team (Backend/DevOps):** the landing now estimates GRADUATED, which
  matches `packages/billing/src/tiers.ts` ("marginal price per seat"). Two things
  must hold for the app `/billing` and the Stripe charge to agree with this
  estimate: (1) the Stripe tiered Price is `graduated` billing_scheme (not
  `volume`); (2) the still-open 301+ split (landing has 4 tiers incl. 301+ $0.55;
  app `tiers.ts` is still 3 tiers, 121+ $0.60 unbounded - flagged in the
  2026-06-29 301+ entry below). The slider now reaching 400 makes that gap more
  visible, so it is worth closing app-side.

## 2026-06-29 - Pricing: add the 301+ tier ($0.55)

- **What:** New top volume tier. The table is now four tiers: 1-50 $0.80,
  51-120 $0.70, 121-300 $0.60, 301+ $0.55 (the old open-ended "121+ $0.60" is now
  bounded at 300; 301+ gets the new $0.55 rate). Updated the calculator
  (assets/js/app.js: TIERS / tierForCount / rateForCount re-indexed to 4 tiers),
  i18n tier labels (pricing.row3 -> "121 - 300", new pricing.row4 "301+" +
  pricing.row4sub), the tier table in index.html (new 4th row, $0.55), and
  JSON-LD AggregateOffer (lowPrice 0.60 -> 0.55, offerCount 3 -> 4). Regenerated
  /pl /de /fr + sitemap.xml via build.mjs.
- **Why:** PM introduced a volume tier for 301+ seats.
- **Scope:** landingpage only (en/pl/de/fr). ASCII-clean copy.
- **Verify:** calculator DOM-dump (400 users -> $220.00, 301+ row highlighted); build.mjs idempotent.
- **Cross-team:** the APP /billing tier display + packages/billing/tiers.ts + the
  Stripe Price still show 3 tiers (121+ $0.60); they need the 301+ split too
  (Backend + DevOps) so app and landing pricing agree.

## 2026-06-29 - Pricing model: 7-day free trial, drop "free for 1 user"

- **What:** Aligned the landing with the new billing model in `signaturecat/app`
  PR #74 (7-day trial + card at registration, no free seat).
  - **Hero trust badges** (`hero.meta1`/`hero.meta2`): "1 user free forever" ->
    "7-day free trial"; "No credit card to start" -> "No charge during the trial"
    (a card is now collected up front, so the old claim was false).
  - **Pricing tiers:** removed the "1 user - Free" row. The table is now 3 tiers
    (1-50 $0.80, 51-120 $0.70, 121+ $0.60), matching the app `/billing` page.
  - **Calculator** (`assets/js/app.js`): dropped the free tier and the `n === 1`
    special-case; 1 user now resolves to $0.80 (small tier). `TIERS`,
    `tierForCount`, `rateForCount` re-indexed to 3 tiers.
  - **CTA** `pricing.cta`: "Start free" -> "Start free trial".
  - **FAQ** `faq.q2`/`faq.a2`: "Is it really free for a single user?" reframed to
    "Do you offer a free trial?" (7 days, card at sign-up, no charge during trial,
    cancel anytime, then per-active-user from $0.80).
  - **JSON-LD** `AggregateOffer`: `lowPrice` "0" -> "0.60", `offerCount` "4" -> "3".
  - Removed now-unused `pricing.free`, `pricing.row4`, `pricing.row4sub`,
    `pricing.tierFree` keys.
- **Why:** The free-for-1-user copy contradicted the new model (docs/06) and would
  flag a drift; the app now charges every tenant after the trial.
- **Scope:** landingpage only (en + pl + de + fr). No DNS/Worker action needed.
- **i18n:** all 4 dictionaries updated; copy stays ASCII-clean per the no-AI-tell
  rule (German umlauts / French accents kept; no em/en dashes, no nbsp).
- **Build:** `node build.mjs` re-run; regenerated `/`, `/pl/`, `/de/`, `/fr/` and
  `sitemap.xml`. Calculator verified via headless DOM dump (1 user -> $0.80).
- **Deploy note:** land close to the app deploy + DevOps Stripe `STRIPE_PRICE_ID`
  switch so the public pricing and the signup flow agree.
## 2026-06-25 - Rename product term to "signature" (PL "stopka" -> "podpis")

- **What:** Unified the product term across the landing copy. Polish `stopka`
  and all inflected forms (`stopki`, `stopkę`, `stopką`, `stopce`, `stopek`,
  `stopkach`, `stopkami`) -> `podpis`/`podpisy`/... in `assets/js/i18n.js` (25
  strings), applying the correct masculine declension, pronoun (ja -> go) and
  adjective agreement (e.g. "każdą spersonalizowaną stopkę ... utrzymuje ją
  aktualną" -> "każdy spersonalizowany podpis ... utrzymuje go aktualnym"). Also
  fixed one stray English "footer language" -> "signature language"
  (`admin.c2.d`). Regenerated `/`, `/pl/`, `/de/`, `/fr/` and `sitemap.xml` via
  `node build.mjs`.
- **Why:** Consistency with the app, where the product is "signature" / "podpis";
  "stopka" (footer) was an inconsistent synonym. PM request.
- **Scope:** landingpage only. No DNS/Worker action needed.
- **i18n:** PL dictionary reworded; EN had one stray "footer" fixed; DE/FR already
  used "Signatur"/"signature" (unchanged). All copy stays ASCII-clean per the
  no-AI-tell typography rule (verified on the served `pl/index.html`).
- **Build:** `node build.mjs` re-run (idempotent); committed regenerated output.

## 2026-06-24 - SEO max-out: Content-Language header + crawlable `<a>` language switcher

- **What:** Two SEO/a11y improvements on top of the per-locale routing.
  - **`cloudflare/worker.js`:** sets `Content-Language: <locale>` on HTML responses (`/` -> en, `/pl/` -> pl, ...) - GitHub Pages cannot set it, the edge can. Assets pass through untouched. (Redeploy the Worker to apply: `cd cloudflare && wrangler deploy`.)
  - **Language switcher -> crawlable links:** the desktop dropdown + mobile language options are now `<a href="/pl/">` (etc.) instead of `<button>` - a real, indexable link path between locales that works without JS. `app.js` `setLocale` (which navigated) became `rememberLocale` (records the `sigcat_locale` cookie only); the `<a href>` does the navigation. `style.css` switcher selectors updated `button` -> `a` (+ `text-decoration:none`). Regenerated all per-locale pages.
- **Why:** Maximize SEO signals (Content-Language header; crawlable inter-locale links reinforcing hreflang) and improve a11y (a language switch is navigation, so a link, not a button). hreflang/canonical were already correct; these are additive.
- **Scope:** landingpage only. Redeploy the Cloudflare Worker for `Content-Language`. Remaining SEO step is on the PM: Google Search Console (verify domain, submit sitemap, watch the hreflang report).
- **Note (non-SEO edge):** without JS, a pl/de/fr-browser user clicking "English" (`<a href="/">`) is re-redirected to their language by the Worker (no cookie set without JS); with JS the cookie makes English stick. Crawlers (Accept-Language: en) always get `/` as English.

## 2026-06-24 - SEO: per-locale URLs (/pl/ /de/ /fr/) + zero-dep pre-render build + Cloudflare language router

- **What:** Each language is now its own indexable URL instead of one client-swapped page. Previously every `hreflang`/`canonical` pointed at `https://signature.cat/`, so pl/de/fr could never be indexed - the core SEO bug this fixes.
  - **`build.mjs` (new, zero-dep Node):** pre-renders `/` (en, x-default), `/pl/`, `/de/`, `/fr/` from the single `index.html` + `assets/js/i18n.js`. Per page it sets `<html lang>`, localized `<title>`/meta-description/Open Graph/Twitter/JSON-LD, `og:locale` (+alternates), self-canonical, an identical reciprocal `hreflang` block (en/pl/de/fr/x-default, trailing-slash form), fills the JS-only `data-i18n` placeholders so crawlers get real content, and rewrites page-level asset refs to root-absolute (`/assets/...`). Also regenerates `sitemap.xml` (4 URLs, reciprocal hreflang). HTML-escapes all injected copy (`&` etc.), preserves `{{del}}` literals, asserts idempotency + child-element-free `[data-i18n]` + slash-terminated URLs.
  - **`app.js`:** locale is now derived from the URL **path** (the served page), not navigator/cookie - so the client matches the pre-rendered HTML and never swaps the root. The language switcher sets a `sigcat_locale` cookie (manual override) and navigates to `/pl/` etc. Fixed `PHOTO` to root-absolute (`/assets/img/anna.jpg`) so the hero avatar resolves under `/pl/`.
  - **`cloudflare/` (new):** a Cloudflare Worker (`worker.js` + `wrangler.toml` + `README.md`) for `signature.cat/*` that does the **server-side** browser-language redirect on `/` only - cookie (manual choice) wins, else `Accept-Language`; English/crawlers stay on `/`. 302 + `Vary` + `no-store`; everything else passes through to the origin. Deployed separately (DevOps owns the zone/route/DNS); the site works without it.
  - **`404.html` (new):** static `noindex` fallback.
- **Why:** Get pl/de/fr indexed (distinct URLs + valid reciprocal hreflang), and give visitors a browser-language redirect with a manual override - without the SEO hazard of a client-side root redirect (validated against Google's i18n guidance).
- **Scope:** landingpage only. **Cross-team (DevOps):** create/confirm the `signature.cat` Cloudflare zone (proxied, SSL Full) + deploy the Worker + bind the `signature.cat/*` route. The per-locale pages + hreflang ship on GitHub Pages independently and work meanwhile.
- **Build note:** run `node build.mjs` after editing `index.html` or `i18n.js`, and commit the regenerated `/ /pl/ /de/ /fr/ sitemap.xml`. Generated files carry a "do not edit" banner.

## 2026-06-13 — Conditional card: add "section removed" case, colored status dots, unclipped tag borders, mobile auto-play

- **What:**
  1. **Card 3 (Conditional blocks) — added the "value absent" case:** the loop now demonstrates BOTH outcomes. The phone line still collapses its `{{del}}`/`{{/del}}` tags when the value is present (section stays), and now also fully removes the whole conditional line when the value is missing (section znika — no empty gap). New 4-phase IntersectionObserver loop: `raw template → value present → raw template → value absent → repeat` (2.5s per phase, 10s cycle).
  2. **Unclipped tag borders:** the `{{del}}`/`{{/del}}` chip borders were being cut off by `.cond-tag { overflow:hidden }` with no vertical padding. Added `align-items:center` + vertical padding to `.cond-tag` and bumped `.cond-tag code` padding (`1px 4px` → `2px 5px`) with `line-height:1.4`, so the rounded border renders fully on all four sides.
  3. **Colored status dots:** the status line dot + text now turn **green** for "Telefon obecny — sekcja zostaje" (`.cond-status.present`) and **red** for the new "Telefon nieobecny — sekcja znika" (`.cond-status.absent`). The raw-template state keeps the neutral pink-accent dot. Added theme-aware `--ok`/`--bad` tokens (Light: `#1f9d57`/`#d6453d`; Dark: brighter `#34d17e`/`#ff6b61` for contrast).
  4. **Mobile (no-hover) auto-play:** Card 1 (Smart variables) and Card 2 (Personalized per user) previously only animated on hover/focus, so nothing moved on touch devices. On `(hover: none)` devices the resolved values in Card 1 are now revealed via CSS, and Card 2 auto-cycles `{{firstname}}/{{lastname}}` ↔ "Anna Kowalska" every 2.6s while on screen (IntersectionObserver-gated). Card 3 was already IO-driven and works on mobile unchanged.
- **Why:** Tomasz's fourth round of conditional-card refinements.
- **Scope:** landingpage only. No backend/DevOps changes. No inter-team message required.
- **Implementation:** `assets/css/style.css` (`--ok`/`--bad` tokens in `:root` + dark block; `.cond-tag` padding/align fix; `.cond-line` collapse via `max-height`/`opacity` + `.line-gone`; `.cond-status.present`/`.absent` dot+text colors; `@media (hover:none)` reveal for `.card-vars .var-val`; reduced-motion override extended to `.cond-line`); `assets/js/app.js` (`initConditionalCard` tri-state `setStatus` + `showRaw`/`showPresent`/`showAbsent` + 4-phase loop; `initPersonalizeCard` `(hover:none)` IO auto-cycle); `assets/js/i18n.js` (new `feat.c3.statusAbsent` in en/pl/de/fr).
- **Design impact (Light + Dark):** Verified both themes. Present state: green dot + green label, tags faded, phone row stays. Absent state: red dot + red label, entire phone row removed with no orphaned gap, card height stays stable. Tag chip borders fully visible in the raw state. Achromatic + single-pink-accent system preserved for the raw/template state.
- **Performance:** No new fonts/libraries. All animations remain `transform`/`opacity`/`max-height` and IntersectionObserver-gated (Card 1/2 mobile cycles and Card 3 loop pause when off-screen or tab hidden).
- **A11y:** All motion stays disabled under `prefers-reduced-motion: reduce` (Card 3 settles on the present state; Card 1/2 mobile auto-cycle is skipped). Green/red status colors meet WCAG AA contrast in Light + Dark; the cue is carried by both color AND text, not color alone. No horizontal overflow at 390px.
- **Verified:** Playwright QA in Light + Dark + mobile (390px, `hover:none`). Card 3 loop sampled across 10s — raw (pink dot) → present (green `rgb(31,157,87)`, tags hidden, line kept) → raw → absent (red `rgb(214,69,61)`, `line-gone`, max-height 0) → repeat. Tag borders render fully (vertical padding applied). Mobile: Card 1 `.var-val` revealed (max-width 220px, opacity 1, "Anna"); Card 2 auto-cycles "Anna Kowalska" ↔ "{{firstname}} {{lastname}}"; Card 3 cycles all three states once on screen. 0 console/page errors; no horizontal overflow.

## 2026-06-13 — Card demo polish (marquee on hover, smooth swap, single-line conditional), copy & i18n updates

- **What:**
  1. **Card 1 (Smart variables) — values keep scrolling on hover:** removed the `animation-play-state: paused` rule on `.card-vars:hover .var-track`, so the resolved-value marquee keeps moving sideways while the user hovers (it no longer freezes).
  2. **Card 2 (Personalized per user) — smoother variable→name transition:** the `{{firstname}}`/`{{lastname}}` chips now swap to "Anna"/"Kowalska" with the same fade/lift/blur transition used by the hero footer-preview (`.sig-card .var.swapping`). Added `display:inline-block` + a `.28s` transition on `opacity/transform/filter` to `.pers-var`, a `.pers-var.swapping` state (`opacity:0; translateY(-4px); blur(2px)`), and a reduced-motion override. `initPersonalizeCard()` now uses a `swapVar()` helper (add `.swapping` → wait 280ms → change text → double-rAF removes the class) with a 260ms stagger between the two fields.
  3. **Card 3 (Conditional blocks) — single line, slower, simpler status:** the `{{del}}`/`{{/del}}` tags and the phone line now stay on **one line** so the card no longer stretches when the closing tag appears. `.cond-line` is `flex-wrap:nowrap; gap:4px; min-width:0`; `.cond-text` truncates with ellipsis if needed; `.cond-tag code` shrunk (11px→10px, padding `1px 6px`→`1px 4px`). The fade loop was slowed to **every 5s** (tags fade at 5000ms, loop at 10000ms; was 2200/5200ms). Status copy simplified to `feat.c3.statusPresent` = "Telefon obecny — sekcja zostaje" (and EN/DE/FR equivalents).
  4. **Admin kicker:** `admin.kicker` shortened from "Stworzone przez Administratora Google Workspace" to "Stworzone przez" (EN "Built by", DE "Entwickelt von", FR "Conçu par"). `admin.title` left unchanged per request.
  5. **Branding chip:** `brand.chip` changed to "Real-time marketing" in all four locales (was PL "Taki sam u wszystkich" / EN "Same for everyone" / etc.).
  6. **Pricing title:** `pricing.title` → PL "Proste rozliczenie, które wspiera rozwój Twojej firmy" (EN "Simple pricing that supports your company's growth", DE/FR equivalents).
  7. **Pricing sub:** `pricing.sub` tail changed to PL "…niższa stawka za miejsce. Nie musisz obawiać się wzrostu cennika wraz ze wzrostem działalności." (was "…niższa stawka za miejsce — rozliczenie miesięczne w USD."); EN/DE/FR updated to match.
  8. **Pricing note — removed "(graduated)":** the `(graduated)` parenthetical was dropped from `pricing.note` in all four locales.
- **Why:** Tomasz's third round of landing-page refinements.
- **Scope:** landingpage only. No backend/DevOps changes. No inter-team message required.
- **Implementation:** `assets/css/style.css` (Card 1 marquee no-pause-on-hover; `.pers-var` + `.pers-var.swapping` transition; `.cond-line` nowrap/`.cond-text` ellipsis/smaller `.cond-tag code`); `assets/js/app.js` (`initPersonalizeCard` `swapVar()` helper + stagger; `initConditionalCard` 5s/10s timings; updated fallback status string); `assets/js/i18n.js` (en/pl/de/fr: `feat.c3.statusPresent`, `admin.kicker`, `brand.chip`, `pricing.title`, `pricing.sub`, `pricing.note`); `index.html` (static fallback text for `admin.kicker`, `brand.chip`, `pricing.sub`).
- **Design impact (Light + Dark):** Verified both themes. Card 1 marquee animates continuously under hover; Card 2 name swap matches the hero preview's motion; Card 3 holds a constant height (cond-line locked to one 28px line — `{{del}} Phone/Telefon: +48 797 891 447 {{/del}}`), no more stretch. All copy renders within the existing achromatic + single-pink-accent system.
- **Performance:** No new fonts/libraries; all animations remain `transform`/`opacity`/`filter` and IntersectionObserver-gated. Slowing Card 3 to a 10s cycle reduces repaint frequency.
- **A11y:** All motion (marquee, Card 2 swap, Card 3 fade) stays disabled under `prefers-reduced-motion: reduce` via overrides. Text contrast meets WCAG AA in Light + Dark. No horizontal overflow at 390px.
- **Verified:** Playwright QA in Light + Dark + mobile (390px), EN + PL. Card 1 marquee `translateX` keeps advancing during hover; Card 2 mid-swap shows `.swapping` then resolves to "Anna Kowalska"; Card 3 `cond-line` height 28px / `flex-wrap:nowrap` with both `{{del}}`/`{{/del}}` on one line; admin kicker "STWORZONE PRZEZ" / brand chip "Real-time marketing" / pricing title+sub+note updated with no "graduated" (`hasGraduated:false`); 0 console/page errors; no horizontal overflow at 390px.

## 2026-06-13 — Feature-card height lock, Card 1/3 demo fixes, section reorder, Admin & Branding refinements

- **What:**
  1. **Feature cards — fixed target height:** the three top cards (`.card-compact`) now have a locked `min-height: 372px` so they no longer grow/jump when their demos fill in (hover-reveal on Card 1, `{{del}}` loop on Card 3). On mobile (<=680px, single column) the lock is released (`min-height: 0`). QA confirmed a constant 372px across rest + all hover frames (previously a transient resize during the value-expand transition).
  2. **Card 1 (Smart variables):** removed the "Hover to see example values" hint (`feat.c1.hint` / `.card-hover-hint`). Each chip is now `<span class="var-chip"><code>{{token}}</code><span class="var-val">VALUE</span></span>`; the value side expands from `max-width:0` to `220px` on hover so the longest value ("Head of Marketing") fits fully inside the chip with no overflow.
  3. **Card 3 (Conditional blocks):** the demo now always shows the full conditional block including both `{{del}}` and `{{/del}}` tags. When the phone value is present the animation fades **only the tags** (`.cond-line.tags-hidden .cond-tag`) — the phone line/section stays in place. Status copy reworded to `feat.c3.statusRaw` ("Template with conditional tags") and `feat.c3.statusPresent` ("Phone present — section kept, tags removed"); the old "section removed / missing" collapse state was dropped.
  4. **Section order:** moved `#how` (How it works) to sit directly above `#pricing` (new order: features → branding → admin → security → how → pricing → docs → faq).
  5. **Admin section (`#admin`):** "Admin" → "Administrator" in kicker + title; description reworded to "…so this tool fits how your organization is already managed — not the other way around."; section title + description are now left-aligned (removed `center` from `.section-head`); replaced the "Departments" card with a globe-icon "Per-locale signature languages" card (footers in each branch's own language for foreign offices).
  6. **Branding section (`#branding`):** swapped the example avatar to `assets/img/tomasz.jpg`; role → `SystemAdmin`, email → `tomek@signature.cat`; replaced the justjoin.it / Rocket Jobs banners with three generic example campaigns (`data-brand="sale"|"product"|"event"`); raised the banner field height (`.ad-banner min-height: 96px → 120px`) so content no longer clips; added a 4th bullet (`brand.p4`) about reacting in real time (Realtime marketing).
  7. **i18n (en/pl/de/fr):** updated for all of the above (`feat.c3.*`, `brand.p4`, generic ad-banner copy + eyebrows, `admin.kicker/title/sub`, `admin.c2.t/d`).
- **Why:** Tomasz's second round of landing-page refinements.
- **Scope:** landingpage only. No backend/DevOps changes. No inter-team message required.
- **Implementation:** `index.html` (card 1 chip markup, card 3 conditional markup, `#how` moved above `#pricing`, admin head left-aligned + Administrator wording + per-locale card, branding role/email/avatar + generic banners + 4th bullet); `assets/css/style.css` (`.card-compact min-height` lock + mobile release, `.var-chip`/`.var-val` flex hover-expand, `.cond-tag`/`.cond-line.tags-hidden` fade, `.brand-avatar` → tomasz.jpg, `.ad-banner` taller + sale/product/event gradients); `assets/js/app.js` (`initConditionalCard` now toggles `tags-hidden` on the line so the section stays; status uses `statusRaw`/`statusPresent`); `assets/js/i18n.js` (all 4 langs); new `assets/img/tomasz.jpg` (face-centred 180×180 crop, ~5KB).
- **Design impact (Light + Dark):** Verified both themes. Locked card height removes the layout jump; Card 1 values legible inside chips; Card 3 tags fade cleanly while the line stays; Admin header left-aligned reads as a normal section; branding banners use white text on dark gradients (AA contrast in both modes).
- **Performance:** No new fonts/libraries; banners remain pure CSS gradients; all animations are `transform`/`opacity` and IntersectionObserver-gated. The fixed `min-height` removes hover-driven reflow.
- **A11y:** All motion stays disabled under `prefers-reduced-motion: reduce` (Card 3 shows the tags-hidden static state). Text contrast meets WCAG AA in Light + Dark. No horizontal overflow at 390px.
- **Verified:** Playwright QA in Light + Dark + mobile (390px). Card height constant at 372px across rest and all hover frames (no jump); all 18 Card 1 value chips report no clipping; Card 3 cycles raw↔rendered with both `{{del}}` tags present and the phone line retained; all three banner variants fit the 120px field with no clipping; section order features→…→how→pricing confirmed; Admin header left-aligned with Administrator wording + per-locale card; Branding shows tomasz.jpg / SystemAdmin / tomek@signature.cat / Realtime-marketing bullet; 0 console/page errors; no horizontal overflow at 390px.

## 2026-06-13 — Interactive feature cards, Employer-branding & Workspace-Admin sections, language button, security permissions

- **What:**
  1. **Language switcher:** removed the `lang-globe` SVG from the desktop language button — it now shows only the flag + locale code (e.g. `🇬🇧 EN`).
  2. **Features section ("Everything you need…"):** reduced the height of the three top cards (`.card-compact`). Card 1 (Smart variables) now shows the variables in an auto-scrolling carousel that, on hover, flips each `{{variable}}` chip to its example resolved value (`{{firstname}}`→Anna, `{{jobtitle}}`→Head of Marketing, etc.). Card 2 (Personalized per user) shows `{{firstname}}` and `{{lastname}}` auto-filling on hover, and the copy now says signatures are rendered from "the template you created" instead of "a single template". Card 3 (Conditional blocks) demonstrates the `{{del}}` block live: it collapses the phone section and shows "Phone missing — section removed" when the value is absent in the Directory, then restores it on loop.
  3. **New section `#branding` — Employer branding in every email:** an example signature for Tomasz Piasecki (IT Administrator) with a rotating marketing banner inside the footer that swaps to a different campaign every 3s with a fade/scale animation (justjoin.it "What about that Eldorado? IT Salary Report 2025/2026", a Rocket Jobs slide, and an event slide). Copy frames every employee signature as an always-on marketing channel changeable for everyone at once. Added nav link `nav.branding`.
  4. **New section `#admin` — Designed by a Google Workspace Admin:** three cards (Group management, Departments, Organizational Units) framing the product around real Workspace structures so rollout is easier.
  5. **Security section:** added two items — `User permission levels` (granular access for admins/editors/viewers) and `Audit-ready accountability`.
- **Why:** Tomasz's landing-page improvement request — make the feature cards more illustrative/compact, demonstrate the conditional-block value visually, surface the employer-branding banner use case, position the product as Admin-designed, and make the user-permission management explicit in Security.
- **Scope:** landingpage only. No backend/DevOps changes. No inter-team message required.
- **Implementation:** `index.html` (button markup, 3 card demos, 2 new `<section>`s, 2 security items, nav link); `assets/css/style.css` (~150 lines appended: `.card-compact` with `min-width:0` to keep the 3-up grid columns equal, `.var-carousel`/`.var-track`/`.var-chip` hover-flip, `.pers-*`, `.cond-*` collapse, `.brand-*`, `.ad-banner`/`.ad-slide` gradient banners, responsive + dark + reduced-motion overrides); `assets/js/app.js` (`initPersonalizeCard`, `initConditionalCard`, `initAdBanner`, all IntersectionObserver-gated and reduced-motion-aware); `assets/js/i18n.js` (new keys in en/pl/de/fr, updated `feat.c2.d`). Added `assets/img/footer-example.jpg` (reference only — the live banners are CSS gradients, not raster).
- **Design impact (Light + Dark):** Verified both themes. Feature cards are shorter and equal-width; carousel masked with a fade edge; banner uses white text on dark gradients (contrast OK in both modes); all new sections follow the achromatic + single-pink-accent system.
- **Performance:** No new fonts or libraries; banners are pure CSS gradients (no images); all animations are `transform`/`opacity` only and gated by IntersectionObserver so off-screen sections don't animate. No layout-thrash.
- **A11y:** All motion (carousel, hover flips, `{{del}}` loop, 3s banner rotation) is disabled under `prefers-reduced-motion: reduce`. Text contrast meets WCAG AA in Light and Dark. No horizontal overflow at 390px.
- **Verified:** No console/page errors; 3-up feature grid renders equal columns (was a grid-blowout bug from the wide carousel, fixed with `min-width:0`); card hover-flip, firstname/lastname auto-fill, `{{del}}` collapse loop, and 3s banner rotation all confirmed working; Light + Dark + mobile (390px, no overflow) screenshots reviewed.

## 2026-05-31 — Mobile navbar: move language switcher into hamburger menu

- **What:** On mobile (<=680px) the navbar language switcher is now hidden and language selection lives inside the hamburger menu instead. Fixes overlapping navbar elements on iPhone 13 / Safari, where the brand wordmark collided with the language switcher and pushed the layout.
- **Why:** The compact in-navbar language button still took horizontal space and, combined with the brand + CTA, overflowed on narrow screens.
- **Scope:** landingpage.
- **Implementation:** Added a `.nav-lang` block at the end of `#nav-links` (hidden on desktop, shown only inside the open mobile menu) with a localized "Language" label and a 2x2 grid of locale buttons. They reuse the existing `data-lang` switching logic; the active locale is marked with `aria-current="true"`. Selecting a language closes the menu. Desktop keeps the existing dropdown switcher unchanged. Added i18n key `nav.language` (en: Language, pl: Jezyk, de: Sprache, fr: Langue).
- **Verified:** iPhone 13 viewport (390x844) — no horizontal overflow (scrollWidth == 390), hamburger visible, navbar language switcher hidden; opening the menu shows the language grid; switching locale works and closes the menu. Desktop unchanged (dropdown visible, in-menu block hidden).

## 2026-05-31 — favicon.ico + footer legal links

- **What:** (1) Set the site favicon to the newly added `assets/img/favicon.ico` (declared with `sizes="any"`, PNG kept as a secondary modern fallback). (2) Repointed the footer legal links from `app.signature.cat/legal/*` to the public site paths: Privacy -> `https://signature.cat/privacy`, Terms -> `/terms`, DPA -> `/dpa`, Sub-processors -> `/subprocessors`.
- **Why:** Use the supplied .ico favicon and host legal pages on the apex marketing domain rather than the app subdomain.
- **Scope:** landingpage.
- **Note:** Verified `favicon.ico` exists, is git-tracked, and resolves live at https://signature.cat/assets/img/favicon.ico (HTTP 200). A `favicon-reversed.ico` is also present in the repo but the standard `favicon.ico` (cat on pink, matching the logo) is the one referenced.

## 2026-05-30 — New logo, removed band glow, masked signature icons

- **What:** (1) Replaced the brand logo and site favicon/apple-touch with the newly supplied rounded app-icon (`logo-singaturecat.jpg` -> overwrote `logo-mark.png`, `favicon.png`, `apple-touch-icon.png`). (2) Removed the decorative `.band::after` radial glow circle in the docs CTA band. (3) Replaced the emoji icons in the signature preview body (envelope / phone / house) with the supplied glyph icons (`mail.jpg`, `phone-5.jpg`, `office.jpg`).
- **Why:** Use the latest brand mark, drop the band glow per request, and use proper branded line icons in the preview.
- **Scope:** landingpage.
- **Icon technique:** The three glyph JPGs (black-on-white) were converted to alpha PNG masks (`ico-mail.png`, `ico-phone.png`, `ico-office.png`, 64px). `.sig-ico` now renders them via CSS `mask-image` with `background-color: currentColor`, so they keep the exact same color modulation as the previous emoji (inherits the signature line color at `opacity: .55`). Fixed 16x16 size as requested.
- **Cleanup:** Dropped the `.band > *` z-index helper that only existed to sit above the now-removed glow (band buttons remain fully clickable).
- **Design impact:** Header/footer logo and favicon updated; docs band is now flat (no glow); preview icons are crisp branded glyphs that recolor with the theme.

## 2026-05-30 — Revert button hover + fix docs-band click blocking

- **What:** (1) Reverted the button hover effect back to the original (color/border change only) — removed the translateY lift, box-shadow and focus-visible ring added earlier today. (2) Fixed the docs CTA band where the "Zacznij teraz" (`.btn-ghost`) button could not be clicked on desktop: the decorative `.band::after` glow circle (top-right) overlapped the right-aligned button and intercepted pointer events.
- **Why:** Restore the preferred, calmer button interaction; make both docs-band CTAs clickable.
- **Scope:** landingpage.
- **Fix detail:** Added `pointer-events: none` + `z-index: 0` to `.band::after`, and `position: relative; z-index: 1` to `.band > *` so the heading and CTA links sit above the decoration. Verified via hit-testing that the topmost element at each band button's center is the link itself.
- **Design impact:** Button hover matches the original design system again; docs band visual unchanged.

## 2026-05-30 — Brand assets, button polish, avatar animation, copy updates

- **What:** (1) Replaced the inline-SVG logo mark with the real brand logo (`signaturecat_logo.jpg` -> `assets/img/logo-mark.png`) in header and footer; replaced the site favicon/apple-touch with `signaturecat-ico-3.jpg` (`favicon.png` 96px + `apple-touch-icon.png` 180px). (2) Buttons (`.btn-primary`, `.btn-ghost`, `.btn-lg`) now have a clear hover animation (translateY lift + shadow) and a focus-visible ring; both hero CTAs link out (docs -> https://signature.cat/docs). (3) On mobile the language-switcher globe icon is hidden and the button is tightened so it no longer stretches the nav. (4) Signature-preview animation: the avatar now swaps from a gradient placeholder to Anna's real photo (`anna.jpg`) as part of the staggered fill; once everything is filled and the 3s hold passes, all variables + the photo reset to placeholders at once (instead of one-by-one). (5) Equalized `.sig-ico` emoji sizes (fixed 16x16 box, centered). (6) Copy updates (see below).
- **Why:** Use real brand assets, make CTAs feel interactive, fix a mobile layout nit, make the animation reset cleaner, and align security/marketing wording with the team's preferred phrasing (PL-first, mirrored to en/de/fr).
- **Scope:** landingpage.
- **Copy changes (PL, mirrored across en/de/fr):** "Hosting w UE (RODO)" -> "Serwery w UE"; "Nie przechowujemy danych Twoich ludzi" -> "...Twoich pracowników"; "...odrzucane" -> "...kasowane"; "Scisla izolacja tenantow" -> "Izolacja danych organizacji" (+ reworded body to "Kazda operacja jest ograniczona do Twojego Workspace i calkowicie izolowana ze wzgledow bezpieczenstwa."); "Renderowanie odporne na injection" -> "...na code injection" (+ body "Szablony stopek sa sanityzowane przy zapisie, celem odpornosci na probe wstrzykniecia zlosliwego kodu."); "Zbudowane na platformie Google Workspace" -> "Stworzone z mysla o srodowisku Google Workspace"; "hosting" -> "serwery" where user-facing; footer "Hosting w UE" -> "Serwery w UE" + added "Stworzone w Polsce". Updated PL meta description and the OG cover tagline for consistency.
- **Design / a11y impact:** New `.logo-mark` is an `<img>` (object-fit cover, fixed 30px). Avatar gains photo/gradient swap with the same fade/blur transition as variables; `.sig-avatar` and the new animation respect `prefers-reduced-motion` (filled photo shown statically). Button hover lift disabled under reduced-motion. Added i18n key `footer.madePL` in all four locales.
- **Performance:** All raster assets are downscaled and optimized (logo 120px PNG ~10KB, favicon 96px ~9.6KB, avatar 160px JPG ~6KB). No new dependencies. Removed the unused `favicon.svg`.

## 2026-05-30 — Hero animation + pricing model update

- **What:** (1) Removed the hero `.eyebrow` badge. (2) Turned the signature preview into an animated demo: name/last name/job title and all body fields are now variables (`{{firstname}}`, `{{lastname}}`, `{{jobtitle}}`, `{{email}}`, `{{phone}}`, `{{department}}`, `{{domain}}`). They resolve to real signature.cat data **one variable at a time** (Anna, Kowalska, Head of Marketing, anna@signature.cat, +48 797 891 447, Marketing, signature.cat), hold the completed signature for 3s, then revert to placeholders one by one — looping forever. Each field carries an uppercase hint label explaining what the variable is for. (3) Reworked the pricing calculator.
- **Why:** The eyebrow was redundant with the H1. The animation makes the variable → real-value concept self-explanatory at a glance. The pricing change aligns the calculator with the requested flat-per-tier model.
- **Scope:** landingpage.
- **Pricing model change:** Switched from graduated (summing each seat at its tier rate) to **flat tier rate × headcount** — the whole headcount is billed at the single tier its size falls into. Examples: 50 users = $40.00 (0.80×50); 80 users = $56.00 (0.70×80); 121 users = $72.60 (0.60×121); 1 user = Free. Removed the "effective rate" line; the calculator now shows `N users × $rate / user / mo` and the monthly total. `rateForCount()` / `computeTotal()` in `assets/js/app.js` are the source of truth — keep tier boundaries in sync with the tier table.
  - NOTE: this intentionally diverges from `signaturecat/app` → `docs/06_stripe_billing.md`, which describes graduated billing. If the marketing estimate must match real Stripe invoices, reconcile the two models (decide whether billing or the landing estimate changes).
- **Design impact:** New states for `.var` (monospace pink placeholder vs resolved value `.is-value`) and a `.swapping` fade/blur transition; `.sig-hint` label chips; `.sig-field` flex layout. Consistent with the existing design system, both Light and Dark.
- **Performance / a11y:** Animation is pure class/text swaps (no layout thrash), pauses when the card is offscreen (IntersectionObserver) or the tab is hidden (visibilitychange), and fully respects `prefers-reduced-motion` (shows the filled signature statically, no loop). i18n: added `hero.hint.email|phone|dept` in en/pl/de/fr; removed obsolete `hero.eyebrow|sigName|sigRole`.

## 2026-05-29 — Initial landing page

- **What:** Built the first static landing page for SignatureCat (https://signature.cat), hosted on GitHub Pages. Single-page site with sections: hero, platform trust strip, features, how-it-works, security, pricing (with live calculator), docs CTA band, FAQ, footer. Added SEO (meta, OG/Twitter, hreflang en/pl/de/fr + x-default, JSON-LD `SoftwareApplication`, `sitemap.xml`, `robots.txt`), `CNAME` (signature.cat), `.nojekyll`, and placeholder SVG assets (favicon, OG cover).
- **Why:** Public marketing entry point for the product; communicates value (central Gmail signature management for Google Workspace), pricing transparency, security posture, and a link to the public docs.
- **Scope:** landingpage.
- **Design impact:** New site implements the shared design system (warm minimalism + glassmorphism, cream `#fff7ed` / ink `#292524`, single pink accent `#f2a8ff`). Tokens defined in `assets/css/style.css` `:root` + `prefers-color-scheme: dark` block. Light + Dark modes, default by system preference. Components introduced: header w/ language switcher, glass hero panel, feature cards, step cards, security list + badges, pricing calculator + tier table, FAQ accordion, footer. Consistent with `01_design-system.md` and the app's visual language — no stylistic drift.
- **Performance impact:** System fonts (no webfont fetch). One CSS file, two small JS files, all local — no runtime CDN, no framework. Inline outline SVG icons (no icon library). Glassmorphism `backdrop-blur` used sparingly (header + hero panel only). Reveal animations are `transform`/`opacity` only, gated behind `IntersectionObserver` and disabled under reduced-motion. Target: fast LCP, low CLS, light bundle.
- **A11y:** WCAG AA contrast (dark text on cream / warm-light text on ink). Semantic landmarks (`header`/`main`/`footer`/`nav`/`section`), labelled controls, focusable language menu with `aria-expanded`/`aria-current`, `prefers-reduced-motion` respected. `<html lang>` updates with the active locale.
- **i18n:** 4 locales (en fallback, pl, de, fr) in `assets/js/i18n.js`. Auto-detection from `navigator.languages`, manual override persisted in `localStorage`. Proper names left untranslated.
- **Pricing source of truth:** Calculator mirrors graduated tiers from `signaturecat/app` → `docs/06_stripe_billing.md` (1 user free; 2–50 $0.80; 51–120 $0.70; 121+ $0.60). `TIERS` array in `assets/js/app.js` must be kept in sync with that doc.

### Note to DevOps Team
- **Context:** The landing links "Docs" to `https://signature.cat/docs`, which must be publicly available alongside the GitHub Pages site at the apex domain.
- **Needed action:** (1) Configure DNS for `signature.cat` to GitHub Pages and enable the Pages custom domain + HTTPS. (2) Decide how `/docs` is served at the apex (e.g., publish `signaturecat/app` docs to that path, or a reverse-proxy / separate Pages site) so the public docs link resolves.
- **Dependency:** Frontend is complete and committed; the `/docs` link and custom-domain HTTPS depend on the DNS/hosting setup owned by DevOps.
