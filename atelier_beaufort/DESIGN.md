# Design System: European Atelier Realism

## 1. Overview & Creative North Star
**Creative North Star: The Curated Manuscript**

This design system is not a digital interface; it is a physical encounter. It draws inspiration from the tactile world of high-end European ateliers—the weight of heavy parchment, the scent of charcoal, and the deliberate precision of a master craftsman. 

To achieve a "bespoke" editorial feel, we reject the rigid, boxy constraints of modern web templates. Instead, we utilize **intentional asymmetry** and **tonal depth**. Layouts should feel like a well-composed magazine spread: large, authoritative serif typography overlapping subtle textures, containers that "float" through background shifts rather than borders, and a pacing that feels expensive and unhurried.

---

## 2. Colors & Surface Philosophy

### The Palette
The color strategy relies on low-contrast tonal shifts to create a sense of heritage and permanence.

*   **Primary BG (`surface`):** #F0EBE1 (Warm Parchment). This is your canvas. 
*   **Dark BG (`inverse_surface`):** #1C1917 (Warm Charcoal). Used for high-impact immersive sections.
*   **Primary Accent (`primary`):** #8C4A2F (Burnt Terracotta). Use for moments of focused intent.
*   **Secondary Accent (`secondary`):** #C47A5A (Dusty Rose-Terracotta). Used for softer highlights and hover states.

### The "No-Line" Rule
Explicitly prohibit 1px solid borders for sectioning. Boundaries must be defined solely through background color shifts or subtle tonal transitions. 
*   *Example:* A `surface-container-low` section sitting on a `surface` background provides all the separation necessary.

### Surface Hierarchy & Nesting
Treat the UI as a series of physical layers—like stacked sheets of fine paper.
*   **Level 0 (Base):** `surface` (#F0EBE1)
*   **Level 1 (In-set):** `surface-container-low` (#F8F3E9) for subtle content grouping.
*   **Level 2 (Lifted):** `surface-container-highest` (#E7E2D8) for interactive elements like cards.

### The "Glass & Grain" Rule
To prevent the UI from feeling "flat" or "digital":
*   **SVG Grain:** Apply a global SVG noise overlay at 4-6% opacity across the entire viewport.
*   **Linen Texture:** Apply a subtle linen-pattern overlay on all `inverse_surface` (Dark BG) sections.
*   **Liquid Glass:** Use `backdrop-filter: blur(12px)` combined with a semi-transparent `surface` color for navigation bars and floating modals to create a "frosted glass" effect.

---

## 3. Typography

The typography hierarchy is designed to convey "Classical Authority" met with "Modern Humanism."

| Level | Token | Font Family | Character |
| :--- | :--- | :--- | :--- |
| **Display** | `display-lg` | Libre Baskerville | Dramatic, editorial scale. Used for hero titles. |
| **Headline** | `headline-md` | Libre Baskerville | Authoritative. Used for section starts. |
| **Title** | `title-lg` | Outfit | Clean, modern, high-end utility. |
| **Body** | `body-md` | Outfit | Humanist and readable. |
| **Accent** | `label-md` | Outfit (Uppercase) | 0.2em letter-spacing. Used for sub-headers and small labels. |

**Typographic Intent:** Headlines should often be center-aligned or offset with large margins to create "white space as a luxury."

---

## 4. Elevation & Depth

### The Layering Principle
Depth is achieved by "stacking" surface tiers. Place a `surface-container-lowest` card on a `surface-container-low` section to create a soft, natural lift.

### Ambient Shadows
Avoid standard "Drop Shadows." When an element must float, use **Ambient Shadows**:
*   **Color:** Tinted with #8C4A2F (at 5-8% opacity) rather than grey.
*   **Blur:** Extra-diffused (20px to 40px blur radius).
*   **Visual result:** A glow-like warmth that feels like natural light hitting an object.

### The "Ghost Border" Fallback
If a border is legally or functionally required, use the `outline-variant` token at **15% opacity**. Never use 100% opaque, high-contrast strokes.

---

## 5. Components

### Buttons
*   **Primary:** Solid `primary` (#8C4A2F) with `on_primary` text. No rounded corners (use `sm` radius: 0.125rem).
*   **Secondary:** Ghost style. No background, `primary` text, and a `Ghost Border`.
*   **Interaction:** On hover, a slow 600ms transition to `secondary` (#C47A5A).

### Cards & Lists
*   **No Dividers:** Forbid the use of horizontal lines between list items. Use vertical white space or a subtle shift from `surface` to `surface-container-low` on hover.
*   **Terracotta Accents:** Use a 2px vertical "accent line" in `primary` only for the active/selected item in a list.

### Input Fields
*   **Styling:** Minimalist. Only a bottom border using `outline-variant` at 40% opacity. 
*   **Focus State:** The bottom border transitions to `primary` terracotta with a 0.5s ease-out.

### Signature Component: The "Atelier Folio"
A custom horizontal scrolling section for imagery. Use `display-sm` Libre Baskerville captions that overlap the image edges slightly, breaking the grid and mimicking a physical portfolio.

---

## 6. Do’s and Don’ts

### Do:
*   **Embrace Motion:** Use `600ms - 900ms ease-out` for all transitions. Content should "glide" into place, not "pop."
*   **Use Intentional Asymmetry:** If a text block is 6 columns wide, offset it by 1 column to create an editorial rhythm.
*   **Prioritize Breathing Room:** Treat white space as a paid asset. The more space, the more premium the feel.

### Don't:
*   **Don't use pure black (#000):** Use `inverse_surface` (#1C1917) for all dark elements to maintain warmth.
*   **Don't use standard icons:** Use thin-stroke (1px or 1.5px) custom iconography that matches the weight of the `Outfit` typeface.
*   **Don't use "Snappy" animations:** Avoid 200ms transitions. It destroys the "Atelier" feel of deliberate craftsmanship.