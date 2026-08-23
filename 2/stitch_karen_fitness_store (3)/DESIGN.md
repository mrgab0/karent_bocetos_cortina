---
name: Aura Gold & Onyx
colors:
  surface: '#131313'
  surface-dim: '#131313'
  surface-bright: '#3a3939'
  surface-container-lowest: '#0e0e0e'
  surface-container-low: '#1c1b1b'
  surface-container: '#201f1f'
  surface-container-high: '#2a2a2a'
  surface-container-highest: '#353534'
  on-surface: '#e5e2e1'
  on-surface-variant: '#d0c5af'
  inverse-surface: '#e5e2e1'
  inverse-on-surface: '#313030'
  outline: '#99907c'
  outline-variant: '#4d4635'
  surface-tint: '#e9c349'
  primary: '#f2ca50'
  on-primary: '#3c2f00'
  primary-container: '#d4af37'
  on-primary-container: '#554300'
  inverse-primary: '#735c00'
  secondary: '#c8c6c5'
  on-secondary: '#313030'
  secondary-container: '#474746'
  on-secondary-container: '#b7b5b4'
  tertiary: '#d0cdcd'
  on-tertiary: '#303030'
  tertiary-container: '#b4b2b2'
  on-tertiary-container: '#454545'
  error: '#ffb4ab'
  on-error: '#690005'
  error-container: '#93000a'
  on-error-container: '#ffdad6'
  primary-fixed: '#ffe088'
  primary-fixed-dim: '#e9c349'
  on-primary-fixed: '#241a00'
  on-primary-fixed-variant: '#574500'
  secondary-fixed: '#e5e2e1'
  secondary-fixed-dim: '#c8c6c5'
  on-secondary-fixed: '#1c1b1b'
  on-secondary-fixed-variant: '#474746'
  tertiary-fixed: '#e4e2e1'
  tertiary-fixed-dim: '#c8c6c6'
  on-tertiary-fixed: '#1b1c1c'
  on-tertiary-fixed-variant: '#474747'
  background: '#131313'
  on-background: '#e5e2e1'
  surface-variant: '#353534'
typography:
  headline-xxl:
    fontFamily: Hanken Grotesk
    fontSize: 64px
    fontWeight: '800'
    lineHeight: 72px
    letterSpacing: -0.02em
  headline-lg:
    fontFamily: Hanken Grotesk
    fontSize: 40px
    fontWeight: '700'
    lineHeight: 48px
    letterSpacing: -0.01em
  headline-lg-mobile:
    fontFamily: Hanken Grotesk
    fontSize: 32px
    fontWeight: '700'
    lineHeight: 38px
  body-lg:
    fontFamily: Manrope
    fontSize: 18px
    fontWeight: '400'
    lineHeight: 28px
  body-md:
    fontFamily: Manrope
    fontSize: 16px
    fontWeight: '400'
    lineHeight: 24px
  label-sm:
    fontFamily: JetBrains Mono
    fontSize: 12px
    fontWeight: '500'
    lineHeight: 16px
    letterSpacing: 0.05em
rounded:
  sm: 0.125rem
  DEFAULT: 0.25rem
  md: 0.375rem
  lg: 0.5rem
  xl: 0.75rem
  full: 9999px
spacing:
  unit: 8px
  container-max: 1280px
  gutter: 24px
  margin-mobile: 16px
  margin-desktop: 64px
  section-gap: 120px
---

## Brand & Style

The design system embodies a premium, high-performance fitness lifestyle. It targets an elite demographic that values exclusivity, discipline, and aesthetic excellence. The visual direction is **Corporate / Modern** with a **Minimalist** foundation, utilizing high-contrast elements to evoke strength and luxury. 

The user experience should feel like stepping into a private, high-end training facility—quiet, focused, and powerful. We achieve this through deep tonal depth, expansive whitespace (or "blackspace"), and sharp, purposeful accents of gold that guide the user toward action.

**Key Principles:**
- **Exclusivity:** Large-scale imagery and ample breathing room between elements.
- **Precision:** Perfect alignment and consistent geometric shapes.
- **Energy:** Dynamic use of gold gradients and high-contrast typography to create a sense of momentum.

## Colors

