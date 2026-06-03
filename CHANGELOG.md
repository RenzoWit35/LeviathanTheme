# Changelog

All notable changes to the **Leviathan** Obsidian theme are documented here.
This project follows [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [1.1.0] — 2026-05-15

### Changed

- Sidebars and ribbon now use the deepest dark (`#0c0e12`) instead of
  mid-tone — striking PDA two-tone contrast between editor and chrome.
- Workspace splits (left/right panes) get a darker, less transparent
  backdrop (`rgba(12,14,18,0.6)`).
- H1 underline switched from neutral white-divider to soft cyan
  (`rgba(164,230,255,0.18)`) so headings feel more "tagged" by the brand.
- H1 size bumped to 2.2em in the reading view (editor live-preview keeps
  the standard size to avoid jarring transitions).
- Completed task-list checkboxes now glow **warm orange** (tertiary) with
  an orange aura — a "task DONE" alarm feel that suits survival logs.

### Added — graph view glow-up

- Brighter graph color palette: lines `rgba(76,214,255,0.55)` (was 0.35),
  nodes use full `--lev-primary-container` (`#00d1ff`), and **unresolved
  links are now warm orange** (`--lev-tertiary-fixed-dim`) instead of dull
  grey — every "blueprint needed" node pops like a Subnautica PDA marker.
- Focused/hovered node forced to pure white for maximum pop.
- Atmospheric backdrop: edge vignette + vertical depth gradient (lighter
  at the surface, darker toward the abyss).
- Denser sonar grid — 6 concentric rings (was 4) with a tighter spacing
  and an alpha falloff toward the outer edge.
- Radar sweep refined: brighter leading edge, longer fadeout trail.
- **Bioluminescent plankton drift** — 12 tiny cyan/seafoam/orange dots
  slowly rise across the graph (45s loop, `mix-blend-mode: screen` so they
  add light without obscuring nodes).
- **Periodic sonar ping pulse** — a soft cyan ring expands from the centre
  every 6 seconds; mix-blend-mode screen, low opacity, doesn't interfere
  with interaction.
- Graph controls panel restyled as a hardware sonar instrument: chunky
  cyan border, inner top-highlight, "// SONAR.CONFIG" header label, dashed
  separators between sections, LED-pip bullet next to each control name.
- All new animations gated behind `@media (prefers-reduced-motion: no-preference)`.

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
