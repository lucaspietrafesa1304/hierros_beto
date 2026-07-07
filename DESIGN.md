---
name: Industrial Integrity System
colors:
  surface: '#141316'
  surface-dim: '#141316'
  surface-bright: '#3a393c'
  surface-container-lowest: '#0e0e11'
  surface-container-low: '#1c1b1e'
  surface-container: '#201f22'
  surface-container-high: '#2b292c'
  surface-container-highest: '#353437'
  on-surface: '#e5e1e5'
  on-surface-variant: '#e2bfb2'
  inverse-surface: '#e5e1e5'
  inverse-on-surface: '#313033'
  outline: '#a98a7e'
  outline-variant: '#5a4138'
  surface-tint: '#ffb599'
  primary: '#ffb599'
  on-primary: '#5a1c00'
  primary-container: '#f66018'
  on-primary-container: '#4f1700'
  inverse-primary: '#a73a00'
  secondary: '#ffb3af'
  on-secondary: '#68000d'
  secondary-container: '#9b0019'
  on-secondary-container: '#ffa39e'
  tertiary: '#ffb95f'
  on-tertiary: '#472a00'
  tertiary-container: '#ca8100'
  on-tertiary-container: '#3e2400'
  error: '#ffb4ab'
  on-error: '#690005'
  error-container: '#93000a'
  on-error-container: '#ffdad6'
  primary-fixed: '#ffdbce'
  primary-fixed-dim: '#ffb599'
  on-primary-fixed: '#370e00'
  on-primary-fixed-variant: '#7f2b00'
  secondary-fixed: '#ffdad7'
  secondary-fixed-dim: '#ffb3af'
  on-secondary-fixed: '#410005'
  on-secondary-fixed-variant: '#930017'
  tertiary-fixed: '#ffddb8'
  tertiary-fixed-dim: '#ffb95f'
  on-tertiary-fixed: '#2a1700'
  on-tertiary-fixed-variant: '#653e00'
  background: '#141316'
  on-background: '#e5e1e5'
  surface-variant: '#353437'
  surface-charcoal: '#3A3A3A'
  surface-light-grey: '#F5F5F5'
  border-steel: '#4A4A4A'
  pure-black: '#000000'
typography:
  display-lg:
    fontFamily: Hanken Grotesk
    fontSize: 48px
    fontWeight: '800'
    lineHeight: 56px
    letterSpacing: -0.02em
  headline-lg:
    fontFamily: Hanken Grotesk
    fontSize: 32px
    fontWeight: '700'
    lineHeight: 40px
  headline-lg-mobile:
    fontFamily: Hanken Grotesk
    fontSize: 24px
    fontWeight: '700'
    lineHeight: 32px
  title-md:
    fontFamily: Hanken Grotesk
    fontSize: 20px
    fontWeight: '600'
    lineHeight: 28px
  body-lg:
    fontFamily: Inter
    fontSize: 18px
    fontWeight: '400'
    lineHeight: 28px
  body-md:
    fontFamily: Inter
    fontSize: 16px
    fontWeight: '400'
    lineHeight: 24px
  label-caps:
    fontFamily: JetBrains Mono
    fontSize: 12px
    fontWeight: '600'
    lineHeight: 16px
    letterSpacing: 0.05em
  technical-data:
    fontFamily: JetBrains Mono
    fontSize: 14px
    fontWeight: '500'
    lineHeight: 20px
rounded:
  sm: 0.125rem
  DEFAULT: 0.25rem
  md: 0.375rem
  lg: 0.5rem
  xl: 0.75rem
  full: 9999px
spacing:
  base: 8px
  gutter: 24px
  margin-mobile: 16px
  margin-desktop: 64px
  section-gap: 80px
---

## Brand & Style

The design system is engineered to project the 50-year legacy of a structural steel leader. The brand personality is **rugged, dependable, and precise**, evoking the physical weight of metallurgical products and the reliability of industrial infrastructure. The target audience includes architects, civil engineers, and construction foremen who value efficiency and technical clarity over decorative flair.

