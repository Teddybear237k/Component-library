# Component library sheet

## Overview

I built a component library page that shows every component in every state. It includes:

- buttons in three variants: primary, secondary, and ghost
- three button sizes: small, medium, and large
- text input, textarea, select, checkbox, radio, and toggle switch
- badge and tooltip examples
- all states: default, hover, focus-visible, active, disabled, loading, and error

## Built with

- HTML
- CSS

## Ratios used

I kept the design grounded in a simple scale so it stayed consistent. The page uses a 1rem base, button heights from 2.4rem to 3.2rem, and padding steps of 0.25rem to 0.35rem. Most corners and cards use an 18px radius, inputs use 14px, and the responsive grid switches from a wide 8-column layout to a compact 2-column layout on mobile.

## What I learned

I learned how much detail is involved in a complete component library. I had built buttons before, but this project made me think through hover, focus, active, disabled, loading, and error states for every component.

I also learned more about accessibility and animation best practices:

- custom focus styling instead of just `outline`
- `prefers-reduced-motion` support
- using transform and opacity only for motion
- semantic HTML for form controls and button states

I rebuilt the page from scratch during the process to improve the layout and responsive behavior. The current version now handles mobile layout better and keeps the loading spinners and tooltips behaving correctly.

## Continued development

I want to keep improving the accessibility and mobile experience:

- refine WCAG contrast across all component states
- polish mobile spacing and label layout
- make tooltip interactions even clearer on touch and keyboard

## Useful resources

- https://developer.mozilla.org/en-US/docs/Web/Accessibility/Guides/Understanding_WCAG
- https://w3c.github.io/wcag/guidelines/22/
- https://css-tricks.com/almanac/rules/m/media/prefers-reduced-motion/
- https://www.joshwcomeau.com/animation/css-transitions/