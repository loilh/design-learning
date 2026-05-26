# Design Tokens

> **Category:** UI/UX Design Systems  
> **Difficulty:** Beginner → Intermediate  
> **Last updated:** 2026-05-26

---

## 🔴 Problem it Solves

Without design tokens, design values (colors, spacing, font sizes) are hardcoded everywhere:

```css
/* BAD — magic numbers scattered across 200 files */
.button { background: #1A73E8; padding: 8px 16px; font-size: 14px; }
.card   { border: 1px solid #DADCE0; border-radius: 8px; }
.alert  { color: #D93025; }
```

When the brand color changes from `#1A73E8` to `#0057FF`, you need to find and replace in hundreds of files — and you'll miss some. Dark mode becomes a nightmare. Multi-brand theming is nearly impossible.

---

## 📖 Theory & Purpose

Design tokens are **named variables that store design decisions**. They are the single source of truth for all visual properties, shared between design tools (Figma) and code.

### Core Idea
> A token is a name + a value. The name carries semantic meaning; the value can be swapped by context (theme, platform, brand).

### The Three-Tier Model

```
Tier 1 — Global / Primitive Tokens
  color-blue-500 = #1A73E8
  color-red-600  = #D93025
  space-4        = 4px

Tier 2 — Semantic / Alias Tokens
  color-action-primary   = {color-blue-500}
  color-feedback-error   = {color-red-600}
  space-component-padding = {space-4}

Tier 3 — Component Tokens
  button-bg-color       = {color-action-primary}
  button-padding-x      = {space-component-padding}
```

This allows you to change a theme by only swapping **Tier 2** values, without touching component code.

---

## 🔑 Core Concepts

| Term | Definition |
|---|---|
| **Primitive token** | Raw value with no semantic meaning (e.g. `color-blue-500`) |
| **Semantic token** | Named for its purpose, not its value (e.g. `color-brand-primary`) |
| **Component token** | Scoped to one component (e.g. `button-bg-hover`) |
| **Token alias** | A token whose value references another token |
| **Token format** | How tokens are stored — JSON, YAML, CSS variables |

---

## 💡 Examples

### Simple Example — CSS Custom Properties

```css
/* tokens.css — the source of truth */
:root {
  /* Primitive */
  --color-blue-500: #1A73E8;
  --space-2: 4px;
  --space-4: 8px;
  --space-8: 16px;

  /* Semantic */
  --color-action-primary: var(--color-blue-500);
  --button-padding-x: var(--space-8);
  --button-padding-y: var(--space-4);
}

/* Dark mode — swap semantic layer only */
@media (prefers-color-scheme: dark) {
  :root {
    --color-action-primary: #82B1FF;
  }
}

/* Component uses semantic tokens only */
.button {
  background: var(--color-action-primary);
  padding: var(--button-padding-y) var(--button-padding-x);
}
```

### Extended Example — Token JSON (W3C Design Token Format)

```json
{
  "color": {
    "blue": {
      "500": { "$value": "#1A73E8", "$type": "color" },
      "600": { "$value": "#1558B0", "$type": "color" }
    },
    "action": {
      "primary": { "$value": "{color.blue.500}", "$type": "color" },
      "primaryHover": { "$value": "{color.blue.600}", "$type": "color" }
    }
  },
  "spacing": {
    "4": { "$value": "4px", "$type": "dimension" },
    "8": { "$value": "8px", "$type": "dimension" }
  }
}
```

Tools like **Style Dictionary** transform this JSON into CSS variables, JS constants, Swift/Android tokens.

---

## 🌍 Real-World Cases

| Company / Product | How They Use It |
|---|---|
| **Google (Material)** | `md-sys-color-primary` semantic tokens power all Material 3 components, enabling dynamic color from a single seed color |
| **Salesforce (Lightning)** | 400+ tokens in a public repo; teams across the company consume the same CSS vars |
| **Shopify (Polaris)** | Tokens drive both React components and Figma variables — one change propagates everywhere |
| **GitHub (Primer)** | Tokens support dark/light/high-contrast/colorblind modes from a single component codebase |

### Case Study: GitHub Dark Mode
GitHub used to have separate stylesheets for light and dark mode — massive duplication. After adopting tokens, they:
1. Defined semantic tokens like `--color-fg-default`
2. Set the primitive value in both `:root` (light) and `[data-color-mode="dark"]`
3. Deleted thousands of lines of dark-mode overrides

---

## ❓ Interview Questions

### Conceptual
1. What is the difference between a primitive token and a semantic token? Why does the distinction matter?
2. How do design tokens enable theming and dark mode without changing component code?
3. What is the W3C Design Token Community Group format and why standardize it?

### Practical
1. Design a token system for a product that supports 3 brands and 2 modes (light/dark)
2. Given a component that uses hardcoded values, refactor it to use tokens
3. How would you sync design tokens between Figma and code? What tools would you use?

---

## 🔗 Related Topics

- [Color System](./02-color-system.md) — tokens reference a color palette
- [Typography System](./03-typography-system.md) — font tokens follow same pattern
- [Theming & Dark Mode](./07-theming-dark-mode.md) — tokens are the engine of theming

---

## 📚 Further Reading

- 📖 *Design Systems* by Alla Kholmatova — Chapter 5: Design Language
- 🌐 [Style Dictionary](https://amzn.github.io/style-dictionary/) — token transformation tool
- 🌐 [Theo by Salesforce](https://github.com/salesforce-ux/theo) — token pipeline
- 🎥 [Token-based theming in Figma](https://www.youtube.com/watch?v=Ka1I5TphDb0)
- 📄 [W3C Design Token Format Spec](https://design-tokens.github.io/community-group/format/)
