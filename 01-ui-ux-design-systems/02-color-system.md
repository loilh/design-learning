# Color System

> **Category:** UI/UX Design Systems  
> **Difficulty:** Beginner → Intermediate  
> **Last updated:** 2026-05-26

---

## 🔴 Problem it Solves

Without a structured color system:
- Designers pick colors arbitrarily, creating visual noise
- 47 slightly different grays appear across the product
- Dark mode requires rebuilding everything
- Accessibility (contrast ratios) is an afterthought that fails audits

---

## 📖 Theory & Purpose

A color system defines **how color is organized, named, and used** across a product. It separates the "what exists" (palette) from the "what it means" (semantic role).

### The Two Layers

```
Layer 1 — Palette (raw colors, no meaning attached)
  gray-100 through gray-900
  blue-100 through blue-900
  red-100 through red-900

Layer 2 — Semantic roles (meaning assigned to palette colors)
  background-default    = gray-100
  text-primary          = gray-900
  brand-primary         = blue-600
  feedback-error        = red-600
  feedback-error-subtle = red-100
```

---

## 🔑 Core Concepts

| Term | Definition |
|---|---|
| **Color palette** | The full set of raw color values available (e.g. 9 shades per hue) |
| **Semantic color** | Color named by role, not value (e.g. `text-muted`, `surface-brand`) |
| **Contrast ratio** | WCAG measure of readability: 4.5:1 minimum for normal text |
| **WCAG AA / AAA** | Accessibility standards: AA = 4.5:1, AAA = 7:1 |
| **Tint / Shade** | Tint = color + white; Shade = color + black |
| **Hue / Saturation / Lightness** | HSL model — better for programmatic scales than RGB |

---

## 💡 Examples

### Building a Tonal Palette

```
blue-50:  #E8F0FE   ← very light, for backgrounds
blue-100: #D2E3FC
blue-200: #AECBFA
blue-300: #82B1FF
blue-400: #5F97FF
blue-500: #4285F4   ← mid point
blue-600: #1A73E8   ← primary action (passes AA on white)
blue-700: #1558B0
blue-800: #0D47A1
blue-900: #0A3880   ← dark, for text on light bg
```

### Semantic Mapping

```css
:root {
  /* Backgrounds */
  --color-bg-default: var(--gray-50);
  --color-bg-subtle:  var(--gray-100);
  --color-bg-raised:  #FFFFFF;

  /* Text */
  --color-text-primary:   var(--gray-900);
  --color-text-secondary: var(--gray-600);
  --color-text-disabled:  var(--gray-400);

  /* Brand */
  --color-brand-primary:       var(--blue-600);
  --color-brand-primary-hover: var(--blue-700);

  /* Feedback */
  --color-feedback-error:   var(--red-600);
  --color-feedback-success: var(--green-600);
  --color-feedback-warning: var(--yellow-600);
  --color-feedback-info:    var(--blue-500);
}
```

---

## 🌍 Real-World Cases

| Company | Approach |
|---|---|
| **Google Material 3** | Dynamic Color — generates a full tonal palette from one seed color using HCT color space |
| **Tailwind CSS** | 11-shade scale (50–950) for every hue; semantic layer left to the product |
| **GitHub Primer** | Separate palettes for light, dark, high-contrast, and colorblind modes |
| **Stripe** | Carefully curated palette; purple as brand with strict semantic roles for trust signals |

---

## ❓ Interview Questions

1. What is the difference between a color palette and a semantic color system?
2. How do you ensure color accessibility? What tools do you use?
3. How would you build a color system that supports both light and dark mode + 3 brand themes?
4. What is WCAG AA contrast ratio and how do you check it programmatically?

---

## 🔗 Related Topics

- [Design Tokens](./01-design-tokens.md) — semantic colors are implemented as tokens
- [Theming & Dark Mode](./07-theming-dark-mode.md)
- [Accessibility](./06-accessibility.md) — contrast is an a11y requirement

---

## 📚 Further Reading

- 🌐 [Huetone — accessible palette builder](https://huetone.ardov.me)
- 🌐 [Reasonable Colors](https://reasonable.work/colors/)
- 🎥 [Refactoring UI — Color](https://www.youtube.com/watch?v=oI3XgRhS5Vc)
- 📖 *Refactoring UI* by Adam Wathan & Steve Schoger — Color chapter
