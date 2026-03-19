# Design System Specification: Institutional Authority

## 1. Overview & Creative North Star: "The Sovereign Analyst"
This design system is engineered for high-stakes environments where clarity is synonymous with power. Our Creative North Star is **"The Sovereign Analyst."** We reject the playful, rounded "SaaS-standard" aesthetic in favor of a rigid, editorial layout that mirrors the gravity of global finance and intelligence operations. 

The experience must feel like a bespoke digital terminal—authoritative, dense, and uncompromisingly precise. We achieve this not through clutter, but through intentional asymmetry, overlapping "glass" planes, and a typographic hierarchy that commands attention. Every pixel must look intentional; every gap must feel like a calculated pause.

---

## 2. Colors: Depth in the Shadows
The palette is rooted in an OLED Black (`#000000`) foundation to ensure maximum contrast and "infinite" depth.

### Core Palette
- **Background (`surface`):** `#131313` (The primary canvas).
- **Primary (`primary_container`):** `#1D4ED8` (Deep Sapphire Blue) – Used for critical actions and brand presence.
- **Secondary (`secondary`):** `#94A3B8` (Sterling Silver) – For metadata and supporting structural elements.
- **Accent (`tertiary`):** `#D97706` (Amber Gold) – Reserved exclusively for "State of Alert" or high-value insights. Use with extreme restraint.

### The "No-Line" Rule
Traditional 1px solid borders are strictly prohibited for sectioning. Structural boundaries must be defined through **Background Color Shifts**. To separate a sidebar from a main content area, use `surface_container_low` against the `surface` background. 

### Surface Hierarchy & Nesting
Treat the UI as a physical stack of materials.
1. **Base Level:** `surface` (#131313)
2. **Submerged Level:** `surface_container_lowest` (#0E0E0E) for background utility bars.
3. **Elevated Content:** `surface_container` (#1F1F1F) for cards and data modules.
4. **Active Focus:** `surface_container_highest` (#353535) for hovering or active selection states.

### The "Glass & Gradient" Rule
To elevate the "Institutional" feel, apply subtle gradients to `primary` CTAs. A linear transition from `primary_container` (#1D4ED8) to `primary` (#B7C4FF) at a 15% opacity overlay adds a "lens-flare" professional polish.

---

## 3. Typography: Editorial Gravity
We use **Inter** exclusively. The weight is the message.

| Scale | Token | Weight | Size | Tracking | Use Case |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Display** | `display-lg` | 800 (ExtraBold) | 3.5rem | -0.02em | Macro data points / Hero numbers |
| **Headline**| `headline-md` | 700 (Bold) | 1.75rem | -0.01em | Section headers |
| **Title** | `title-sm` | 600 (SemiBold) | 1.0rem | 0.01em | Module titles |
| **Body** | `body-md` | 400 (Regular) | 0.875rem | 0 | Dense data and descriptions |
| **Label** | `label-sm` | 500 (Medium) | 0.6875rem | 0.05em | All-caps metadata/Micro-labels |

**Direction:** Headlines should feel "heavy" and "locked-in." Use high-contrast sizing between `headline-lg` and `body-sm` to create a sophisticated editorial rhythm.

---

## 4. Elevation & Depth
In a data-dense environment, shadows are distracting. We use **Tonal Layering**.

- **The Layering Principle:** Depth is achieved by placing `surface_container_low` components inside `surface` containers. This creates a "recessed" look for inputs or a "raised" look for cards without the need for heavy drop shadows.
- **Ambient Shadows:** If a floating modal is required, use a shadow with a 32px blur, 4% opacity, using the `on_surface` color. It should feel like a faint atmospheric glow, not a drop shadow.
- **The "Ghost Border":** For glassmorphism, use `outline_variant` at 15% opacity. This creates a 1px "specular highlight" on the edge of containers, mimicking the rim of a glass pane.
- **Glassmorphism:** Apply a `backdrop-blur` of 12px to any element using `surface_container_high` at 80% opacity to allow underlying data patterns to bleed through subtly.

---

## 5. Components

### Buttons & Controls
- **Primary Button:** `primary_container` background, `on_primary_container` text. 4px radius (`DEFAULT`). No icons unless strictly functional.
- **Secondary Button:** `outline` border (Ghost Border style), `secondary` text.
- **Input Fields:** Use `surface_container_lowest` for the field background. Transitions to a 1px `primary` bottom-border on focus. No full-box focus rings.

### Data Modules (Cards)
- **Rules:** Forbid divider lines. Use `spacing-6` (1.3rem) of vertical white space to separate clusters. 
- **Header:** Title-sm in `secondary` (Sterling Silver) to keep the focus on the data, not the label.

### Chips & Tags
- **Status Chips:** Small 4px radius. Use `tertiary_container` for "Warning" states with `on_tertiary_container` text.
- **Filter Chips:** `surface_container_high` with no border. On selection, transition to `primary_container`.

### Institutional Components
- **The "Data Ribbon":** A thin, horizontal strip using `surface_container_lowest` that houses real-time telemetry or breadcrumbs at the top of a workspace.
- **Monolith Tables:** High-density rows (spacing-2) with a hover state of `surface_variant`. No vertical grid lines.

---

## 6. Do’s and Don’ts

### Do
- **Do** prioritize information density. Our users are experts; don't hide data behind "clean" white space.
- **Do** use the 12-column grid rigidly, but allow specific "Hero" modules to break the gutters for an intentional, asymmetric look.
- **Do** use `Amber Gold` only for 1% of the UI—notifications or critical data anomalies.

### Don't
- **Don't** use rounded corners above 4px. This is not a consumer app; it must feel "machined."
- **Don't** use "Neon" or "Cyberpunk" glows. Any glow must be an ambient, physical property of a light source, not a decorative effect.
- **Don't** use 100% opaque borders. They create "visual noise" that fatigues the analyst during long sessions.
- **Don't** use animations that feel "bouncy." Use linear or "expressive-power" easings (fast in, slow out) to maintain a serious tone.