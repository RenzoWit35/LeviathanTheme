---
name: Subsurface Terminal
colors:
  surface: '#111318'
  surface-dim: '#111318'
  surface-bright: '#37393e'
  surface-container-lowest: '#0c0e12'
  surface-container-low: '#1a1c20'
  surface-container: '#1e2024'
  surface-container-high: '#282a2e'
  surface-container-highest: '#333539'
  on-surface: '#e2e2e8'
  on-surface-variant: '#bbc9cf'
  inverse-surface: '#e2e2e8'
  inverse-on-surface: '#2f3035'
  outline: '#859399'
  outline-variant: '#3c494e'
  surface-tint: '#4cd6ff'
  primary: '#a4e6ff'
  on-primary: '#003543'
  primary-container: '#00d1ff'
  on-primary-container: '#00566a'
  inverse-primary: '#00677f'
  secondary: '#daffeb'
  on-secondary: '#003827'
  secondary-container: '#00f7b6'
  on-secondary-container: '#006d4e'
  tertiary: '#ffd3b4'
  on-tertiary: '#4e2600'
  tertiary-container: '#ffae6d'
  on-tertiary-container: '#793f00'
  error: '#ffb4ab'
  on-error: '#690005'
  error-container: '#93000a'
  on-error-container: '#ffdad6'
  primary-fixed: '#b7eaff'
  primary-fixed-dim: '#4cd6ff'
  on-primary-fixed: '#001f28'
  on-primary-fixed-variant: '#004e60'
  secondary-fixed: '#3dffbf'
  secondary-fixed-dim: '#00e1a6'
  on-secondary-fixed: '#002115'
  on-secondary-fixed-variant: '#00513a'
  tertiary-fixed: '#ffdcc4'
  tertiary-fixed-dim: '#ffb77f'
  on-tertiary-fixed: '#2f1500'
  on-tertiary-fixed-variant: '#6f3900'
  background: '#111318'
  on-background: '#e2e2e8'
  surface-variant: '#333539'
typography:
  headline-lg:
    fontFamily: Inter
    fontSize: 32px
    fontWeight: '700'
    lineHeight: '1.2'
    letterSpacing: -0.02em
  headline-md:
    fontFamily: Inter
    fontSize: 24px
    fontWeight: '600'
    lineHeight: '1.3'
    letterSpacing: -0.01em
  headline-sm:
    fontFamily: Inter
    fontSize: 20px
    fontWeight: '600'
    lineHeight: '1.4'
  body-lg:
    fontFamily: Inter
    fontSize: 16px
    fontWeight: '400'
    lineHeight: '1.6'
  body-md:
    fontFamily: Inter
    fontSize: 14px
    fontWeight: '400'
    lineHeight: '1.6'
  label-md:
    fontFamily: JetBrains Mono
    fontSize: 12px
    fontWeight: '500'
    lineHeight: '1.0'
    letterSpacing: 0.05em
  label-sm:
    fontFamily: JetBrains Mono
    fontSize: 10px
    fontWeight: '500'
    lineHeight: '1.0'
    letterSpacing: 0.1em
  code:
    fontFamily: JetBrains Mono
    fontSize: 14px
    fontWeight: '400'
    lineHeight: '1.5'
rounded:
  sm: 0.25rem
  DEFAULT: 0.5rem
  md: 0.75rem
  lg: 1rem
  xl: 1.5rem
  full: 9999px
spacing:
  unit: 4px
  container-padding: 24px
  gutter: 16px
  stack-sm: 8px
  stack-md: 16px
  stack-lg: 32px
---

## Brand & Style
The design system is a high-fidelity, "Altera-tech" inspired interface designed for deep focus and modular information management. It evokes the feeling of a survival PDA or a high-tech habitat terminal submerged in a deep-sea environment. 

The aesthetic is characterized by **Glassmorphism** and **Futuristic HUD** elements. It prioritizes data density and legibility within a dark, atmospheric environment. High-contrast bioluminescent accents guide the user's eye to critical actions, while semi-transparent layers provide a sense of depth and sophisticated technology. The emotional response should be one of calm, professional efficiency punctuated by the vibrant energy of advanced instrumentation.

## Colors
The palette is rooted in the "Deep Sea" abyss, using a base of near-black charcoals and navy to minimize eye strain and maximize the impact of functional glow.

