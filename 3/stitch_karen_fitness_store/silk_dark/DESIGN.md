---
name: Silk Dark
colors:
  surface: '#131313'
  surface-dim: '#131313'
  surface-bright: '#393939'
  surface-container-lowest: '#0e0e0e'
  surface-container-low: '#1c1b1b'
  surface-container: '#201f1f'
  surface-container-high: '#2a2a2a'
  surface-container-highest: '#353534'
  on-surface: '#e5e2e1'
  on-surface-variant: '#c7c4d7'
  inverse-surface: '#e5e2e1'
  inverse-on-surface: '#313030'
  outline: '#908fa0'
  outline-variant: '#464554'
  surface-tint: '#c0c1ff'
  primary: '#c0c1ff'
  on-primary: '#1000a9'
  primary-container: '#8083ff'
  on-primary-container: '#0d0096'
  inverse-primary: '#494bd6'
  secondary: '#c8c6c5'
  on-secondary: '#313030'
  secondary-container: '#474746'
  on-secondary-container: '#b7b5b4'
  tertiary: '#ffb783'
  on-tertiary: '#4f2500'
  tertiary-container: '#d97721'
  on-tertiary-container: '#452000'
  error: '#ffb4ab'
  on-error: '#690005'
  error-container: '#93000a'
  on-error-container: '#ffdad6'
  primary-fixed: '#e1e0ff'
  primary-fixed-dim: '#c0c1ff'
  on-primary-fixed: '#07006c'
  on-primary-fixed-variant: '#2f2ebe'
  secondary-fixed: '#e5e2e1'
  secondary-fixed-dim: '#c8c6c5'
  on-secondary-fixed: '#1b1b1b'
  on-secondary-fixed-variant: '#474746'
  tertiary-fixed: '#ffdcc5'
  tertiary-fixed-dim: '#ffb783'
  on-tertiary-fixed: '#301400'
  on-tertiary-fixed-variant: '#703700'
  background: '#131313'
  on-background: '#e5e2e1'
  surface-variant: '#353534'
  surface-highlight: '#2a2a2a'
  text-primary: '#f8f9fa'
  text-secondary: '#94a3b8'
  shadow-dark: '#0a0a0a'
  shadow-light: '#262626'
typography:
  headline-xl:
    fontFamily: Plus Jakarta Sans
    fontSize: 40px
    fontWeight: '600'
    lineHeight: 48px
    letterSpacing: -0.02em
  headline-lg:
    fontFamily: Plus Jakarta Sans
    fontSize: 32px
    fontWeight: '600'
    lineHeight: 40px
    letterSpacing: -0.01em
  headline-md:
    fontFamily: Plus Jakarta Sans
    fontSize: 24px
    fontWeight: '600'
    lineHeight: 32px
  body-lg:
    fontFamily: Plus Jakarta Sans
    fontSize: 18px
    fontWeight: '500'
    lineHeight: 28px
  body-md:
    fontFamily: Plus Jakarta Sans
    fontSize: 16px
    fontWeight: '500'
    lineHeight: 24px
  label-md:
    fontFamily: Plus Jakarta Sans
    fontSize: 14px
    fontWeight: '600'
    lineHeight: 20px
    letterSpacing: 0.02em
  label-sm:
    fontFamily: Plus Jakarta Sans
    fontSize: 12px
    fontWeight: '600'
    lineHeight: 16px
    letterSpacing: 0.05em
  headline-xl-mobile:
    fontFamily: Plus Jakarta Sans
    fontSize: 32px
    fontWeight: '600'
    lineHeight: 40px
  headline-lg-mobile:
    fontFamily: Plus Jakarta Sans
    fontSize: 28px
    fontWeight: '600'
    lineHeight: 36px
rounded:
  sm: 0.25rem
  DEFAULT: 0.5rem
  md: 0.75rem
  lg: 1rem
  xl: 1.5rem
  full: 9999px
spacing:
  unit: 8px
  container-margin: 24px
  gutter: 16px
  soft-padding: 20px
---

## Brand & Style

The design system is a tactile, modern evolution of neomorphism set within a deep, nocturnal environment. It centers on the "Molded Obsidian" narrative—where the interface feels like a single, continuous sheet of dark material that has been physically pressed and extruded. 

