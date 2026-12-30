# Changelog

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
