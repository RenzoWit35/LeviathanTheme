# Changelog

All notable changes to the **Leviathan** Obsidian theme are documented here.
This project follows [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [1.0.0] — 2026-05-15

### Added

- Initial release.
- `theme.css` — single-file theme (~1460 lines) mapping the "Subsurface
  Terminal" design system (47 tokens, from Stitch export) onto Obsidian's
  CSS variables.
- Dark-mode primary palette (deep-sea charcoals + bioluminescent cyan
  accents) and a functional light-mode fallback.
- 26 custom `--lev-*` tunable tokens at the top of `theme.css`
  (glow strength, scanline opacity, blur amount, radar sweep duration).
- Styled components:
  - Workspace (top app bar, tabs, ribbon)
  - File explorer with cyan rail on active note
  - Editor (Live Preview + Source + Reading) — headings, links, tags,
    inline code, fenced code blocks with scanline texture, blockquotes,
    horizontal rules, checkboxes, tables, callouts
  - Properties panel + backlinks (glass panels, JetBrains Mono labels)
  - Graph view — concentric sonar rings + rotating radar sweep
    (motion-respecting)
  - Command palette — terminal prompt, hotkey chips, scanline texture
  - Settings modal — vertical tabs with bioluminescent active state,
    custom toggle switches, sliders, dropdowns
  - Status bar with pulsing sync indicator
  - Menus, tooltips, notices
  - Embeds (images, video, iframes) with subtle cyan borders
- Respects `prefers-reduced-motion` for sweep and pulse animations.
- `manifest.json` (`minAppVersion: 1.5.0`).
- README with install, customisation, and community-submission instructions.
- MIT license.
- `design/stitch-mockups/` preserved as design reference and credit.
