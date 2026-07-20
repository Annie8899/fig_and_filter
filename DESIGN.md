---
name: Fig & Filter
colors:
  surface: '#fff8f8'
  surface-dim: '#e1d8d9'
  surface-bright: '#fff8f8'
  surface-container-lowest: '#ffffff'
  surface-container-low: '#fbf1f2'
  surface-container: '#f5eced'
  surface-container-high: '#efe6e7'
  surface-container-highest: '#e9e0e1'
  on-surface: '#1e1b1c'
  on-surface-variant: '#4d444b'
  inverse-surface: '#342f30'
  inverse-on-surface: '#f8eeef'
  outline: '#7e747c'
  outline-variant: '#cfc3cc'
  surface-tint: '#755377'
  primary: '#331736'
  on-primary: '#ffffff'
  primary-container: '#4a2c4d'
  on-primary-container: '#ba94bb'
  inverse-primary: '#e3b9e3'
  secondary: '#7d5700'
  on-secondary: '#ffffff'
  secondary-container: '#ffc55f'
  on-secondary-container: '#755100'
  tertiary: '#1b2500'
  on-tertiary: '#ffffff'
  tertiary-container: '#303b0f'
  on-tertiary-container: '#98a66f'
  error: '#ba1a1a'
  on-error: '#ffffff'
  error-container: '#ffdad6'
  on-error-container: '#93000a'
  primary-fixed: '#ffd6fe'
  primary-fixed-dim: '#e3b9e3'
  on-primary-fixed: '#2c1030'
  on-primary-fixed-variant: '#5b3c5e'
  secondary-fixed: '#ffdeaa'
  secondary-fixed-dim: '#f5bd58'
  on-secondary-fixed: '#271900'
  on-secondary-fixed-variant: '#5f4100'
  tertiary-fixed: '#dbe9ac'
  tertiary-fixed-dim: '#bfcd92'
  on-tertiary-fixed: '#161f00'
  on-tertiary-fixed-variant: '#404b1e'
  background: '#fff8f8'
  on-background: '#1e1b1c'
  surface-variant: '#e9e0e1'
typography:
  display:
    fontFamily: Libre Caslon Text
    fontSize: 48px
    fontWeight: '700'
    lineHeight: '1.1'
    letterSpacing: -0.02em
  headline-lg:
    fontFamily: Libre Caslon Text
    fontSize: 32px
    fontWeight: '600'
    lineHeight: '1.2'
  headline-lg-mobile:
    fontFamily: Libre Caslon Text
    fontSize: 28px
    fontWeight: '600'
    lineHeight: '1.2'
  headline-md:
    fontFamily: Libre Caslon Text
    fontSize: 24px
    fontWeight: '600'
    lineHeight: '1.3'
  body-lg:
    fontFamily: Work Sans
    fontSize: 18px
    fontWeight: '400'
    lineHeight: '1.6'
  body-md:
    fontFamily: Work Sans
    fontSize: 16px
    fontWeight: '400'
    lineHeight: '1.6'
  label-caps:
    fontFamily: Work Sans
    fontSize: 12px
    fontWeight: '600'
    lineHeight: '1.2'
    letterSpacing: 0.1em
  price:
    fontFamily: Work Sans
    fontSize: 16px
    fontWeight: '600'
    lineHeight: '1.0'
rounded:
  sm: 0.125rem
  DEFAULT: 0.25rem
  md: 0.375rem
  lg: 0.5rem
  xl: 0.75rem
  full: 9999px
spacing:
  unit: 8px
  container-max: 1100px
  gutter: 24px
  margin-mobile: 20px
  section-gap: 80px
---

## Brand & Style

The design system for this neighborhood café balances the artisanal craft of roasting and baking with a warm, plainspoken, and slightly dry-humoured personality. The brand feels established yet approachable, catering to both the casual visitor and the professional office manager.

The visual style is **Minimalist with Tactile accents**. It leverages heavy white space and a limited, high-quality color palette to evoke the clarity of a well-poured filter coffee. While the layout is clean and systematic, the use of characterful serif typography and warm background tones prevents the interface from feeling clinical, instead creating a digital environment that feels as cozy as a sun-drenched courtyard.