- **Primary (Bioluminescent Cyan):** Used for interactive elements, primary buttons, and active states. It represents the "Altera" brand identity.
- **Secondary (Seafoam):** Used for success states, healthy systems, and secondary data visualizations.
- **Tertiary (Warning Orange):** Reserved for destructive actions, alerts, and critical system notifications.
- **Neutral (Deep Sea):** The foundation of the UI. Backgrounds use a deep #0A0C10, while surfaces utilize semi-transparent variations of this tone to create the glass effect.
- **Text (Altera White):** A high-readability off-white (#E1E8F0) is used for primary content to reduce the harshness of pure white on dark backgrounds.

## Typography
The typography system balances the humanist clarity of **Inter** for long-form note-taking with the technical, monospaced precision of **JetBrains Mono** for metadata and system labels.

- **Headlines:** Set in Inter with tight letter-spacing to feel "engineered."
- **Body:** Inter is used for all markdown content to ensure maximum readability during long research sessions.
- **Labels & Metadata:** All UI labels, file paths, and technical data points use JetBrains Mono in uppercase to mimic terminal readouts.
- **Scale:** On mobile, `headline-lg` should scale down to 24px to maintain the compact HUD aesthetic.

## Layout & Spacing
The layout follows a **Fixed Grid** philosophy within modular containers, simulating a multi-pane instrument panel. 

- **Modular Panels:** The interface is divided into functional zones (Sidebar, Editor, Inspector) separated by distinct 1px semi-transparent dividers.
- **Data Density:** Spacing is compact (using a 4px base unit) to allow for significant information display without scrolling, reminiscent of a high-tech PDA.
- **Reflow:** On desktop, three columns are preferred. On mobile, the UI collapses into a single-pane view where the sidebars are accessible via "slide-in" glass overlays.
- **Margins:** Consistent 24px outer margins provide a "frame" for the UI, reinforcing the screen-within-a-screen aesthetic.

## Elevation & Depth
Depth is created through **Glassmorphism** and light-based hierarchy rather than traditional drop shadows.

- **Backdrop Blur:** Primary containers use a 12px-20px background blur with a 40% opacity neutral fill.
- **Glowing Borders:** Instead of shadows, elevated elements use a 1px solid border. The top and left borders are slightly brighter (#FFFFFF at 15%) while the bottom and right are darker, creating a subtle "etched" look.
- **Active State Glow:** Active or focused elements (like the current note or primary button) feature a subtle outer "bloom" or "glow" using the Primary Cyan color at very low opacity (10-15%).
- **Layers:**
    - Level 0: Deep Sea Background (Solid).
    - Level 1: Main Panel Surfaces (Glass, 40% opacity).
    - Level 2: Modals and Popovers (Glass, 60% opacity, distinct glowing border).

## Shapes
The shape language is "Soft-Tech." While the grid is rigid, the corners are rounded to feel more like high-end industrial hardware (like a handheld device).

- **Standard Elements:** Buttons, inputs, and cards use a 0.5rem (8px) radius.
- **Containers:** Large UI panels and the main editor area use a 1rem (16px) radius to soften the terminal's appearance.
- **Selection Indicators:** Small indicators (like active tab markers) use a 2px radius for a sharper, more precise look.

## Components
Consistent component styling reinforces the "Altera-tech" narrative:

- **Buttons:**
    - *Primary:* Solid Cyan background with black text. On hover, a subtle cyan outer glow.
    - *Ghost:* Cyan 1px border with transparent background. Fills with 10% Cyan on hover.
- **Inputs:** Darker, semi-transparent backgrounds with a 1px bottom-border glow. When focused, the border expands to the full perimeter in Cyan.
- **Cards/Notes:** Glass panels with a subtle "scanline" texture (low-opacity horizontal lines) to add to the terminal feel.
- **Chips/Tags:** Small, pill-shaped elements with JetBrains Mono text. Categorized by color (Cyan for general, Orange for urgent, Seafoam for complete).
- **Checkboxes:** Square with a 2px radius. When checked, they emit a Cyan glow and show a sharp, technical checkmark.
- **Scrollbars:** Ultra-thin (4px) Cyan lines that only appear on hover, minimizing visual clutter.
- **Status Indicators:** Small circular "pips" that pulse slowly when a background process (like Obsidian Sync) is active.