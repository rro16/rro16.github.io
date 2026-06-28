---
name: Aura & Earth
colors:
  surface: '#fdf8f7'
  surface-dim: '#ddd9d8'
  surface-bright: '#fdf8f7'
  surface-container-lowest: '#ffffff'
  surface-container-low: '#f7f3f1'
  surface-container: '#f1edec'
  surface-container-high: '#ebe7e6'
  surface-container-highest: '#e5e2e0'
  on-surface: '#1c1b1b'
  on-surface-variant: '#444749'
  inverse-surface: '#31302f'
  inverse-on-surface: '#f4f0ee'
  outline: '#747779'
  outline-variant: '#c4c7c8'
  surface-tint: '#5f5e5e'
  primary: '#5c5c5c'
  on-primary: '#ffffff'
  primary-container: '#757474'
  on-primary-container: '#fffcfb'
  inverse-primary: '#c8c6c6'
  secondary: '#5f5e5d'
  on-secondary: '#ffffff'
  secondary-container: '#e4e2e0'
  on-secondary-container: '#656463'
  tertiary: '#5d5c59'
  on-tertiary: '#ffffff'
  tertiary-container: '#767471'
  on-tertiary-container: '#fffbff'
  error: '#ba1a1a'
  on-error: '#ffffff'
  error-container: '#ffdad6'
  on-error-container: '#93000a'
  primary-fixed: '#e4e2e2'
  primary-fixed-dim: '#c8c6c6'
  on-primary-fixed: '#1b1c1c'
  on-primary-fixed-variant: '#474747'
  secondary-fixed: '#e4e2e0'
  secondary-fixed-dim: '#c8c6c5'
  on-secondary-fixed: '#1b1c1b'
  on-secondary-fixed-variant: '#474746'
  tertiary-fixed: '#e6e2de'
  tertiary-fixed-dim: '#c9c6c3'
  on-tertiary-fixed: '#1c1b1a'
  on-tertiary-fixed-variant: '#484644'
  background: '#fdf8f7'
  on-background: '#1c1b1b'
  surface-variant: '#e5e2e0'
typography:
  display-lg:
    fontFamily: Playfair Display
    fontSize: 48px
    fontWeight: '600'
    lineHeight: '1.1'
    letterSpacing: -0.02em
  display-lg-mobile:
    fontFamily: Playfair Display
    fontSize: 36px
    fontWeight: '600'
    lineHeight: '1.2'
    letterSpacing: -0.01em
  headline-md:
    fontFamily: Playfair Display
    fontSize: 32px
    fontWeight: '500'
    lineHeight: '1.3'
  headline-sm:
    fontFamily: Playfair Display
    fontSize: 24px
    fontWeight: '500'
    lineHeight: '1.4'
  body-lg:
    fontFamily: Montserrat
    fontSize: 18px
    fontWeight: '400'
    lineHeight: '1.6'
    letterSpacing: 0.01em
  body-md:
    fontFamily: Montserrat
    fontSize: 16px
    fontWeight: '400'
    lineHeight: '1.6'
  label-md:
    fontFamily: Montserrat
    fontSize: 14px
    fontWeight: '600'
    lineHeight: '1.2'
    letterSpacing: 0.05em
  label-sm:
    fontFamily: Montserrat
    fontSize: 12px
    fontWeight: '500'
    lineHeight: '1.2'
    letterSpacing: 0.03em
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
  margin-desktop: 64px
  margin-mobile: 20px
  stack-sm: 16px
  stack-md: 32px
  stack-lg: 80px
---

## Brand & Style

The design system is built for a premium home decor audience that values intentionality, craftsmanship, and a serene living environment. The brand personality is **sophisticated, tranquil, and curated.** 

The visual style follows a **High-End Minimalist** approach. It utilizes expansive whitespace to allow product imagery to breathe, mimicking the feeling of an airy, well-lit interior. The aesthetic balances the warmth of tactile home goods with the precision of modern editorial design. The emotional goal is to evoke a sense of "quiet luxury" and professional reliability.

