# Sakura Soft — Design Specification

> A soft kawaii Japanese aesthetic for anime & clothing ecommerce

---

## 1. Concept & Vision

**Sakura Soft** captures the dreamy tranquility of a Japanese spring — cherry blossoms drifting across a clear sky, soft fabrics rustling in a gentle breeze. This is a visual language of gentleness, warmth, and quiet beauty. Every element feels like it belongs in a cozy Tokyo boutique, where aesthetics meet function in perfect harmony.

The design evokes feelings of:
- **Serenity** — soft, muted tones that calm the eye
- **Femininity** — gentle curves, pastel warmth, kawaii charm
- **Airiness** — generous whitespace, light backgrounds, breathable layouts
- **Whimsy** — subtle cherry blossom motifs, delicate accents, playful touches

---

## 2. Color Palette

| Token | Hex | Usage |
|---|---|---|
| `--color-cream` | `#FFF8F0` | Page background, card fills |
| `--color-sakura` | `#FFB7C5` | Primary accent, CTAs, highlights |
| `--color-lavender` | `#E8DFF5` | Secondary accent, tags, badges |
| `--color-mint` | `#B5EAD7` | Success states, secondary buttons |
| `--color-charcoal` | `#2D2D2D` | Primary text, headings |
| `--color-charcoal-light` | `#4A4A4A` | Body text |
| `--color-muted` | `#8E8E8E` | Captions, placeholders |
| `--color-border` | `#F0E6DC` | Subtle borders, dividers |
| `--color-white` | `#FFFFFF` | Card backgrounds, inputs |
| `--color-overlay` | `rgba(45,45,45,0.5)` | Modal overlays |

### Extended Palette

| Token | Hex | Usage |
|---|---|---|
| `--color-sakura-dark` | `#F4909D` | Hover states on sakura |
| `--color-sakura-light` | `#FFE0E8` | Light sakura backgrounds |
| `--color-lavender-dark` | `#D4BEE8` | Hover states on lavender |
| `--color-mint-dark` | `#8DD4BA` | Hover states on mint |
| `--color-shadow` | `rgba(255,183,197,0.25)` | Soft pink shadows |

---

## 3. Typography

### Font Stack

| Role | Font | Fallback | Weight |
|---|---|---|---|
| **Headings** | `Playfair Display` | Georgia, serif | 400–700 |
| **Body** | `Nunito` | system-ui, sans-serif | 400, 600, 700 |

### Type Scale

| Token | Size | Line Height | Weight |
|---|---|---|---|
| `--text-xs` | 0.75rem | 1.5 | 400 |
| `--text-sm` | 0.875rem | 1.5 | 400 |
| `--text-base` | 1rem | 1.6 | 400 |
| `--text-lg` | 1.125rem | 1.5 | 400 |
| `--text-xl` | 1.25rem | 1.4 | 600 |
| `--text-2xl` | 1.5rem | 1.3 | 600 |
| `--text-3xl` | 1.875rem | 1.2 | 700 |
| `--text-4xl` | 2.25rem | 1.1 | 700 |
| `--text-5xl` | 3rem | 1.1 | 700 |

---

## 4. Design Tokens

### Spacing

| Token | Value |
|---|---|
| `--space-xs` | 0.25rem |
| `--space-sm` | 0.5rem |
| `--space-md` | 1rem |
| `--space-lg` | 1.5rem |
| `--space-xl` | 2rem |
| `--space-2xl` | 3rem |
| `--space-3xl` | 4rem |
| `--space-4xl` | 6rem |

### Border Radius

| Token | Value |
|---|---|
| `--radius-sm` | 0.5rem |
| `--radius-md` | 1rem |
| `--radius-lg` | 1.5rem |
| `--radius-xl` | 2rem |
| `--radius-full` | 9999px |

### Shadows

| Token | Value |
|---|---|
| `--shadow-sm` | `0 2px 8px rgba(255,183,197,0.15)` |
| `--shadow-md` | `0 4px 16px rgba(255,183,197,0.20)` |
| `--shadow-lg` | `0 8px 32px rgba(255,183,197,0.25)` |
| `--shadow-hover` | `0 8px 24px rgba(255,183,197,0.35)` |

### Transitions

| Token | Value |
|---|---|
| `--transition-fast` | 150ms ease |
| `--transition-base` | 250ms ease |
| `--transition-slow` | 400ms ease |

---

## 5. Component Library

### Buttons

- **Primary** — Sakura pink fill, white text, rounded-full, soft shadow
- **Secondary** — Transparent with sakura border, sakura text
- **Ghost** — No border, sakura text, subtle hover background
- **Mint** — Mint green fill for success/add-to-cart actions
- **Sizes** — `sm` (padding 0.5rem 1rem), `md` (padding 0.75rem 1.5rem), `lg` (padding 1rem 2rem)

### Cards

- White background on cream page
- Rounded corners (--radius-lg)
- Soft pink shadow
- Image area (aspect-ratio 3/4 for clothing), product info, price, CTA

### Badges

- Small rounded pill
- Colors: sakura (pink), lavender, mint
- Use for categories, sale tags, "New", "Hot"

### Form Elements

- Rounded inputs with soft borders
- Focus state: sakura-colored border with soft glow
- Select dropdowns, checkboxes with rounded corners

### Navbar

- Sticky, semi-transparent on scroll
- Logo left, nav links center, icons right (cart, search, account)
- Soft bottom border, backdrop blur

### Footer

- Multi-column layout
- Soft sakura/lavender accents
- Newsletter signup
- Social links with hover effects

---

## 6. Aesthetic Guidelines

- **Cherry blossom motifs** — subtle petal SVGs, soft gradients
- **Generous whitespace** — let the design breathe
- **Soft gradients** — cream to very light pink
- **Rounded everything** — corners are your friend
- **Muted accents** — nothing screams, everything whispers
- **Dreamy hover states** — elements gently lift and glow

---

*Version 1.0 — Sakura Soft Design System*