The UI adopts a **Modern Industrial** style, characterized by:
- **Clean Lines:** Grid-based layouts that mirror architectural blueprints.
- **Heavy-Duty Visuals:** Thick strokes and high-contrast surfaces that suggest structural strength.
- **Functional Utility:** High-density information displays paired with large, accessible touch targets for on-site use.
- **Sectioned Clarity:** Categorical organization inspired by physical product catalogs, ensuring ease of navigation through complex technical inventories.

## Colors

The palette is rooted in a **Dark Industrial** environment. The primary background uses `#1F1E21` (Charcoal) to reduce glare and emphasize content hierarchy. 

- **Primary Accent (#EA580C):** A vibrant industrial orange used for critical Calls to Action and primary interactive states. It signifies safety and visibility.
- **Secondary Accent (#A40B1E):** A deep oxide red, used for highlighting heritage elements or specific product categories, maintaining a link to the company's historical branding.
- **Tertiary Accent (#F59E0B):** A "Caution Yellow" used for alerts, secondary status indicators, or price highlights.
- **Neutrals:** Layers of charcoal and steel grey create depth without sacrificing the "heavy-duty" aesthetic. Light grey is reserved strictly for high-readability text or subtle background separation in light-mode cards.

## Typography

Typography is used as a structural element. We utilize **Hanken Grotesk** for headlines to provide a sharp, contemporary, and engineered feel. Its geometric precision communicates professionalism.

**Inter** is utilized for all body copy and descriptions, selected for its extreme legibility in technical contexts. For technical specifications, measurements, and SKU codes, **JetBrains Mono** is introduced to provide a "spec-sheet" aesthetic that distinguishes data from descriptive prose. 

All headings should favor high-weight (Bold/ExtraBold) to maintain the "heavy-duty" brand voice.

## Layout & Spacing

The layout follows a **Fixed-Fluid Hybrid** model. Content is organized on a 12-column grid for desktop with wide 24px gutters to allow for "breathing room" amidst heavy visual elements.

- **Desktop (1440px+):** Fixed container at 1280px.
- **Tablet (768px - 1024px):** Fluid 8-column grid with 20px gutters.
- **Mobile (<768px):** 4-column fluid grid.

The spacing rhythm is strictly based on an **8px linear scale**. Use larger gaps (`section-gap`) between product categories to mimic the distinct sections of a physical metallurgical catalog.

## Elevation & Depth

Hierarchy is established through **Tonal Layering** rather than traditional soft shadows. 

1. **Base:** Darkest tone (`#1F1E21`).
2. **Container Level 1:** (`#3A3A3A`) for primary cards and content blocks.
3. **Container Level 2:** Slightly lighter grey with a `1px` stroke in `#4A4A4A` to define edges.

Shadows, when used, are **Sharp and Directional** (e.g., `4px 4px 0px rgba(0,0,0,0.5)`), suggesting a physical object resting on a surface. Avoid soft, diffused blurs; instead, use high-contrast borders and tonal shifts to indicate elevation.

## Shapes

The shape language is **Angular and Rigid**. We use a `Soft (0.25rem)` corner radius for most UI components to ensure they feel finished but not "friendly" or "bubbly." 

- **Interactive Elements:** Standard buttons use the `0.25rem` radius.
- **Structural Elements:** Large product cards or site sections may use `0px` (sharp) corners to emphasize the "raw steel" metaphor.
- **Icons:** Use thick-stroke (2px+) geometric icons to match the weight of the typography.

## Components

### Buttons
- **Primary:** Background `#EA580C`, Text `#000000` (Bold), uppercase. Large padding (16px 32px) for high touchability.
- **Secondary:** Outline style with `#4A4A4A` border and white text.
- **Hover States:** Move from solid color to a slightly brighter tint with a rigid 2px shadow offset.

### Cards
- Cards must use `#3A3A3A` as a background with a `1px` border of `#4A4A4A`. 
- Headers inside cards should use a background tint or the `label-caps` typography to separate the title from technical specs.

### Input Fields
- Dark backgrounds with high-contrast white text. Focus state should use a 2px border of `#EA580C`.

### Technical Chips
- Used for steel grades or dimensions. Rectangular, `0px` radius, background `#4A4A4A`, using `technical-data` font.

### Progress & Status
- Use industrial metaphors (e.g., solid bars, thick dividers) rather than thin lines.