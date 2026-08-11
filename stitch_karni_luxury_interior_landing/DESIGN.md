---
name: Aurelian Noir
colors:
  surface: '#121412'
  surface-dim: '#121412'
  surface-bright: '#383938'
  surface-container-lowest: '#0d0f0d'
  surface-container-low: '#1a1c1a'
  surface-container: '#1f201e'
  surface-container-high: '#292a29'
  surface-container-highest: '#343533'
  on-surface: '#e3e2e0'
  on-surface-variant: '#c4c7c7'
  inverse-surface: '#e3e2e0'
  inverse-on-surface: '#2f312f'
  outline: '#8e9192'
  outline-variant: '#444748'
  surface-tint: '#c8c6c5'
  primary: '#c8c6c5'
  on-primary: '#313030'
  primary-container: '#0f0f0f'
  on-primary-container: '#7d7b7b'
  inverse-primary: '#5f5e5e'
  secondary: '#e9c349'
  on-secondary: '#3c2f00'
  secondary-container: '#af8d11'
  on-secondary-container: '#342800'
  tertiary: '#d4c78f'
  on-tertiary: '#383006'
  tertiary-container: '#130f00'
  on-tertiary-container: '#877c4b'
  error: '#ffb4ab'
  on-error: '#690005'
  error-container: '#93000a'
  on-error-container: '#ffdad6'
  primary-fixed: '#e5e2e1'
  primary-fixed-dim: '#c8c6c5'
  on-primary-fixed: '#1c1b1b'
  on-primary-fixed-variant: '#474646'
  secondary-fixed: '#ffe088'
  secondary-fixed-dim: '#e9c349'
  on-secondary-fixed: '#241a00'
  on-secondary-fixed-variant: '#574500'
  tertiary-fixed: '#f1e3a9'
  tertiary-fixed-dim: '#d4c78f'
  on-tertiary-fixed: '#211b00'
  on-tertiary-fixed-variant: '#4f471b'
  background: '#121412'
  on-background: '#e3e2e0'
  surface-variant: '#343533'
typography:
  display-lg:
    fontFamily: Playfair Display
    fontSize: 64px
    fontWeight: '700'
    lineHeight: '1.1'
    letterSpacing: -0.02em
  display-lg-mobile:
    fontFamily: Playfair Display
    fontSize: 40px
    fontWeight: '700'
    lineHeight: '1.2'
    letterSpacing: -0.01em
  headline-lg:
    fontFamily: Playfair Display
    fontSize: 48px
    fontWeight: '600'
    lineHeight: '1.2'
  headline-md:
    fontFamily: Playfair Display
    fontSize: 32px
    fontWeight: '500'
    lineHeight: '1.3'
  body-lg:
    fontFamily: Inter
    fontSize: 18px
    fontWeight: '400'
    lineHeight: '1.6'
    letterSpacing: 0.01em
  body-md:
    fontFamily: Inter
    fontSize: 16px
    fontWeight: '400'
    lineHeight: '1.6'
  label-caps:
    fontFamily: Inter
    fontSize: 12px
    fontWeight: '600'
    lineHeight: '1'
    letterSpacing: 0.15em
spacing:
  unit: 8px
  container-max: 1440px
  gutter: 32px
  margin-desktop: 80px
  margin-mobile: 24px
  section-gap: 160px
---

## Brand & Style
This design system embodies an uncompromising vision of luxury, catering to a high-end clientele in the interior design and architecture space. The brand personality is authoritative, sophisticated, and quiet—relying on the power of negative space and premium materials rather than decorative excess. 

The aesthetic is a blend of **High-Contrast Minimalism** and **Modern Elegance**. It utilizes deep tonal depths to create an immersive environment where light and color are used surgically to guide the eye. The interface should feel like a high-end gallery: expensive, curated, and serene.

## Colors
The palette is rooted in a monochromatic dark base to emphasize depth and exclusivity.

- **Primary (#0F0F0F):** The "Deep Charcoal Black" serves as the foundational surface color, providing a void-like canvas that makes imagery and gold accents pop.
- **Secondary (#D4AF37):** "Royal Gold" is reserved for high-priority interactive elements, brand iconography, and structural accents. It represents the "active" state.
- **Tertiary (#F3E5AB):** "Soft Gold" is used for subtle highlights, hover states, and secondary information to provide a sophisticated shimmer without being garish.
- **Neutral (#FAF9F6):** "Off-White" is the primary typography color, ensuring high legibility while appearing softer and more organic than a pure digital white.

## Typography
The typography strategy creates a tension between the traditional authority of a serif and the modern efficiency of a sans-serif.

- **Headlines:** Playfair Display is used for all major headings. It should be typeset with tight letter-spacing for large displays to emphasize its elegant high-contrast strokes.
- **Body:** Inter provides a neutral, highly legible counterpoint. It should be given ample line height to ensure a breathable, luxury reading experience.
- **Labels:** Small labels and overlines should always be in Inter, uppercase, with generous letter spacing to evoke the feeling of a premium watch brand or luxury label.

## Layout & Spacing
The layout follows a **Fixed Grid** philosophy on desktop to maintain curated compositions, transitioning to a fluid model on smaller devices.

- **Whitespace:** Use aggressive vertical spacing (`section-gap`) between content blocks. The goal is to allow each piece of furniture or design project to stand alone without visual noise.
- **Grid:** A 12-column grid with wide gutters (32px) to allow for asymmetrical layouts that feel custom-designed rather than templated.
- **Margins:** Generous side margins on desktop (80px) create a "frame" effect for the content.

## Elevation & Depth
This design system avoids traditional drop shadows in favor of **Tonal Layering** and **Refined Inset Shadows**.

- **Surfaces:** Use subtle variations of Charcoal (e.g., adding 2-3% lightness) to differentiate cards from the background.
- **Shadows:** When depth is required, use "Refined Shadows"—highly diffused, low-opacity (#000000 at 40%) with a large blur radius to simulate soft ambient lighting in a dim room.
- **Outlines:** Use 1px solid borders in "Royal Gold" at 20% opacity for container definition to maintain a sharp, architectural feel.

## Shapes
The shape language is strictly **Sharp**. 0px border radii are used across all components including buttons, input fields, and cards. This reinforces an architectural, structured, and premium aesthetic that aligns with custom cabinetry and luxury interior framing.

## Components
- **Gold CTA Buttons:** Rectangular with 0px radius. Background color is Royal Gold (#D4AF37) with Off-White text. On hover, the background transitions to Soft Gold (#F3E5AB) with a subtle "inner glow" effect.
- **Service Cards:** Minimalist containers with a 1px border (#FAF9F6 at 10% opacity). Images within cards should have a subtle desaturation filter that returns to full color on hover.
- **Sticky Navigation:** A sleek, high-index bar with a background of Deep Charcoal at 90% opacity and a backdrop-blur (10px). Link items use `label-caps` typography.
- **Input Fields:** Bottom-border only (1px Off-White). Placeholder text in low-opacity Off-White. Focus state shifts the bottom border to Royal Gold.
- **Image Carousels:** Use thin, 2px wide progress bars in Royal Gold instead of traditional dots for navigation.