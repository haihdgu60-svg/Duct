# Design System Strategy: The Atmospheric Purist

## 1. Overview & Creative North Star
This design system is built upon the "Atmospheric Purist" philosophy. In an industry often associated with dust, debris, and neglect, this system positions the business as the ultimate curator of air quality and hygiene. We are moving away from the "blue-collar utility" aesthetic and toward a "High-End Wellness" experience.

**The Creative North Star:** *Clarity through Airflow.* 
The layout must feel as breathable as the air the client provides. This is achieved through aggressive white space, high-contrast editorial typography, and a "liquid" layout logic where elements feel like they are floating in a pressurized, clean environment. We break the rigid grid by using intentional asymmetry—letting imagery bleed off-canvas and using overlapping typography to create a sense of depth and motion.

## 2. Color & Visual Texture
The palette is a sophisticated study in whites and blues, designed to evoke the feeling of a sterile yet welcoming laboratory.

*   **Surface Hierarchy & Nesting:** We do not use flat backgrounds. Depth is built by nesting `surface-container` tokens. A typical page starts with `surface` (#f7f9fb), transitions into a `surface-container-low` (#f2f4f6) section for secondary content, and hosts "floating" cards using `surface-container-lowest` (#ffffff). This creates a natural, tactile lift.
*   **The "No-Line" Rule:** Borders are a sign of structural weakness. This design system prohibits 1px solid borders for sectioning or card definition. Boundaries must be defined solely through background color shifts. If a section needs to end, the background color must transition from `surface` to `surface-container-high`.
*   **The "Glass & Gradient" Rule:** To avoid a "standard" look, floating navigation and modal elements must use Glassmorphism. Apply `surface-container-lowest` at 80% opacity with a heavy backdrop-blur (20px-30px). 
*   **Signature Textures:** Use a subtle linear gradient for primary CTAs, transitioning from `primary` (#004cb5) to `primary_container` (#0062e6) at a 135-degree angle. This provides a "shimmer" of cleanliness that a flat hex code cannot replicate.

## 3. Typography: The Editorial Voice
We use a high-contrast pairing to balance authority with modern approachability.

*   **The Hero (Manrope):** All `display` and `headline` roles utilize Manrope. Its geometric yet warm curves suggest modern technology and precision. Use `display-lg` (3.5rem) for hero statements to demand attention, setting them with tight letter-spacing (-0.02em) for a premium editorial feel.
*   **The Expert (Inter):** All `title`, `body`, and `label` roles utilize Inter. Inter provides a neutral, highly readable "technical" feel. It is the voice of the technician—precise, clear, and trustworthy.
*   **Visual Hierarchy:** Leverage the scale by skipping steps. Pair a `display-md` headline directly with a `body-md` description. This dramatic size difference is a hallmark of high-end digital design, moving away from the "staircase" hierarchy of generic templates.

## 4. Elevation & Depth
In this design system, shadows are treated as ambient light occlusion, not structural drops.

*   **The Layering Principle:** Stacking is our primary tool. Place a `surface-container-lowest` card on a `surface-container-low` background. The contrast in white-point creates enough "elevation" for the eye without any CSS shadows at all.
*   **Ambient Shadows:** When true elevation is required (e.g., a floating quote button), use an "Ambient Shadow": 
    *   Blur: 40px - 60px
    *   Color: `on-surface` (#191c1e) at 4% to 6% opacity.
    *   Spread: -5px (to keep the shadow tucked under the element).
*   **The "Ghost Border" Fallback:** If accessibility requirements demand a border (e.g., in high-contrast modes), use a "Ghost Border": the `outline-variant` (#c2c6d7) at 15% opacity. Never use 100% opaque borders.
*   **Roundedness:** Use the `xl` (1.5rem) token for large containers and cards to mimic the rounded corners of high-end appliances and filtration systems. Smaller elements like buttons should use `full` (9999px) to maintain a friendly, "bubble" aesthetic.

## 5. Components

### Buttons & Interaction
*   **Primary Action:** Rounded (`full`), using the signature blue gradient. Text is `on-primary` (#ffffff). On hover, the gradient should shift slightly in saturation, never darken.
*   **Secondary Action:** `surface-container-highest` background with `on-surface` text. No border. This creates a "soft" button that feels integrated into the UI.

### Cards & Information Architecture
*   **The Clean Card:** Use `surface-container-lowest` with `xl` rounding. 
*   **Rule of Separation:** Forbid the use of divider lines. Separate content within a card using vertical white space (use the Spacing Scale) or by placing a specific data point (like a price) inside a `secondary_container` (#d5e3fc) pill.

### Form Inputs
*   **The "Soft Input":** Eschew the standard white box with a gray border. Use `surface-container-high` (#e6e8ea) as the fill color with `md` rounding. When focused, the background should transition to `surface-container-lowest` with a "Ghost Border" of `primary`.

### Trust Indicators (Custom Component)
*   **The Hygiene Badge:** A custom chip using `tertiary_fixed` (#ffdbcf) background with `on_tertiary_fixed` (#380d00) text for emergency or "Deep Clean" services to provide a warm, urgent contrast to the cool blues.

## 6. Do’s and Don’ts

### Do:
*   **Do** use asymmetrical margins. For example, give a headline 80px of left padding but let the supporting image bleed off the right edge of the screen.
*   **Do** use `primary_fixed` (#dae2ff) for large background blocks to create a "fresh water" wash across the page.
*   **Do** emphasize "The Breathable Gap." If you think you have enough padding between sections, double it.

### Don't:
*   **Don't** use 1px dividers. If you need to separate two pieces of text, use a 4px `surface-variant` vertical bar or simply more space.
*   **Don't** use pure black (#000000). Always use `on-surface` (#191c1e) to keep the contrast soft and professional.
*   **Don't** use the `error` (#ba1a1a) color for anything other than critical form failures. For "Warning" or "Urgent" states, use the `tertiary` (#933100) range to maintain the premium palette.
*   **Don't** use sharp corners. Every element should feel smoothed, like a stone in a stream, conveying a sense of safety and flow.