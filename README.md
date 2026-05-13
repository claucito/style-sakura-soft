# 🌸 Sakura Soft — Design System

> A soft kawaii Japanese aesthetic for anime & clothing ecommerce

**Sakura Soft** is a comprehensive design system that captures the dreamy tranquility of a Japanese spring — cherry blossoms drifting across a clear sky, soft fabrics rustling in a gentle breeze. Every element feels like it belongs in a cozy Tokyo boutique.

---

## ✨ Concept

The Sakura Soft aesthetic embodies:

- **Serenity** — soft, muted tones that calm the eye
- **Femininity** — gentle curves, pastel warmth, kawaii charm
- **Airiness** — generous whitespace, light backgrounds, breathable layouts
- **Whimsy** — subtle cherry blossom motifs, delicate accents, playful touches

This design language speaks to dreamers, romantics, and anyone who believes fashion should feel like magic.

---

## 🎨 Color Palette

| Token | Hex | Description |
|---|---|---|
| `--color-cream` | `#FFF8F0` | Page background |
| `--color-sakura` | `#FFB7C5` | Primary accent (cherry blossom pink) |
| `--color-sakura-dark` | `#F4909D` | Hover state for sakura |
| `--color-sakura-light` | `#FFE0E8` | Light sakura backgrounds |
| `--color-lavender` | `#E8DFF5` | Secondary accent |
| `--color-lavender-dark` | `#D4BEE8` | Hover state for lavender |
| `--color-mint` | `#B5EAD7` | Success states, add-to-cart |
| `--color-mint-dark` | `#8DD4BA` | Hover state for mint |
| `--color-charcoal` | `#2D2D2D` | Headings, primary text |
| `--color-charcoal-light` | `#4A4A4A` | Body text |
| `--color-muted` | `#8E8E8E` | Captions, placeholders |
| `--color-border` | `#F0E6DC` | Subtle borders |

---

## 🔤 Typography

### Fonts

| Role | Font | Weights |
|---|---|---|
| **Headings** | Playfair Display | 400, 500, 600, 700 |
| **Body** | Nunito | 300, 400, 500, 600, 700 |

### Type Scale

| Token | Size |
|---|---|
| `--text-xs` | 0.75rem |
| `--text-sm` | 0.875rem |
| `--text-base` | 1rem |
| `--text-lg` | 1.125rem |
| `--text-xl` | 1.25rem |
| `--text-2xl` | 1.5rem |
| `--text-3xl` | 1.875rem |
| `--text-4xl` | 2.25rem |
| `--text-5xl` | 3rem |
| `--text-6xl` | 3.75rem |

---

## 📦 What's Included

```
style-sakura-soft/
├── SPEC.md          # Full design specification
├── styles.css       # Complete CSS design system
├── index.html       # Showcase page with all components
└── README.md        # This file
```

---

## 🚀 Quick Start

### 1. Include the CSS

```html
<link rel="stylesheet" href="styles.css">
```

### 2. Add Google Fonts

The CSS imports fonts automatically, but you can also add them manually:

```html
<link href="https://fonts.googleapis.com/css2?family=Playfair+Display:wght@400;500;600;700&family=Nunito:wght@300;400;500;600;700&display=swap" rel="stylesheet">
```

---

## 🎯 Design Tokens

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
| `--space-5xl` | 8rem |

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

---

## 🧩 Component Examples

### Buttons

```html
<!-- Primary Button -->
<button class="btn btn-primary">Shop Now</button>

<!-- Secondary Button -->
<button class="btn btn-secondary">Learn More</button>

<!-- Ghost Button -->
<button class="btn btn-ghost">View Details</button>

<!-- Mint Button (Add to Cart) -->
<button class="btn btn-mint">Add to Cart</button>

<!-- Sizes -->
<button class="btn btn-primary btn-sm">Small</button>
<button class="btn btn-primary">Medium</button>
<button class="btn btn-primary btn-lg">Large</button>
```

### Cards

```html
<article class="card product-card">
  <div class="card-image">
    <span class="card-badge badge badge-new">New</span>
    <img src="product.jpg" alt="Product name">
  </div>
  <div class="card-body">
    <span class="card-category">Category</span>
    <h3 class="card-title">Product Name</h3>
    <div class="card-price">
      <span class="current">¥4,500</span>
    </div>
    <div class="card-actions">
      <button class="btn btn-primary btn-sm w-full">Add to Cart</button>
    </div>
  </div>
</article>
```

### Badges

```html
<span class="badge badge-sakura">Sakura</span>
<span class="badge badge-lavender">Lavender</span>
<span class="badge badge-mint">Mint</span>
<span class="badge badge-new">New</span>
<span class="badge badge-sale">-20%</span>
<span class="badge badge-hot">Hot</span>
```

### Form Elements

```html
<div class="form-group">
  <label class="form-label">Email Address</label>
  <input type="email" class="form-input" placeholder="your@email.com">
</div>

<div class="input-wrapper">
  <span class="input-icon">🔍</span>
  <input type="search" class="form-input" placeholder="Search...">
</div>

<label class="form-checkbox">
  <input type="checkbox" checked>
  <span class="checkmark">
    <svg width="14" height="14" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="3">
      <polyline points="20 6 9 17 4 12"></polyline>
    </svg>
  </span>
  <span>Remember me</span>
</label>
```

### Grid Layout

```html
<div class="container">
  <div class="grid grid-cols-4 gap-lg">
    <!-- Product cards -->
  </div>
</div>
```

### Navbar

```html
<nav class="navbar">
  <div class="navbar-inner">
    <a href="#" class="navbar-logo">
      <span class="logo-icon">🌸</span>
      Sakura Soft
    </a>
    <div class="navbar-nav">
      <a href="#">New Arrivals</a>
      <a href="#">Collection</a>
      <a href="#">Sale</a>
    </div>
    <div class="navbar-actions">
      <button class="icon-btn">🔍</button>
      <button class="icon-btn">🛒<span class="badge">3</span></button>
    </div>
  </div>
</nav>
```

---

## 🛠 Utility Classes

| Class | Description |
|---|---|
| `.container` | Centered container with max-width |
| `.section` | Vertical padding section |
| `.text-center` / `.text-left` / `.text-right` | Text alignment |
| `.text-muted` / `.text-sakura` / `.text-charcoal` | Text colors |
| `.bg-cream` / `.bg-white` / `.bg-sakura` | Background colors |
| `.rounded` / `.rounded-lg` / `.rounded-full` | Border radius |
| `.flex` / `.flex-col` | Flexbox utilities |
| `.items-center` / `.justify-center` | Flex alignment |
| `.grid` / `.grid-cols-4` | Grid layout |
| `.hidden` / `.block` / `.inline-block` | Display utilities |
| `.w-full` | Full width |
| `.relative` / `.absolute` / `.sticky` | Position utilities |
| `.overflow-hidden` | Overflow control |

---

## 📱 Responsive Breakpoints

| Breakpoint | Width |
|---|---|
| Mobile | < 480px |
| Tablet | < 768px |
| Desktop | < 1024px |
| Large Desktop | ≥ 1024px |

---

## 🌸 Aesthetic Guidelines

1. **Cherry blossom motifs** — subtle petal SVG decorations
2. **Generous whitespace** — let the design breathe
3. **Soft gradients** — cream to light pink backgrounds
4. **Rounded everything** — corners are your friend
5. **Muted accents** — nothing screams, everything whispers
6. **Dreamy hover states** — elements gently lift and glow
7. **Playfair Display** for headings, **Nunito** for body text

---

## 📄 License

MIT © Sakura Soft

---

*Made with 🌸 and dreams*