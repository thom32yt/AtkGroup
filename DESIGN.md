---
name: Infrastructure Core
colors:
  surface: '#f9f9ff'
  surface-dim: '#d3daea'
  surface-bright: '#f9f9ff'
  surface-container-lowest: '#ffffff'
  surface-container-low: '#f0f3ff'
  surface-container: '#e7eefe'
  surface-container-high: '#e2e8f8'
  surface-container-highest: '#dce2f3'
  on-surface: '#151c27'
  on-surface-variant: '#3f4944'
  inverse-surface: '#2a313d'
  inverse-on-surface: '#ebf1ff'
  outline: '#6f7973'
  outline-variant: '#bec9c2'
  surface-tint: '#1b6b51'
  primary: '#004532'
  on-primary: '#ffffff'
  primary-container: '#065f46'
  on-primary-container: '#8bd6b7'
  inverse-primary: '#8bd6b6'
  secondary: '#5c5f60'
  on-secondary: '#ffffff'
  secondary-container: '#e1e3e4'
  on-secondary-container: '#626566'
  tertiary: '#353c4c'
  on-tertiary: '#ffffff'
  tertiary-container: '#4c5364'
  on-tertiary-container: '#c0c7dc'
  error: '#ba1a1a'
  on-error: '#ffffff'
  error-container: '#ffdad6'
  on-error-container: '#93000a'
  primary-fixed: '#a6f2d1'
  primary-fixed-dim: '#8bd6b6'
  on-primary-fixed: '#002116'
  on-primary-fixed-variant: '#00513b'
  secondary-fixed: '#e1e3e4'
  secondary-fixed-dim: '#c5c7c8'
  on-secondary-fixed: '#191c1d'
  on-secondary-fixed-variant: '#454748'
  tertiary-fixed: '#dce2f7'
  tertiary-fixed-dim: '#c0c6db'
  on-tertiary-fixed: '#141b2b'
  on-tertiary-fixed-variant: '#404758'
  background: '#f9f9ff'
  on-background: '#151c27'
  surface-variant: '#dce2f3'
typography:
  display-lg:
    fontFamily: Montserrat
    fontSize: 48px
    fontWeight: '700'
    lineHeight: 56px
    letterSpacing: -0.02em
  display-lg-mobile:
    fontFamily: Montserrat
    fontSize: 32px
    fontWeight: '700'
    lineHeight: 40px
    letterSpacing: -0.01em
  headline-md:
    fontFamily: Montserrat
    fontSize: 24px
    fontWeight: '600'
    lineHeight: 32px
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
  label-sm:
    fontFamily: Inter
    fontSize: 12px
    fontWeight: '600'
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
  unit: 4px
  gutter: 24px
  margin-mobile: 16px
  margin-desktop: 64px
  max-width: 1280px
---

## Brand & Style

The visual identity of the design system is rooted in the precision of civil engineering and the permanence of construction. It targets institutional clients, government bodies, and private developers, requiring an aesthetic that balances technical authority with modern efficiency.

The design style follows a **Corporate / Modern** approach with a "Blueprint Minimalist" twist. It utilizes structured layouts, rhythmic vertical spacing, and a focus on clarity to evoke trust. The interface should feel intentional and engineered, avoiding unnecessary decoration in favor of functional elegance and a high-trust atmosphere.

## Colors

The palette is anchored by a deep Forest Green, representing growth, sustainability, and reliability in infrastructure. This is paired with a vast use of White to create a clean, blueprint-like canvas.

- **Primary (Forest Green):** Used for key actions, brand moments, and structural highlights.
- **Surface (White/Light Gray):** Provides the high-contrast background necessary for technical documents and data.
- **Text (Charcoal/Slate):** High-readability dark tones ensure professional contrast levels.
- **Accents (Light Gray):** Used for borders and subtle hair lines that mimic technical drawings.

## Typography

The typography system pairs two highly functional sans-serifs to distinguish between brand hierarchy and technical information.

- **Montserrat** is reserved for headlines. Its geometric construction echoes the precision of architectural planning.
- **Inter** handles all body copy and UI labels. It was chosen for its exceptional legibility in data-heavy environments and its neutral, systematic tone.
- **Hierarchy:** Use bold weights for headlines to convey strength and stability. Labels should often use uppercase with slight letter spacing to mimic the notations found on engineering blueprints.

## Layout & Spacing

The layout philosophy follows a **Fixed Grid** model for desktop to maintain a controlled, professional presentation, transitioning to a fluid model for mobile.

- **Grid:** A 12-column grid is used for desktop layouts, allowing for complex data arrangements (e.g., 3-column project specs or 2-column technical summaries).
- **Rhythm:** An 8px linear scale (built on a 4px base unit) dictates all padding and margins, ensuring a mathematical consistency throughout the UI.
- **Whitespace:** Generous top and bottom margins are used between sections to allow the content to "breathe," reflecting a high-end, organized corporate feel.

## Elevation & Depth

Depth in this design system is communicative rather than decorative. It uses **Low-Contrast Outlines** combined with **Ambient Shadows** to signify interactive layers.

- **Borders:** 1px borders in a light charcoal or gray are the primary method of defining container boundaries, reminiscent of technical drawing frames.
- **Shadows:** Use extremely soft, low-opacity shadows (e.g., `rgba(0,0,0,0.05)`) with a large blur radius. Shadows should only appear on floating elements like dropdowns or cards that require user attention.
- **Layering:** Backgrounds should remain mostly flat (`#FFFFFF`), with slight shifts to `#F9FAFB` to distinguish sidebar or footer areas.

## Shapes

The shape language is **Soft (0.25rem)**. This slight rounding takes the edge off the "industrial" nature of the industry while maintaining a professional, rigid structure. 

- **Standard Components:** Buttons and input fields use a 4px corner radius.
- **Large Containers:** Cards and modals may use up to 8px (`rounded-lg`) to provide a modern, approachable feel without appearing too "bubbly" or informal.

## Components

### Buttons
Primary buttons use the Forest Green background with White text. They are rectangular with a 4px radius. Secondary buttons should use a 1px Forest Green border with a transparent background.

### Input Fields
Inputs use a white background with a light gray border. Upon focus, the border transitions to Forest Green with a subtle 2px glow. Labels are always positioned above the input in a `label-sm` style.

### Cards
Cards are the primary container for project highlights. They feature a white background, a 1px light gray border, and no shadow by default. On hover, a subtle ambient shadow and a 1px Forest Green border indicate interactivity.

### Data Tables
Tables are essential for engineering specs. Use a "Zebra-stripe" layout with a very light gray background for alternating rows. Headers must be in `label-sm` uppercase with a Forest Green bottom border.

### Status Indicators
Use Primary Green for "Completed," Charcoal for "In Progress," and a muted Amber for "In Review." Avoid overly bright "traffic light" colors to maintain the sophisticated corporate palette.