## Colors

The palette has transitioned to a more monochromatic, industrial-leaning spectrum of sophisticated greys and deep obsidian tones, maintaining a high-end atmosphere while shifting toward a "gallery-concrete" aesthetic.

- **Primary (Muted Graphite):** Used for primary text, iconography, and high-impact UI elements to provide balanced contrast against neutral backgrounds.
- **Secondary (Stone Grey):** A neutral foundation for surface elements and layout containers.
- **Tertiary (Obsidian):** A deep, dark tone used for high-impact typography and structural grounding.
- **Neutral (Warm Slate):** The primary background color, providing a modern, cooling environment for content.

## Typography

This design system uses a classic pairing of a high-contrast serif and a geometric sans-serif to establish an editorial hierarchy.

- **Headlines:** Use **Playfair Display**. It provides the "high-fashion" and architectural feel necessary for luxury home decor. 
- **Body Text:** Use **Montserrat**. Its clean, open apertures ensure high legibility and a modern, professional tone. 
- **Labels:** Uppercase Montserrat is used for navigation and small headers to create a rhythmic, structured look that contrasts with the fluid serif headlines.

## Layout & Spacing

The layout philosophy is based on a **Fixed-Fluid Hybrid Grid**. Content is centered within a maximum width of 1280px to maintain readability on ultra-wide monitors.

- **Desktop:** A 12-column grid with generous 64px outer margins.
- **Mobile:** A 4-column grid with 20px outer margins.
- **Vertical Rhythm:** We use a "Double-Stack" approach for vertical spacing. Product groupings are separated by `stack-lg` (80px) to ensure the UI feels uncrowded and premium.

## Elevation & Depth

To maintain a sophisticated and light feel, the design system avoids heavy shadows and instead uses **Ambient Tonal Layers**.

1.  **Level 0 (Base):** The Warm Slate background (`#797776`).
2.  **Level 1 (Cards/Sheet):** Tonal variations of Stone Grey surfaces with an extremely soft, diffused shadow (Blur: 30px, Opacity: 4%, Color: Obsidian). This creates a "lifted" paper effect.
3.  **Level 2 (Modals/Overlays):** These use the same soft shadow but with a subtle 1px border in a lighter grey to define the edges against the background.

Glassmorphism is used sparingly for navigation bars (80% opacity with a 10px backdrop blur) to allow product colors to bleed through as the user scrolls.

## Shapes

The shape language is **Soft and Structural.** While sharp corners feel too aggressive and pill-shapes feel too "tech-oriented," the `Soft` setting (4px - 8px radius) provides a human touch while maintaining the structural integrity of professional interior design. 

Large-scale image containers should use `rounded-lg` (8px) to soften the photography, while small interactive elements like inputs use the base `rounded` (4px).

## Components

- **Buttons:** Primary buttons are solid Obsidian with light text, using `label-md` typography. Secondary buttons use a "Ghost" style with a 1px Obsidian border. Both feature a subtle 200ms transition on hover.
- **Inputs:** Fields are defined by a bottom-border only (Editorial Style) or a very light 1px border in a neutral grey. Focus states transition the border to Muted Graphite.
- **Cards:** Product cards are borderless. The "elevation" is created by tonal contrast of the card against the slate background. Images should have a slight zoom-in effect on hover.
- **Chips/Filters:** Used for material types (e.g., "Linen", "Oak"). These should be rectangular with the Soft corner radius, using a Stone-colored background and subtle Montserrat labels.
- **Lists:** Product lists should use generous 24px gutters to prevent a "cluttered" shop feel.
- **Additional Components:**
    - **Quick View:** A side-drawer (sheet) for rapid product detail viewing without leaving the gallery.
    - **Lookbook Slider:** A full-width component for high-resolution lifestyle imagery with overlaid serif text.