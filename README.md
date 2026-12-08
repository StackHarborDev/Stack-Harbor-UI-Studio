# StackHarbor UI Foundation

A reusable, project-agnostic **light UI foundation** extracted from the visual direction used in the AptiBiz starter. It contains styling and presentation only: no product pages, business rules, API calls, authentication, assessment logic or framework-specific components.

## Design direction

- Light-first canvas with white surfaces and soft blue-grey borders.
- Deep navy typography, confident blue primary actions and teal positive accents.
- Generous spacing, rounded cards, subtle shadows and glass-like sticky navigation.
- Expressive gradient hero typography and restrained decorative radial/orbit backgrounds.
- Smooth hover, entrance and floating motion, with `prefers-reduced-motion` support.
- Responsive layout primitives for desktop, tablet and mobile.

## Folder structure

```text
StackHarbor-UI-Kit/
├── fonts/
│   └── fonts.css              # Optional Inter web-font import + fallback guidance
├── tokens/
│   ├── tokens.css             # CSS custom properties / design tokens
│   └── tokens.json            # Framework-agnostic token values
├── styles/
│   ├── index.css              # Main stylesheet entry point
│   ├── reset.css              # Small baseline reset
│   ├── typography.css         # Headings, labels and text styles
│   ├── layout.css             # Containers, grid, topbar and hero patterns
│   ├── components.css         # Buttons, cards, badges, forms, progress, alerts
│   ├── motion.css             # Transitions and animations
│   └── responsive.css         # Tablet/mobile breakpoints
├── examples/
│   └── showcase.html          # Open directly in a browser to preview the system
├── docs/
│   ├── class-reference.md
│   └── integration.md
├── package.json
└── README.md
```

## Preview

Open `examples/showcase.html` directly in a browser. It is a static visual catalogue and does not require Node.js or a build step. Internet access is only needed to fetch the optional Inter web font; the system font fallback works offline.

## Use in a project

### Next.js / React

Copy this folder into your repository, or add it as a local package. Import the stylesheet once in your global entry point:

```tsx
import "@stackharbor/ui-foundation/styles";
```

If copied into the application source, import the relative path instead:

```tsx
import "../ui-foundation/styles/index.css";
```

### Angular

Add `styles/index.css` to the `styles` array in `angular.json`, or import it from the global `styles.scss` / `styles.css`:

```css
@import "./ui-foundation/styles/index.css";
```

### Plain HTML

```html
<link rel="stylesheet" href="./ui-foundation/styles/index.css">
```

## Example markup

```html
<div class="shui-app">
  <header class="shui-topbar">
    <div class="shui-topbar__inner">
      <a class="shui-brand" href="#">
        <span class="shui-brand__mark">S</span>
        <span>Workspace<span class="shui-brand__word-accent">.</span></span>
      </a>
      <nav class="shui-nav"><a href="#" aria-current="page">Overview</a></nav>
      <button class="shui-btn shui-btn--primary">Create new</button>
    </div>
  </header>

  <main class="shui-container shui-section">
    <span class="shui-eyebrow"><span class="shui-eyebrow__dot"></span> Overview</span>
    <h1 class="shui-title-xl">A clear view of your work.</h1>
    <article class="shui-card">
      <span class="shui-badge shui-badge--success">On track</span>
      <div class="shui-progress"><div class="shui-progress__bar" style="width:72%"></div></div>
    </article>
  </main>
</div>
```

## Class naming

All classes and CSS variables are prefixed with `shui-` to reduce collisions with host applications and other component libraries. No global styles are applied to application-specific headings, buttons or cards beyond a small baseline reset.

## Fonts

The original visual direction uses **Inter**. `fonts/fonts.css` provides an optional Google Fonts CSS import and the token stack falls back to Segoe UI, system-ui and standard system sans-serif fonts. No font binaries are bundled in this kit. For air-gapped environments, install/licence Inter through your organisation's approved font distribution process or rely on the system fallback.

## Customising the theme

Override the CSS variables after importing the library:

```css
:root {
  --shui-primary: #3f63db;
  --shui-teal: #139f89;
  --shui-container: 1240px;
}
```

## Scope

This package intentionally contains **presentation only**. It has no React components, JavaScript, state management, icon dependency, API calls or AptiBiz-specific copy. Use the classes in any product and build its components/behaviour in the application itself.