Key principles:
- **Mobile-First Utility:** Information density is kept low on small screens to ensure the address and hours are instantly legible.
- **Editorial Polish:** High-quality photography of coffee and shop life is used to ground the digital experience in the physical space.
- **Understated Humor:** UI copy and micro-interactions should reflect the dry-humoured voice, avoiding "corporate-speak" in favor of directness.

## Colors

The palette is inspired by the organic tones of the café's namesake and the roasting process. 

- **Deep Fig Purple (Primary):** Used for navigation, headings, and primary buttons. It provides a sophisticated, grounded alternative to black.
- **Warm Amber (Secondary/Accent):** Reserved exclusively for accents, dietary markers (V, VG, GF), and subtle highlights. It must never be used for body text or large blocks of color to maintain legibility and sophistication.
- **Warm Off-White (Background):** A soft, creamy base that reduces eye strain and feels more inviting than pure white.
- **Near-Black (Text):** Used for body copy to ensure high contrast and accessibility against the off-white background.

## Typography

This design system uses a pairing of a traditional serif and a versatile sans-serif to reflect the "Fig & Filter" name—one part character, one part precision.

- **Headings:** `Libre Caslon Text` provides an authoritative yet literary feel, perfect for a café that roasts its own beans. It carries the "character" requested in the brief.
- **Body & Labels:** `Work Sans` is used for its neutral and grounded qualities. It remains highly legible at small sizes, making it ideal for menu prices and dense catering information.

**Styling Note:** Use `label-caps` for section headers like "OPENING HOURS" or "DIETARY MARKERS" to create a clear visual hierarchy without needing large font sizes.

## Layout & Spacing

The layout philosophy is **Mobile-First and Single-Column Focused**, ensuring that users on the go can access information with one thumb.

- **Grid:** A 12-column fluid grid is used for desktop, but most content should be constrained to a narrow central column (approx. 700px) to maintain readability.
- **Mobile:** All content stacks into a single column. Vertical rhythm is driven by 8px increments.
- **Desktop:** The Menu and Catering packages may reflow into two or three columns respectively, but only when horizontal space allows for generous gutters.
- **Visual Hygiene:** Use large section gaps (80px+) to separate different types of content (e.g., the founding story vs. the founder profiles), allowing the "warm off-white" background to act as a palette cleanser.

## Elevation & Depth

To maintain the "plainspoken" and artisanal aesthetic, this design system avoids complex shadows or neomorphism. 

- **Flat Tonal Layers:** Hierarchy is created through color blocking rather than elevation. For example, a card might use a slightly darker version of the background or a subtle 1px border in the primary color.
- **Low-Contrast Outlines:** Use soft, 1px borders (#4A2C4D at 15% opacity) for menu item separation and card containers.
- **Photography as Depth:** Background images (like the hero espresso pour) provide the only significant sense of three-dimensional depth in the system.

## Shapes

The shape language is **Soft (Level 1)**. 

While the brand is warm, the café's process is precise. Sharp corners are avoided to remain approachable, but high roundedness (pills) would feel too "tech-startup" or "juvenile" for this artisanal business. 

- **Buttons & Inputs:** Use a 0.25rem (4px) radius.
- **Images:** Should be kept with sharp or very subtly rounded corners to maintain an editorial, "framed photo" feel.
- **Cards:** For catering packages or menu sections, use 0.5rem (8px) for a gentle container effect.

## Components

### Buttons
- **Primary:** Solid Deep Fig Purple (#4A2C4D) with Off-White text. Rectangular with subtle rounding. This is used for the "exactly one primary CTA" per page.
- **Secondary/Text Link:** Simple underlined text in Deep Fig Purple. No background or border. Used for the "visually plain" secondary links.

### Menu Items
- Displayed in a list format with the item name in `body-lg` (bold), the price in `price` style, and a short description in `body-md`. 
- **Dietary Markers:** Small, Warm Amber (#D9A441) text tags (V, VG, GF) placed next to the price.

### Catering Cards
- Defined by a 1px low-contrast border. 
- Package title in `headline-md`, price clearly emphasized.
- Features listed with simple bullet points.

### Navigation
- **Global Header:** Centered logo/name with a simple horizontal list on desktop and a clean "Menu" trigger on mobile.
- **Global Footer:** Background in a very light tint of the primary color or the standard background. Information is stacked vertically on mobile: Name > Hours > Address > Email > Catering Link.

### Input Fields (Catering Enquiry)
- Clean, 1px border in Deep Fig Purple.
- Labels in `label-caps` placed above the field.