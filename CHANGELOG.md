# Changelog

## 2.0.0 — 2026-12-31

First stable release of the rebuilt theme, promoted from the approved private Beta 3 test build with identical CSS rules.

- Preserve the native default/opaque/inline/secondary composer variants, translucency, blur and drag-active state while retaining the terminal palette.
- Distinguish solid picker checkboxes from the soft selected Space file-list controls, with contrasting checkmarks and native disabled/invalid states.
- Cover native card, secondary text, composer action-bar and segmented selection tokens; retain native selected/hover/focus behavior.
- Keep usage meter tracks green independently of their state, targeting only neutral fill and preserving amber/red semantic fills; add separate Chromium progress selectors.
- Exclude fenced code hosts from the inline-code background rule to preserve code surfaces and syntax highlighting.
- Keep the original four palette colors, native layout, images, logos, charts and meaningful status colors; preserve both domain targets, GPL-3.0-only licensing and update URLs.
- Authenticated Dark-mode DOM/CSSOM audit, CSS structural/selector validation, 17/17 offline Firefox regression checks passed, and approved installed Firefox visual review. Low/exhausted live usage, uncommon states and full installed Chromium appearance are not exhaustively validated.
- Retain the same UserStyles.world listing and GitHub update source. Newly discovered bugs, unthemed elements and future ChatGPT UI changes will be addressed in subsequent updates.

## 2.0.0-beta.2 — 2026-12-30

- Fix white unfilled progress-meter tracks in Settings → Usage when the remaining allowance is low or exhausted, by applying the green track to native progress elements in the audited settings-row container regardless of fill state.
- Preserve the original remaining percentages, meter dimensions, neutral green fill, and native warning/error fill colors.
- Firefox offline simulation passed at 54%, 5%, and 0%. Live ChatGPT confirmation at the low thresholds remains pending.

## 2.0.0-beta.1 — 2026-12-30

First public beta, rebuilt from the original Black Terminal Green userstyle and tested on Firefox.

- Fix the high-contrast setting's outlined dropdown trigger: black background, green label, border and hover colors.
- Package the validated stylesheet as installable, domain-scoped UserCSS with version, author, license, support and update metadata.
- Normalize a multiline selector's whitespace to resolve a formatting warning, without changing its descendant combinator.
- Retain the Firefox-specific `::-moz-progress-bar` rule for neutral Usage meters.

### Changes included from pre-public Alpha revisions

- **Alpha 1:** rebuilt the theme around native CSS variables and the original four-color palette; avoided blanket text and SVG rules.
- **Alpha 2:** corrected the composer surface, attachment menu, sidebar foreground and selected conversation labels.
- **Alpha 3:** themed the model and effort controls, including fill, tick marks and slider thumb.
- **Alpha 4:** themed Firefox Usage meter tracks without changing meter values.
- **Alpha 5:** corrected interactive checkbox states and modern user-message color variables.

### Known limitations

Firefox and native Dark mode were tested. Other browsers, Light mode, remaining uncommon dialogs, embedded content and future interface changes are not fully validated. The muted primary text color is deliberately low-contrast. Native number-input spinner controls, semantic status colors, content artwork, previews and swatches are intentionally preserved.
