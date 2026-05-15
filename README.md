# Leviathan

A deep-sea PDA terminal aesthetic for **Obsidian**, inspired by Subnautica's
Altera-tech research interfaces. Built for survival logs, fauna catalogues,
biome notes, blueprints — anything you'd jot down in a habitat 900 metres
below the surface.

![Leviathan theme preview](./screenshot.png)

## Features

- **Glassmorphic panels** with backdrop blur on sidebars, modals, status bar
- **Bioluminescent cyan accents** on active notes, links, focus states
- **Sonar-style graph view** — concentric rings + rotating radar sweep
- **Terminal command palette** with `>` prompt, hotkey chips, scanline texture
- **Typewriter code blocks** with scanline pattern and warning-orange rail
- **Tag chips** in JetBrains Mono — pill-shaped, glowing, hashtag-uppercase
- **System status bar** with pulsing sync indicator
- **Dark-first** — fully tuned for deep-sea sessions. Light mode is functional
  but the experience is designed around the abyss.
- **Respects `prefers-reduced-motion`** — radar sweep and pulses disable
  automatically for users who request it.

## Installation

### Once approved in the community gallery

1. Open Obsidian → **Settings** → **Appearance**
2. Under **Themes** click **Manage** → **Browse**
3. Search for **Leviathan** and click **Install**
4. Click **Use** to activate

### Manual install (now)

1. Download `theme.css` and `manifest.json` from this repo (or clone it)
2. In your vault, navigate to `.obsidian/themes/Leviathan/`
   (create the folder if it doesn't exist)
3. Place both files inside
4. Open Obsidian → **Settings** → **Appearance** → **Themes** → select **Leviathan**

## Recommended companion plugins (optional)

Not required, but they complement the aesthetic:

- **Style Settings** — exposes the `--lev-*` tokens (glow strength, scanline
  opacity, blur amount, radar speed) as in-app sliders
- **Iconize** — emoji/icon folder labels match the "Fauna / Flora / Blueprints"
  PDA categorisation
- **Dataview** — query your research log like a database
  (`TABLE depth FROM "Fauna" WHERE danger >= 4`)
- **Excalidraw** — sketch biome layouts and habitat diagrams in the same
  visual language

## Customisation

All design tokens live at the top of `theme.css` under `.theme-dark` as
`--lev-*` variables. To tweak without forking the theme, add a CSS snippet in
your vault (`<vault>/.obsidian/snippets/leviathan-overrides.css`) and enable
it under Settings → Appearance → CSS snippets:

```css
.theme-dark {
  --lev-glow-strength: 0.6;       /* louder bloom */
  --lev-scanline-opacity: 0.04;   /* subtler CRT */
  --lev-blur-amount: 24px;        /* heavier glass */
  --lev-radar-sweep-duration: 12s;/* slower sweep */
}
```

## Suggested vault structure (for a Subnautica 2 knowledge base)

```
SubnauticaVault/
├── Fauna/          # Creatures, anatomy, behaviour, danger levels
├── Flora/          # Plants, spores, harvesting notes
├── Biomes/         # Sectors, depth ranges, hazards, resources
├── Blueprints/     # Fragments, requirements, build order
├── Resources/      # Materials, where to find them, drop rates
├── Logs/           # Daily play journal
└── Index.md        # Central hub linking to everything
```

The theme is structure-agnostic — these folders are just a suggestion. Use
tags (`#fauna`, `#danger-high`, `#depth-300m`) to slice across categories.

## Credits

- **Design**: PDA terminal mockups generated with [Stitch](https://stitch.withgoogle.com)
  ("Subsurface Terminal" design system). Source mockups are preserved under
  `design/stitch-mockups/` for reference and remix.
- **Inspiration**: Unknown Worlds Entertainment's *Subnautica* and *Subnautica 2*.
  This is an unofficial fan theme — no affiliation with Unknown Worlds.
- **Fonts**: [Inter](https://rsms.me/inter/) by Rasmus Andersson,
  [JetBrains Mono](https://www.jetbrains.com/lp/mono/) by JetBrains,
  [Material Symbols](https://fonts.google.com/icons) by Google — all loaded
  via Google Fonts CDN.

## License

[MIT](./LICENSE) — do whatever you want, attribution appreciated.

## Changelog

See [CHANGELOG.md](./CHANGELOG.md) for the version history.

## Submitting to the Obsidian community themes gallery

This repo is structured for community submission. To list Leviathan in
Obsidian's in-app theme browser:

1. Tag a release (`git tag 1.0.0 && git push --tags`)
2. Fork [`obsidianmd/obsidian-releases`](https://github.com/obsidianmd/obsidian-releases)
3. Add an entry to `community-css-themes.json`:
   ```json
   {
     "name": "Leviathan",
     "author": "RenzoWit35",
     "repo": "RenzoWit35/LeviathanTheme",
     "screenshot": "screenshot.png",
     "modes": ["dark"]
   }
   ```
4. Open a PR and follow the submission checklist
