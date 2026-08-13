---
name: Luz Dental Boutique
colors:
  surface: '#fff8f4'
  surface-dim: '#e1d8d2'
  surface-bright: '#fff8f4'
  surface-container-lowest: '#ffffff'
  surface-container-low: '#fbf2eb'
  surface-container: '#f5ece5'
  surface-container-high: '#f0e7df'
  surface-container-highest: '#eae1da'
  on-surface: '#1f1b17'
  on-surface-variant: '#534346'
  inverse-surface: '#34302b'
  inverse-on-surface: '#f8efe8'
  outline: '#867276'
  outline-variant: '#d8c1c5'
  surface-tint: '#93455b'
  primary: '#42041c'
  on-primary: '#ffffff'
  primary-container: '#5e1b31'
  on-primary-container: '#dc8198'
  inverse-primary: '#ffb1c3'
  secondary: '#775a19'
  on-secondary: '#ffffff'
  secondary-container: '#fed488'
  on-secondary-container: '#785a1a'
  tertiary: '#201e19'
  on-tertiary: '#ffffff'
  tertiary-container: '#36332d'
  on-tertiary-container: '#a09b93'
  error: '#ba1a1a'
  on-error: '#ffffff'
  error-container: '#ffdad6'
  on-error-container: '#93000a'
  primary-fixed: '#ffd9e0'
  primary-fixed-dim: '#ffb1c3'
  on-primary-fixed: '#3e0219'
  on-primary-fixed-variant: '#762e44'
  secondary-fixed: '#ffdea5'
  secondary-fixed-dim: '#e9c176'
  on-secondary-fixed: '#261900'
  on-secondary-fixed-variant: '#5d4201'
  tertiary-fixed: '#e7e2d9'
  tertiary-fixed-dim: '#cbc6bd'
  on-tertiary-fixed: '#1d1b16'
  on-tertiary-fixed-variant: '#494640'
  background: '#fff8f4'
  on-background: '#1f1b17'
  surface-variant: '#eae1da'
typography:
  display-lg:
    fontFamily: Playfair Display
    fontSize: 48px
    fontWeight: '600'
    lineHeight: 56px
    letterSpacing: -0.02em
  headline-lg:
    fontFamily: Playfair Display
    fontSize: 32px
    fontWeight: '500'
    lineHeight: 40px
  headline-lg-mobile:
    fontFamily: Playfair Display
    fontSize: 28px
    fontWeight: '500'
    lineHeight: 36px
  subheading-sm:
    fontFamily: Hanken Grotesk
    fontSize: 14px
    fontWeight: '600'
    lineHeight: 20px
    letterSpacing: 0.1em
  body-md:
    fontFamily: Hanken Grotesk
    fontSize: 16px
    fontWeight: '400'
    lineHeight: 24px
  label-caps:
    fontFamily: Hanken Grotesk
    fontSize: 12px
    fontWeight: '700'
    lineHeight: 16px
    letterSpacing: 0.15em
rounded:
  sm: 0.25rem
  DEFAULT: 0.5rem
  md: 0.75rem
  lg: 1rem
  xl: 1.5rem
  full: 9999px
spacing:
  unit: 8px
  container-max: 1200px
  gutter: 24px
  margin-mobile: 20px
  section-padding: 80px
---

## Brand & Style

The brand identity for the design system is rooted in the "Boutique Dental" concept—moving away from the clinical, sterile atmosphere of traditional dentistry toward a warm, high-end hospitality experience. The personality is elegant, feminine, and restorative.

The design style is a blend of **Modern Minimalism** and **Tactile Luxury**. It prioritizes generous whitespace and a sophisticated editorial layout. Key visual signatures include marble-textured backgrounds, fine-line iconography in metallic tones, and a color palette that mimics a high-end wellness spa. The emotional goal is to reduce patient anxiety through visual softness and a sense of premium care.

## Colors

