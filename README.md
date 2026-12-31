# ChatGPT — Black Terminal Green

A pure-black, muted terminal-green **ChatGPT userstyle** for the **Stylus** browser extension, designed and tested on Firefox. The visual design is deliberately restrained: black surfaces, deep green message bubbles, subtle borders, and soft green text.

**Current version:** 2.0.0 Stable (`2.0.0`) · **License:** GPL-3.0-only

## Screenshot

![Black Terminal Green running in Firefox: conversation, syntax highlighting, table, sidebar, and effort selector](assets/chatgpt-black-terminal-green-preview.png)

*Actual Firefox screenshot of Beta 1, with account details and an unrelated performance overlay redacted. The example content and its sample color swatches are fictional.*

## Install with Stylus

[**Install Black Terminal Green from GitHub**](https://raw.githubusercontent.com/CtrlasAltas/chatgpt-black-terminal-green/main/chatgpt-black-terminal-green.user.css) · [**View on UserStyles.world**](https://userstyles.world/style/32331/chatgpt-black-terminal-green)

The [UserStyles.world installation](https://userstyles.world/api/style/32331.user.css) is also available and automatically mirrors source updates from this repository. Install from either source, not both.

1. Install [Stylus for Firefox](https://addons.mozilla.org/firefox/addon/styl-us/).
2. Open the installation link above and confirm the style in Stylus.
3. In ChatGPT, open **Settings → Appearance** and use native Dark mode.
4. Disable other ChatGPT userstyles and exclude `chatgpt.com` from Dark Reader or similar recoloring extensions to prevent conflicting styles.
5. Refresh ChatGPT.

The installable `.user.css` is the complete, editable source. It is scoped to `chatgpt.com` and `chat.openai.com`; the GitHub update URL points to the main branch. UserStyles.world mirrors the same source. [Stylus UserCSS documentation](https://github.com/openstyles/stylus/wiki/Usercss).

### Updating from a beta

If you installed a beta from either online source with update checks enabled, Stylus should upgrade it to `2.0.0` automatically after the source or mirror refreshes. You can also use **Check for update** in Stylus. Keep only one installed copy enabled. If you manually pasted the development CSS into a local style, back it up and disable it before installing the online version for future automatic updates. Do not paste UserCSS metadata into the standard sectional editor.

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

The style follows the application's native CSS variables where possible, using targeted component selectors for the remaining visual inconsistencies. No JavaScript, remote assets, or analytics are included in the stylesheet.

## Compatibility and status

Version 2.0.0 is the first stable release of the rebuilt theme. It was inspected against the authenticated ChatGPT DOM and native CSS in Chromium, including Dark mode. The tested candidate passed CSS structural and selector checks, all 17 offline Firefox regression assertions, and the maintainer's installed Firefox/Stylus visual review. The stable release preserves the candidate's tested CSS rules without changes beyond release metadata and comments.

The offline meter fixture passed at 54%, 5%, and 0%, including amber and red semantic fills; live ChatGPT verification at the low thresholds remains pending. Chromium progress-meter selectors are included, but the complete installed style is validated on Firefox, not Chromium. Native Dark mode is recommended; Light mode, separate code-theme combinations, uncommon or rarely reached states, and cross-origin embedded content are not exhaustively tested. Some Firefox-owned controls and OS/browser dialogs cannot be reliably themed by Stylus.

ChatGPT is continuously evolving. Newly discovered bugs, unthemed elements and future interface changes will be addressed in subsequent updates. Please report regressions via GitHub rather than applying broad global color overrides.

The text palette is intentionally dim and does not meet the usual 4.5:1 contrast target for normal text. If you need higher contrast, adjust the primary green variable in the palette or disable the style. Native number-input spinner controls, application logos, color swatches, and images are intentionally preserved.

For a reproducible report, please include your Firefox and Stylus versions, the theme version, the affected interface and a screenshot with private information redacted. Do not post conversation contents, cookies, account details, or full browser diagnostic dumps.

[Report an issue](https://github.com/CtrlasAltas/chatgpt-black-terminal-green/issues) · [Release history](https://github.com/CtrlasAltas/chatgpt-black-terminal-green/releases) · [Changelog](CHANGELOG.md)

## Maintenance and collection

[Browse all CtrlasAltas Stylus themes](https://github.com/CtrlasAltas/stylus-themes) · [Architecture](docs/ARCHITECTURE.md) · [Testing](docs/TESTING.md)

## License

Copyright © 2026 CtrlasAltas. Released under the [GNU General Public License v3.0](LICENSE) (GPL-3.0-only).

This is an independent community-made userstyle and is not affiliated with or endorsed by OpenAI.