The aesthetic is **Tactile, Soft, and Sophisticated**. It targets high-end productivity tools, creative suites, or premium fintech applications where a sense of physical interaction and focus is paramount. By moving away from flat layers and embracing depth through light and shadow rather than color shifts, the design system creates an immersive, calming workspace that reduces eye strain while maintaining high visual interest.

## Colors

The palette is strictly monochromatic with a singular chromatic accent. The depth of the design system relies on the precise relationship between the background and surface colors to maintain the neomorphic illusion.

- **Background:** A deep, near-black foundation that absorbs light.
- **Surface:** The primary "material" color. All interactive elements share this hex code to ensure the shadow transitions feel organic and seamless.
- **Primary Accent:** Used sparingly for active states, high-priority notifications, or interactive indicators.
- **Shadows:** Unlike light-mode neomorphism, the "light" shadow is subtle and muted to prevent the UI from feeling "glowing" or cluttered.

## Typography

This design system utilizes **Plus Jakarta Sans** for its geometric clarity and modern warmth. In a dark, neomorphic setting, legibility is maintained through high-contrast off-white tones and slightly increased font weights.

- **Headings:** Set in SemiBold (`600`) to stand out against the soft shadows of the UI.
- **Body:** Set in Medium (`500`) to ensure characters remain distinct and readable against the dark surface without the "bleeding" effect often seen with regular weights on dark backgrounds.
- **Hierarchy:** Established primarily through scale and color contrast (Primary Off-White vs. Secondary Slate Gray) rather than weight alone.

## Layout & Spacing

The layout philosophy follows a **Fluid Grid** model with generous internal "breathing room." Neomorphic elements require more space than flat elements to allow their shadow gradients to resolve without overlapping.

- **The 8px Grid:** All margins and paddings are multiples of 8.
- **Generous Gutters:** A minimum 16px gutter is required between neomorphic cards to prevent shadow collisions.
- **Safe Zones:** Components should never touch the edge of the viewport; a minimum 24px margin is maintained on desktop, scaling to 16px on mobile.
- **Stacking:** Elements should be grouped within "Raised" parent containers, creating a clear hierarchy of information clusters.

## Elevation & Depth

Depth is the core mechanic of this design system. It is achieved through two primary states:

1.  **Extruded (Raised):** Elements appear to emerge from the background. 
    - *Shadow Specs:* `drop-shadow: 8px 8px 16px #0a0a0a, -8px -8px 16px #262626`.
2.  **Pressed (Inset):** Elements appear carved into the surface. Use for active buttons, input fields, and sunken tracks.
    - *Shadow Specs:* `inner-shadow: 6px 6px 12px #0a0a0a, -6px -6px 12px #262626`.

**Crucial Rule:** The background color of the element must be identical to the parent surface (`#1c1c1c`). The illusion of depth is broken if the element color differs from the surrounding area. No borders or strokes should be used on neomorphic components.

## Shapes

The design system employs a consistent **Rounded** language. This choice is functional; neomorphic shadows do not wrap convincingly around sharp corners. 

- **Standard Radius:** 12px (`0.5rem`) for small components like buttons and inputs.
- **Large Radius:** 24px (`1.5rem`) for cards and major containers to emphasize the "molded" look.
- **Full Radius:** Used for toggles and tags to create a pill-shaped "carved" or "extruded" effect.

## Components

### Buttons
- **Default:** Raised surface, primary off-white text.
- **Active/Pressed:** Inset shadow state with the Indigo (`#6366f1`) accent applied to the text or icon.
- **Primary:** Raised surface with Indigo text. Never use solid indigo backgrounds, as it destroys the neomorphic depth.

### Input Fields
- **Style:** Always use the "Inset/Pressed" shadow to indicate a field that can be "filled."
- **Focus:** Maintain the inset shadow but add a subtle Indigo outer glow (2px blur) to indicate focus.

### Cards
- **Style:** Raised surface with a 24px corner radius.
- **Padding:** Minimum 24px padding to allow the contents to sit comfortably within the extruded area.

### Chips & Tags
- **Style:** Small pill-shaped extruded elements. 
- **Interaction:** On hover, they transition to a slightly deeper extrusion (increased shadow spread).

### Toggles & Sliders
- **Track:** Inset/pressed horizontal well.
- **Thumb:** A small, circular raised element. When "On," the thumb's light-source shadow can be tinted with Indigo for a subtle glow effect.

### Selection Controls
- **Checkboxes/Radios:** Inset squares/circles. When selected, a small raised "dot" or "check" appears within the carved area, colored in Indigo.