The palette is inspired by the physical clinic environment:
- **Primary (Deep Burgundy):** Derived from the dental upholstery. Used for high-priority CTAs and active states to provide a grounding, professional contrast.
- **Secondary (Gold/Taupe):** Sourced from the logo. Used for iconography, decorative borders, and subtle accents.
- **Tertiary (Marble/Beige):** The primary surface color. It should feel warmer than pure white to evoke comfort.
- **Neutral (Warm Charcoal):** Used for body text and primary labels to ensure readability without the harshness of pure black.
- **Honey Wood:** Used sparingly for divider lines or progress indicators to introduce a natural, organic feel.

Marble textures should be applied as low-opacity overlays (5-10%) on tertiary surfaces to add depth without cluttering the UI.

## Typography

The typographic hierarchy relies on the contrast between the authoritative, elegant **Playfair Display** and the clean, functional **Hanken Grotesk**.

- **Headlines:** Use Playfair Display for all main titles. For a more premium look, use italic styles for specific emphasis words within a headline.
- **Subtitles & Labels:** These must use **Small Caps** (captured in the `label-caps` and `subheading-sm` tokens via uppercase and letter spacing). This adds an editorial, high-fashion feel to the interface.
- **Body:** Hanken Grotesk provides a modern, legible experience for clinical descriptions and service details. Keep line lengths between 60-70 characters for optimal reading comfort.

## Layout & Spacing

The design system utilizes a **Fixed Grid** model for desktop to maintain the boutique "framed" aesthetic, transitioning to a fluid model for mobile.

- **Grid:** A 12-column grid for desktop with wide 24px gutters. Use asymmetric layouts (e.g., 5-column text next to 7-column imagery) to mimic high-end magazine layouts.
- **Rhythm:** An 8px base unit governs all spacing. Section vertical padding should be generous (80px+) to allow the brand "to breathe."
- **Mobile:** Margins scale down to 20px. Multi-column service grids collapse to a single column, but maintain high-contrast serif headings to preserve the premium feel.

## Elevation & Depth

To align with the "Minimalist/Premium" style, this design system avoids heavy shadows in favor of **Tonal Layers** and **Subtle Ambient Depth**.

1.  **Base Layer:** Marble/Beige background (#F5EFE6).
2.  **Surface Layer:** Pure white cards with a very soft, diffused shadow (0px 4px 20px rgba(74, 69, 64, 0.05)).
3.  **Accents:** Use Gold/Taupe (#C5A059) for fine 1px borders on cards or inputs to define shape without adding visual weight.
4.  **Glassmorphism:** Navigation bars should use a backdrop-blur (12px) with a semi-transparent beige tint to maintain context of the content behind them.

## Shapes

The shape language is "Softly Geometric." Use **Rounded (0.5rem)** as the standard for all interactive elements like buttons and input fields.

- **Cards:** Use `rounded-xl` (1.5rem) to evoke a friendly, welcoming atmosphere.
- **Decorative Elements:** Circular crops for doctor portraits or treatment results are preferred over squares to maintain the "feminine" and "soft" brand pillars.
- **Iconography:** Use "Fine Line" icons with a 1px to 1.5px stroke weight. Ensure all icon terminals are rounded.

## Components

- **Buttons:** 
    - *Primary:* Deep Burgundy background, white text, 0.5rem radius. High-impact for "Book Appointment."
    - *Secondary:* Transparent with a Gold 1px border and Gold text.
- **Input Fields:** Use "Floating Label" style. The border should be a light Taupe, turning Burgundy on focus. Use Hanken Grotesk for input text.
- **Chips/Badges:** Small Caps labels inside light Gold/Beige pills for service categories (e.g., ORTHODONTICS).
- **Cards:** Soft-edged with 1.5rem radius. Use marble textures as a background for "Service Highlights" cards to differentiate them from standard informational cards.
- **Fine Line Dividers:** Use 1px lines in Gold (#C5A059) at 30% opacity to separate sections without breaking the visual flow.
- **Specialty Component - The Booking Bar:** A sticky bottom or top bar on mobile that remains fixed, using the Deep Burgundy color for the primary CTA to ensure constant access to conversion.