# Design System Document

This document outlines the visual identity, typography, color palette, and component design tokens for the **Job Hunter** project. Our design focuses on a modern, high-contrast dark theme with premium glassmorphism accents, smooth micro-animations, and clean typography.

---

## 1. Color Palette

We utilize a tailored dark-mode-first color palette using HSL values. The primary colors use deep slate backgrounds combined with neon violet and indigo accents.

| Category | Token | HSL / Color Value | Hex | Description |
| :--- | :--- | :--- | :--- | :--- |
| **Background** | `bg-base` | `hsl(224, 71%, 4%)` | `#030712` | Deep midnight/slate body background. |
| **Surface** | `bg-surface` | `hsl(224, 71%, 7%)` | `#080f25` | Card surface. |
| **Border** | `border-glass` | `hsla(224, 100%, 100%, 0.08)` | `rgba(255,255,255,0.08)` | Semi-transparent border for glass effect. |
| **Primary Accent** | `violet-accent` | `hsl(263, 90%, 51%)` | `#7c3aed` | Action buttons, active statuses, primary focus. |
| **Secondary Accent**| `indigo-accent` | `hsl(245, 58%, 51%)` | `#4f46e5` | Highlights, badges. |
| **Success** | `emerald` | `hsl(142, 72%, 29%)` | `#047857` | For "Applied" statuses. |
| **Destructive** | `rose` | `hsl(347, 77%, 50%)` | `#e11d48` | Dismiss actions, delete keywords. |
| **Text Primary** | `text-main` | `hsl(210, 40%, 98%)` | `#f8fafc` | Off-white headers and body copy. |
| **Text Secondary**| `text-muted` | `hsl(215, 20%, 65%)` | `#94a3b8` | Supporting text, metadata. |

---

## 2. Typography

We recommend importing **Inter** and **Outfit** from Google Fonts:
- **Heading Font**: `Outfit` (sans-serif) - chosen for its sleek, geometric outline, giving dashboard interfaces a premium, technological look.
- **Body Font**: `Inter` (sans-serif) - clean, highly legible layout for reading job descriptions.

### Typography Hierarchy

```css
h1 {
  font-family: 'Outfit', sans-serif;
  font-weight: 700;
  font-size: 2.25rem; /* 36px */
  line-height: 2.5rem;
  letter-spacing: -0.02em;
}

h2 {
  font-family: 'Outfit', sans-serif;
  font-weight: 600;
  font-size: 1.5rem; /* 24px */
  line-height: 2rem;
  letter-spacing: -0.01em;
}

body {
  font-family: 'Inter', sans-serif;
  font-size: 0.875rem; /* 14px */
  line-height: 1.25rem;
  color: #94a3b8;
}
```

---

## 3. UI Guidelines & Glassmorphism

To elevate the dashboard aesthetics, we utilize glassmorphic components:
- **Card Styling**: Semi-transparent background cards with a thin, bright white-translucent border, layered above a subtle colored glow.
- **Backdrop Blur**: Use `backdrop-filter: blur(12px)` for overlay modulations and navigation headers.
- **Box Shadows**: Large soft shadows to create depth.

### Example Tailwind Classes for Glassmorphic Cards
```html
<div class="bg-slate-900/60 backdrop-blur-md border border-white/10 rounded-2xl p-6 shadow-2xl transition-all duration-300 hover:border-violet-500/30 hover:shadow-violet-500/5">
  <!-- Card Content -->
</div>
```

---

## 4. Interaction & Micro-animations

Dynamic elements breathe life into the dashboard interface:
- **Scale Lift**: Buttons and job cards should scale slightly (`scale-102` or `scale-[1.01]`) on hover.
- **Accent Glow**: Card borders transition from a neutral glass border to a soft purple glow on hover.
- **Smooth Transitions**: All interactive elements (hover states, modal overlays, tab switches) must use `transition-all duration-300 ease-in-out` for a smooth, fluid feeling.
- **Loading Skeleton**: Shimmering background shapes are used when job listings are being pulled dynamically.

---

## 5. Accessibility & Standards (Web Design Guidelines)

1. **Accessibility Compliance**:
   - Ensure all color contrasts satisfy WCAG AA standards (especially text against our dark slate surface background).
   - Interactive elements must support keyboard navigation (`tabindex`, visible `:focus` states).
   - Use standard HTML5 semantic elements (`<header>`, `<main>`, `<section>`, `<aside>`) to ensure screen-reader accessibility.
2. **Layout Shift & Responsiveness**:
   - Always define explicit dimensions or aspect ratios for placeholders and buttons to prevent Layout Shifts (CLS) when loading jobs dynamically.
   - Design components to be fluid, supporting standard breakpoints: Mobile, Tablet (`md`), and Desktop (`lg`).

