# StackHarbor UI Studio

A reusable, project-agnostic **light UI foundation** . It contains styling and presentation only: no product pages, business rules, API calls, authentication, assessment logic or framework-specific components.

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
