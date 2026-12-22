# SlickOS Web Design System (Dark Glass)

Use this design spec and `tokens.css` when building the SlickOS website so the UI matches the native desktop (`slick-shell`, Quick Settings, `slick-notify`, `slick-shot`, `slick-media`).

## 1. Color Palette (from `slick-theme/themes/dark.css`)

| Token | Value | Usage |
| --- | --- | --- |
| `--slick-canvas` | `#0b1120` | Page background base |
| `--slick-bg` | `rgba(15, 23, 42, 0.90)` | Elevated dark surfaces / panels |
| `--slick-glass` | `rgba(15, 23, 42, 0.78)` | Frosted glass cards, navbars, modals |
| `--slick-surface` | `rgba(255, 255, 255, 0.12)` | Buttons, tiles, pills, inputs |
| `--slick-surface-hover` | `rgba(255, 255, 255, 0.22)` | Hover state for surfaces/buttons |
| `--slick-surface-active` | `rgba(255, 255, 255, 0.24)` | Active/selected neutral pill |
| `--slick-border` | `rgba(255, 255, 255, 0.22)` | Subtle 1px glass border |
| `--slick-border-strong` | `rgba(255, 255, 255, 0.42)` | Focus / hover border |
| `--slick-highlight` | `rgba(255, 255, 255, 0.20)` | Top inner edge highlight (`inset 0 1px 0`) |
| `--slick-fg` | `#ffffff` | Primary text |
| `--slick-muted` | `rgba(255, 255, 255, 0.74)` | Secondary / subtitle text |
| `--slick-accent` | `#38bdf8` | Sky-blue brand accent (links, highlights) |
| `--slick-accent-bg` | `rgba(56, 189, 248, 0.24)` | Active/CTA accent fill |
| `--slick-accent-border` | `rgba(125, 211, 252, 0.65)` | Active/CTA accent border |
| `--slick-danger` | `#fca5a5` | Destructive / warning text |
| `--slick-danger-bg` | `rgba(239, 68, 68, 0.18)` | Destructive button fill |
| `--slick-danger-border` | `rgba(248, 113, 113, 0.55)` | Destructive button border |

## 2. Glassmorphism & Radii

- **Glass Cards / Popovers / Modals:** `border-radius: 22px`, `backdrop-filter: blur(20px) saturate(140%)`, `border: 1px solid var(--slick-border)`, `box-shadow: inset 0 1px 0 var(--slick-highlight), 0 20px 48px rgba(0, 0, 0, 0.50)`.
- **Inner Feature Tiles:** `border-radius: 16px`, `background: var(--slick-surface)`, `border: 1px solid var(--slick-border)`, `box-shadow: inset 0 1px 0 var(--slick-highlight)`.
- **Floating Navbar / Toolbars / Buttons:** `border-radius: 999px` (pill shape).

## 3. Buttons

- **Primary / Active CTA (`.slick-btn-accent`):** `background: var(--slick-accent-bg)`, `border: 1px solid var(--slick-accent-border)`, `border-radius: 999px`, `color: #ffffff`, `font-weight: 600`.
- **Secondary Glass Button (`.slick-btn`):** `background: var(--slick-surface)`, `border: 1px solid var(--slick-border)`, `border-radius: 999px`, `box-shadow: inset 0 1px 0 var(--slick-highlight)`.
- **Circular Icon Button (`.slick-icon-btn`):** `34px × 34px`+ circle (`border-radius: 999px`) matching Quick Settings top-right buttons.

## 4. Typography & Layout Tone

- **Font stack:** `"Inter", "DejaVu Sans", system-ui, -apple-system, sans-serif` (and `"JetBrains Mono", ui-monospace, monospace` for `yoink` / CLI commands).
- **Aesthetic:** Clean, minimal, dark-glass macOS-meets-Wayland aesthetic. Avoid neon rainbow gradients or heavy clutter; keep generous spacing, crisp 1px translucent borders, and subtle `#38bdf8` ambient radial glow behind hero visuals.
