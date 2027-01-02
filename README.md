# ChatGPT — Black Terminal Green

A pure-black, muted terminal-green **ChatGPT userstyle** for the **Stylus** browser extension, designed and tested on Firefox. The visual design is deliberately restrained: black surfaces, deep green message bubbles, subtle borders, and soft green text.

**Current version:** 2.0.0 Stable (`2.0.0`) · **License:** GPL-3.0-only

## Preview

![Black Terminal Green running in Firefox: conversation, syntax highlighting, table, sidebar, and effort selector](assets/chatgpt-black-terminal-green-preview.png)

## Install with Stylus

[**Install Black Terminal Green from GitHub**](https://raw.githubusercontent.com/CtrlasAltas/chatgpt-black-terminal-green/main/chatgpt-black-terminal-green.user.css) · [**View on UserStyles.world**](https://userstyles.world/style/32331/chatgpt-black-terminal-green)

The [UserStyles.world installation](https://userstyles.world/api/style/32331.user.css) is also available and automatically mirrors source updates from this repository. Install from either source, not both.

1. Install [Stylus for Firefox](https://addons.mozilla.org/firefox/addon/styl-us/).
2. Open the installation link above and confirm the style in Stylus.
3. In ChatGPT, open **Settings → Appearance** and use native Dark mode.
4. Disable other ChatGPT userstyles and exclude `chatgpt.com` from Dark Reader or similar recoloring extensions to prevent conflicting styles.
5. Refresh ChatGPT.

For automatic updates, install from an online source. If upgrading from a manually pasted style, disable the old copy before installing. Use **Check for update** in Stylus to check manually.

## Palette

| Role | Color |
| --- | --- |
| Main background | `#000000` |
| User message bubble | `#000F00` |
| Borders and controls | `#25452C` |
| Main text | `#456F4D` |

Lighter and darker derived greens distinguish interactive states, links, focus indicators, and selected rows without changing the original palette.

## Features

- Pure-black main surfaces and sidebar
- Green conversation text, message bubbles, and formatted user messages
- Themed composer, send/voice controls, attachment menu, search, tooltips, and menus
- Model and effort selector, settings navigation, and usage progress meters
- Distinct solid picker and soft file-list checkbox states, including mixed, disabled and invalid states
- Appearance dropdowns, segmented selections and neutral card surfaces
- Composer variants retain native transparency and drag-state behavior; progress-meter fallback tracks preserve warning/error fills
- Native layout, keyboard focus, syntax highlighting, semantic status colors, logos, and color swatches retained

CSS-only, with no scripts, remote assets or analytics.

## Compatibility and status

Designed for Firefox with Stylus and ChatGPT's native Dark mode. Light mode, other browsers, and unusual interface states are not fully tested. Browser-managed controls and embedded content may remain unchanged.

ChatGPT interface updates may affect the theme. Report issues using the link below.

The text palette is intentionally dim and does not meet the usual 4.5:1 contrast target for normal text. If you need higher contrast, adjust the primary green variable in the palette or disable the style. Native number-input spinner controls, application logos, color swatches, and images are intentionally preserved.

For a reproducible report, please include your Firefox and Stylus versions, the theme version, the affected interface and a screenshot with private information redacted. Do not post conversation contents, cookies, account details, or full browser diagnostic dumps.

[Report an issue](https://github.com/CtrlasAltas/chatgpt-black-terminal-green/issues) · [Release history](https://github.com/CtrlasAltas/chatgpt-black-terminal-green/releases) · [Changelog](CHANGELOG.md)

## Maintenance and collection

[Browse all CtrlasAltas Stylus themes](https://github.com/CtrlasAltas/stylus-themes) · [Architecture](docs/ARCHITECTURE.md) · [Testing](docs/TESTING.md)

## License

Copyright © 2026 CtrlasAltas. Released under the [GNU General Public License v3.0](LICENSE) (GPL-3.0-only).

This is an independent community-made userstyle and is not affiliated with or endorsed by OpenAI.
