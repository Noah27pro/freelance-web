---
name: High-Contrast Minimalist
colors:
  surface: '#f9f9f9'
  surface-dim: '#dadada'
  surface-bright: '#f9f9f9'
  surface-container-lowest: '#ffffff'
  surface-container-low: '#f3f3f3'
  surface-container: '#eeeeee'
  surface-container-high: '#e8e8e8'
  surface-container-highest: '#e2e2e2'
  on-surface: '#1a1c1c'
  on-surface-variant: '#424656'
  inverse-surface: '#2f3131'
  inverse-on-surface: '#f1f1f1'
  outline: '#727687'
  outline-variant: '#c2c6d8'
  surface-tint: '#0054d6'
  primary: '#0050cb'
  on-primary: '#ffffff'
  primary-container: '#0066ff'
  on-primary-container: '#f8f7ff'
  inverse-primary: '#b3c5ff'
  secondary: '#5f5e5e'
  on-secondary: '#ffffff'
  secondary-container: '#e2dfde'
  on-secondary-container: '#636262'
  tertiary: '#a33200'
  on-tertiary: '#ffffff'
  tertiary-container: '#cc4204'
  on-tertiary-container: '#fff6f4'
  error: '#ba1a1a'
  on-error: '#ffffff'
  error-container: '#ffdad6'
  on-error-container: '#93000a'
  primary-fixed: '#dae1ff'
  primary-fixed-dim: '#b3c5ff'
  on-primary-fixed: '#001849'
  on-primary-fixed-variant: '#003fa4'
  secondary-fixed: '#e5e2e1'
  secondary-fixed-dim: '#c8c6c5'
  on-secondary-fixed: '#1c1b1b'
  on-secondary-fixed-variant: '#474746'
  tertiary-fixed: '#ffdbd0'
  tertiary-fixed-dim: '#ffb59d'
  on-tertiary-fixed: '#390c00'
  on-tertiary-fixed-variant: '#832600'
  background: '#f9f9f9'
  on-background: '#1a1c1c'
  surface-variant: '#e2e2e2'
typography:
  display-lg:
    fontFamily: Inter
    fontSize: 72px
    fontWeight: '800'
    lineHeight: '1.1'
    letterSpacing: -0.02em
  display-lg-mobile:
    fontFamily: Inter
    fontSize: 40px
    fontWeight: '800'
    lineHeight: '1.2'
    letterSpacing: -0.01em
  headline-md:
    fontFamily: Inter
    fontSize: 32px
    fontWeight: '700'
    lineHeight: '1.3'
    letterSpacing: -0.01em
  headline-sm:
    fontFamily: Inter
    fontSize: 24px
    fontWeight: '700'
    lineHeight: '1.4'
  body-lg:
    fontFamily: Inter
    fontSize: 20px
    fontWeight: '400'
    lineHeight: '1.6'
  body-md:
    fontFamily: Inter
    fontSize: 16px
    fontWeight: '400'
    lineHeight: '1.6'
  label-caps:
    fontFamily: Inter
    fontSize: 14px
    fontWeight: '600'
    lineHeight: '1.0'
    letterSpacing: 0.1em
rounded:
  sm: 0.125rem
  DEFAULT: 0.25rem
  md: 0.375rem
  lg: 0.5rem
  xl: 0.75rem
  full: 9999px
spacing:
  container-max: 1280px
  gutter: 24px
  margin-mobile: 20px
  margin-desktop: 64px
  stack-sm: 8px
  stack-md: 24px
  stack-lg: 80px
  stack-xl: 160px
---

## Brand & Style
This design system centers on a professional, direct, and result-oriented aesthetic tailored for freelance web design services. The style is a blend of **Minimalism** and **High-Contrast Modern**, utilizing heavy negative space to force focus onto key messaging and conversion points.

The emotional response is intended to be one of clarity and confidence. By stripping away non-essential decorative elements, the design signals a commitment to functional excellence and precision. Subtle, smooth scroll-triggered animations (fade-ins and slide-ups) provide a sense of technical polish without distracting from the content.

## Colors
The palette is built on a foundation of high-contrast neutrals to maintain a professional tone, punctuated by a singular, high-energy accent to drive action.

- **Primary (#0066FF):** An electric blue reserved exclusively for call-to-action elements, links, and critical interactive states. 
- **Secondary (#1A1A1A):** A deep charcoal used for primary headings and "dark mode" section backgrounds to create visual weight.
- **Neutral (#F5F5F5):** An off-white used for subtle section differentiation and card backgrounds to prevent visual fatigue.
- **Surface:** Pure white (#FFFFFF) is the default background to maximize the "breathability" of the layout.

## Typography
The design system utilizes **Inter** across all levels to maintain a systematic, utilitarian feel. The hierarchy is defined by extreme scale contrasts.

- **Headings:** Utilize "display-lg" for hero sections with tight tracking and heavy weights. Ensure generous whitespace surrounds all headers.
- **Body:** Set with generous line-height (1.6) to ensure long-form legibility.
- **Labels:** Use uppercase tracking (0.1em) for small eyebrows or category tags to create a sophisticated, editorial look.
- **Mobile scaling:** Headlines significantly reduce in size on mobile to prevent awkward line breaks while maintaining heavy weights for impact.

## Layout & Spacing
The layout follows a **fluid grid** model with significant vertical "breathing room" (stack-xl) between major sections to emphasize the minimalist philosophy.

- **Desktop:** A 12-column grid with wide 64px margins. Content is often centered or offset to create dynamic asymmetrical compositions.
- **Mobile:** A single-column flow with 20px margins. Touch targets (buttons, inputs) must maintain a minimum height of 48px for accessibility.
- **Rhythm:** Use `stack-lg` for spacing between related components and `stack-xl` for spacing between distinct landing page sections (e.g., Hero to Features).

## Elevation & Depth
This design system avoids heavy shadows in favor of **low-contrast outlines** and **tonal layering**.

- **Cards:** Use a 1px solid border (#E5E5E5) or a very subtle, highly diffused shadow (0px 4px 20px rgba(0,0,0,0.04)) on white backgrounds.
- **Layering:** Depth is primarily communicated through color blocking (e.g., a #F5F5F5 section sitting behind a #FFFFFF card).
- **Interactive Depth:** On hover, elements may slightly lift (move -4px Y-axis) with a subtle increase in shadow spread to indicate interactivity.

## Shapes
The shape language is **Soft (0.25rem)**, leaning towards a precise and architectural feel. 

- **Standard Elements:** Buttons and input fields use a 4px corner radius to maintain a clean, professional edge.
- **Large Elements:** Cards and containers use `rounded-lg` (8px) to provide a gentle hint of approachability without feeling "bubbly."
- **Exceptions:** Use 0px (Sharp) for full-width section dividers or background decorative blocks to emphasize the grid.

## Components
Consistent component styling ensures the brand's direct and result-oriented tone is felt in every interaction.

- **Primary Button:** Solid #0066FF background with white text. High-contrast, no gradient. Padding: 16px 32px.
- **Secondary Button:** Outline style with a 1px #1A1A1A border and charcoal text. 
- **Input Fields:** Minimalist design with only a bottom border (2px) that transitions to Electric Blue on focus, or a light-gray 4-sided stroke.
- **Service Cards:** Clean containers with `body-md` text and `headline-sm` titles. Avoid icons unless they are monochromatic and minimal (2px stroke width).
- **Chips/Badges:** Small, #F5F5F5 background with `label-caps` typography for tag-based information.
- **Lists:** Use custom bullet points (small electric blue squares) rather than standard dots to reinforce the geometric theme.