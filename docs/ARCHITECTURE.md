# Architecture and quick feature map

Canonical source and stable install target: `chatgpt-black-terminal-green.user.css` on `main`. There is no separate runtime or build bundle. UserCSS metadata is part of the actual installable file. Preserve the existing namespace and update URL.

## Where to make changes

Search for the numbered comment headings in the stylesheet rather than relying on line numbers (which move).

| Section | Responsibility |
| --- | --- |
| 01 — THEME PALETTE | Four original BTG colors plus derived shades; adjustable source of truth |
| 02 — NATIVE THEME TOKENS | Native surface, foreground, border, composer, menu, field, selection and compatibility tokens; prefer these over selector proliferation |
| 03 — APP SHELL | Sidebar, navigation, selected and hover rows |
| 04 — MESSAGE BUBBLES | User messages and conversation surfaces |
| 05 — COMPOSER | Input, placeholders, voice and composer interaction states |
| 06 — ATTACHMENT AND SUGGESTION MENU | Attachments, menus and suggestions |
| 07 — NATIVE MENUS AND EFFORT CONTROL | Native menus and effort slider |
| 08 — INLINE CODE & CONVERSATION CONTENT | Inline code, content and native typography |
| 09 — NATIVE PROGRESS METERS | Progress tracks; preserve semantic warning/error colors |
| 10 — INTERACTIVE CHECKBOXES | Native and soft file-list checkbox states, segmented selections |
| 11 — OUTLINED DROPDOWN TRIGGERS | Dropdown borders and foreground |
| 12 — INTERACTION AND SCROLLING | Focus, hover, scroll and remaining interaction styles |

## Scope and guardrails

- Domain scope is chatgpt.com and chat.openai.com; native Dark mode is recommended.
- Prefer native CSS variables and stable semantics. Inspect the actual current DOM before inventing selectors; do not globally override every text color, SVG fill or background.
- Preserve semantic warnings, status meters, code syntax, artwork, logos, native layout, focus and control geometry. Keep native browser/OS surfaces separate.
- Keep the established palette: black #000000, bubble #000F00, border #25452C, text #456F4D; derived colors have distinct interaction roles. Low contrast is intentional and documented, not an accessibility claim.
- Check scoped selectors on actual authenticated current interface states without exposing private conversations or account information.

See [README](../README.md), [testing](TESTING.md) and [changelog](../CHANGELOG.md).
