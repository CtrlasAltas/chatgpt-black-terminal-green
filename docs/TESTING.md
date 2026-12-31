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
