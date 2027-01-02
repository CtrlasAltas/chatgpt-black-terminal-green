# Testing and regression checklist

## Automated

The shared read-only Actions validation checks required UserCSS metadata, stable version policy, exact update URL, approved domain scope and lexical delimiter balance. It cannot prove rendered selectors or visual correctness.

## Firefox + Stylus review

- Install candidate separately or test a local development copy; keep one ChatGPT theme enabled and exclude chatgpt.com from Dark Reader. Native Dark mode.
- Sidebar, selected conversation, search, conversation text, heading/table/list/code, user message bubble.
- Composer empty/typing, send/voice, drag/drop, placeholder, attachment/suggestion menu.
- Model/effort menu and slider, settings navigation, appearance dropdown, segmented control.
- Checkbox checked/unchecked/disabled/mixed/invalid and Space file list.
- Native usage/progress meters: preserve warning and error fills; check low thresholds when reachable.
- Focus, hover, active, selected, disabled, scrolling, modal/text contrast, narrow browser width.
- Chrome and other browsers are not a substitute for Firefox confirmation.

## Release gate

Verify the installed candidate version, unchanged namespace and stable update URL, no broad semantic color overrides, accurate changelog/README, privacy-redacted preview and maintainer approval. Compare final CSS against the tested candidate before stable promotion.

Known limitation: current stable release was tested on Firefox/Stylus; live low-threshold meters, Light mode, unusual code theme combinations and uncommon states are not exhaustively tested. Report these honestly, rather than silently marking them verified.

## Stable release verification

Version 2.0.0 is the first stable release of the rebuilt theme. It was inspected against the authenticated ChatGPT DOM and native CSS in Chromium, including Dark mode. The tested candidate passed CSS structural and selector checks, all 17 offline Firefox regression assertions, and the maintainer's installed Firefox/Stylus visual review. The stable release preserves the candidate's tested CSS rules without changes beyond release metadata and comments.

The offline meter fixture passed at 54%, 5%, and 0%, including amber and red semantic fills; live ChatGPT verification at the low thresholds remains pending. Chromium progress-meter selectors are included, but the complete installed style is validated on Firefox, not Chromium. Native Dark mode is recommended; Light mode, separate code-theme combinations, uncommon or rarely reached states, and cross-origin embedded content are not exhaustively tested. Some Firefox-owned controls and OS/browser dialogs cannot be reliably themed by Stylus.