The palette is anchored in a true dark mode aesthetic to maintain a luxurious feel.

- **Primary (Metallic Gold):** Used sparingly for high-impact CTAs, active states, and progress indicators. It represents the "reward" and the "standard."
- **Secondary (Onyx):** The primary background color for large sections and containers to provide a deep, immersive experience.
- **Tertiary (Charcoal):** Used for elevated surfaces like cards, input fields, and hover states to create subtle depth.
- **Neutral (Absolute Black):** Reserved for the base layer of the application, ensuring the gold accents pop with maximum luminosity.
- **Accents:** A limited use of high-chroma white (#FFFFFF) for primary body text to ensure AA/AAA accessibility against dark backgrounds.

## Typography

This design system uses a triple-font approach to balance luxury with technical fitness data.

- **Headlines (Hanken Grotesk):** A sharp, contemporary grotesque that feels athletic and premium. Use uppercase for Section Headers to emphasize authority.
- **Body (Manrope):** Chosen for its exceptional readability and modern proportions. It keeps the long-form content feeling approachable and clean.
- **Labels (JetBrains Mono):** Used for technical data, trust badges, and small metadata. The monospaced nature reflects precision, tracking, and performance metrics.

**Scale:** Large display sizes should use tight letter spacing to feel "locked in," while small labels should use increased tracking for legibility against dark backgrounds.

## Layout & Spacing

The layout follows a **Fixed Grid** model for desktop to maintain a cinematic, controlled appearance. 

- **Desktop (1440px+):** 12-column grid with a 1280px max-width container. 64px outside margins to frame the content.
- **Tablet (768px - 1024px):** 8-column grid with 32px margins. 
- **Mobile (Up to 767px):** 4-column grid with 16px margins.

**Rhythm:** Use an 8px base unit. Sections should be separated by significant vertical gaps (120px+) to allow the eye to rest and emphasize the "premium" nature of the content. Product grids should utilize a 24px gutter to maintain clear separation.

## Elevation & Depth

Elevation is conveyed through **Tonal Layers** rather than heavy shadows. In a dark-themed luxury system, light is used to show height.

1. **Base (Level 0):** Absolute Black (#0A0A0A).
2. **Raised (Level 1):** Charcoal (#1A1A1A) for cards and navigation bars.
3. **Overlay (Level 2):** Soft Grey (#2D2D2D) for hover states and tooltips.

**Borders:** Use a 1px solid border of #2D2D2D for cards to define edges without adding visual clutter.
**Glow:** For the primary Gold buttons, use a subtle, diffused ambient shadow (0px 8px 24px) tinted with #D4AF37 at 15% opacity to simulate a soft radiance.

## Shapes

The shape language is **Soft** but disciplined. 

- **Buttons & Inputs:** Use a 4px (0.25rem) radius. This provides a modern touch without looking "bubbly" or overly casual.
- **Product Cards:** Use `rounded-lg` (8px) to create a clear container identity.
- **Icons:** Use linear, 2px stroke icons with sharp or slightly rounded terminals to match the typography. Avoid filled, heavy icons unless they are for primary navigation.

## Components

**Buttons:**
- **Primary:** Solid Gold background with Black text. Bold weight. Minimal 4px radius.
- **Secondary:** Transparent with a 1px Gold border and Gold text.

**Sticky Navigation Bar:**
- **Style:** Charcoal (#1A1A1A) background with 90% opacity and a `backdrop-filter: blur(10px)`.
- **Border:** 1px bottom-border of #2D2D2D.
- **Behavior:** Shrinks slightly on scroll to maximize viewport space.

**Product Cards:**
- **Style:** Charcoal background. Images should have a subtle "zoom" effect on hover.
- **Metadata:** Price in Gold, Title in White. Use JetBrains Mono for the price to emphasize the "data" aspect.

**Trust Badges (Trustpilot):**
- **Placement:** Positioned in the footer or directly below the Hero CTA.
- **Styling:** Use a "Monochrome-Gold" version of the Trustpilot star where possible, or keep it strictly white/grey to not distract from the primary brand gold.

**Input Fields:**
- Dark Charcoal background with a 1px border that turns Gold on focus. Label text stays in JetBrains Mono at 12px for a technical, clean look.