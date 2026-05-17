---
name: Monolith Editorial
colors:
  surface: '#f9f9f9'
  surface-dim: '#dadada'
  surface-bright: '#f9f9f9'
  surface-container-lowest: '#ffffff'
  surface-container-low: '#f3f3f4'
  surface-container: '#eeeeee'
  surface-container-high: '#e8e8e8'
  surface-container-highest: '#e2e2e2'
  on-surface: '#1a1c1c'
  on-surface-variant: '#4c4546'
  inverse-surface: '#2f3131'
  inverse-on-surface: '#f0f1f1'
  outline: '#7e7576'
  outline-variant: '#cfc4c5'
  surface-tint: '#5e5e5e'
  primary: '#000000'
  on-primary: '#ffffff'
  primary-container: '#1b1b1b'
  on-primary-container: '#848484'
  inverse-primary: '#c6c6c6'
  secondary: '#5d5e66'
  on-secondary: '#ffffff'
  secondary-container: '#e3e1ec'
  on-secondary-container: '#63646c'
  tertiary: '#000000'
  on-tertiary: '#ffffff'
  tertiary-container: '#1a1c1d'
  on-tertiary-container: '#838485'
  error: '#ba1a1a'
  on-error: '#ffffff'
  error-container: '#ffdad6'
  on-error-container: '#93000a'
  primary-fixed: '#e2e2e2'
  primary-fixed-dim: '#c6c6c6'
  on-primary-fixed: '#1b1b1b'
  on-primary-fixed-variant: '#474747'
  secondary-fixed: '#e3e1ec'
  secondary-fixed-dim: '#c6c5cf'
  on-secondary-fixed: '#1a1b22'
  on-secondary-fixed-variant: '#46464e'
  tertiary-fixed: '#e2e2e3'
  tertiary-fixed-dim: '#c6c6c7'
  on-tertiary-fixed: '#1a1c1d'
  on-tertiary-fixed-variant: '#454748'
  background: '#f9f9f9'
  on-background: '#1a1c1c'
  surface-variant: '#e2e2e2'
typography:
  display-lg:
    fontFamily: Inter
    fontSize: 72px
    fontWeight: '700'
    lineHeight: '1.1'
    letterSpacing: -0.04em
  headline-lg:
    fontFamily: Inter
    fontSize: 40px
    fontWeight: '600'
    lineHeight: '1.2'
    letterSpacing: -0.02em
  headline-lg-mobile:
    fontFamily: Inter
    fontSize: 32px
    fontWeight: '600'
    lineHeight: '1.2'
    letterSpacing: -0.02em
  headline-md:
    fontFamily: Inter
    fontSize: 24px
    fontWeight: '500'
    lineHeight: '1.3'
    letterSpacing: -0.01em
  body-lg:
    fontFamily: Inter
    fontSize: 18px
    fontWeight: '400'
    lineHeight: '1.6'
    letterSpacing: '0'
  body-md:
    fontFamily: Inter
    fontSize: 16px
    fontWeight: '400'
    lineHeight: '1.6'
    letterSpacing: '0'
  label-md:
    fontFamily: Inter
    fontSize: 12px
    fontWeight: '600'
    lineHeight: '1'
    letterSpacing: 0.1em
  label-sm:
    fontFamily: Inter
    fontSize: 11px
    fontWeight: '400'
    lineHeight: '1'
    letterSpacing: 0.05em
rounded:
  sm: 0.125rem
  DEFAULT: 0.25rem
  md: 0.375rem
  lg: 0.5rem
  xl: 0.75rem
  full: 9999px
spacing:
  base: 8px
  container-max: 1280px
  gutter: 32px
  margin-desktop: 64px
  margin-tablet: 32px
  margin-mobile: 20px
  section-gap: 128px
---

## Brand & Style

This design system is built for high-end creative portfolios, prioritizing the designer's work through an **Editorial Minimalist** lens. The aesthetic is defined by stark contrasts, massive whitespace, and a rhythmic use of typography that mirrors a physical art monograph. 

The target audience consists of design directors, recruiters, and luxury brand clients who value precision and clarity. The emotional response should be one of "quiet confidence"—a professional, sophisticated environment where the interface recedes to allow the portfolio imagery to command full attention. The style avoids trendy flourishes in favor of sharp lines, hairline borders, and a strictly disciplined monochrome palette.

## Colors

The palette is intentionally restricted to create a high-contrast, museum-gallery atmosphere.

- **Primary (#000000):** Used for all core typography, primary actions, and structural hairlines. It represents the "ink" of the digital page.
- **Secondary (#71717A):** A muted slate grey used for secondary metadata, captions, and deactivated states.
- **Tertiary (#F4F4F5):** A soft, cool grey used for subtle section shifts, hover states, and container backgrounds where pure white might cause eye strain.
- **Neutral (#FFFFFF):** The canvas. Used for the primary background to maximize the perceived "breathing room" of the layout.

## Typography

The design system utilizes **Inter** exclusively to maintain a utilitarian, modern-system feel. The hierarchy relies on extreme weight variance and tight letter-spacing for large displays.

- **Display & Headlines:** Should use bold or semi-bold weights with negative letter-spacing to create a "locked-in" editorial look.
- **Body Text:** Optimized for readability with a generous 1.6 line height.
- **Labels:** Utilizes uppercase styling and increased letter-spacing to differentiate metadata from narrative text.
- **Scale:** On mobile devices, display type should scale down aggressively to prevent awkward word breaks, while body text remains constant for accessibility.

## Layout & Spacing

The layout follows a **Fixed Grid** philosophy for desktop to maintain the integrity of the editorial composition, transitioning to a fluid model for mobile.

- **Grid:** A 12-column grid with wide 32px gutters. Content should often be intentionally offset (e.g., spanning columns 3 through 10) to create asymmetrical, sophisticated compositions.
- **Margins:** Large outer margins (64px+) act as a frame for the work.
- **Rhythm:** A base-8 unit is used for all internal component spacing. Section gaps are intentionally large (128px+) to force the user to focus on one project or thought at a time.

## Elevation & Depth

This design system rejects traditional shadows in favor of **Tonal Layering** and **Hairline Outlines**.

- **Surfaces:** Depth is communicated by placing content on `tertiary` (#F4F4F5) surfaces against the `neutral` (#FFFFFF) base.
- **Borders:** Use 1px solid lines in `primary` (#000000) for high-contrast separation or 1px solid lines in `tertiary` for subtle containment.
- **Interaction:** Elevated states are signaled by color inversion (shifting from a white background with black text to a black background with white text) rather than physical lifting or shadows.

## Shapes

The shape language is **Soft** but disciplined.

- **Core Elements:** A 4px (0.25rem) radius is applied to buttons, input fields, and small UI elements to prevent the design from feeling too "sharp" or aggressive.
- **Imagery:** Portfolio images and large cards should retain sharp 0px corners to maintain a professional, architectural aesthetic.
- **Large Containers:** Any `rounded-lg` elements should use 8px, maintaining a subtle and restrained curve that does not lean into "bubbly" territory.

## Components

### Buttons
Primary buttons are solid black rectangles with white text and a subtle 4px corner radius. Secondary buttons use a 1px black outline. Hover states should trigger a full color inversion.

### Cards
Cards for portfolio projects should have no background or shadows. They consist of a full-bleed image followed by a headline and category label. Use 1px `tertiary` dividers to separate cards in a list view.

### Input Fields
Inputs are defined by a 1px bottom border only (text-field style) or a very light gray 4px-radius box. The focus state should transition the bottom border to 2px black.

### Chips & Tags
Tags are used for software or skills. They should be styled as "ghost" tags: `label-sm` typography inside a 1px light-gray border with 4px radius, no background fill.

### Navigation
The navigation should be sparse. Use `label-md` for links with a persistent underline animation on hover. The "Active" state is indicated by a solid 1px underline.

### Lists
Project lists or experience sections should use generous vertical padding (32px+) and be separated by horizontal hairlines that span the full width of the container.