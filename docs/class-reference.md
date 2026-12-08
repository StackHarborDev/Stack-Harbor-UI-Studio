# CSS class reference

All classes use the `shui-` prefix.

## Layout

| Class | Purpose |
|---|---|
| `.shui-app` | Full app canvas and minimum viewport height |
| `.shui-container` | Centered max-width content wrapper |
| `.shui-section` | Standard vertical section spacing |
| `.shui-section--compact` | Reduced section spacing |
| `.shui-section__head` | Section heading row |
| `.shui-stack` | Vertical flex stack |
| `.shui-cluster` | Inline flex row with wrapping |
| `.shui-grid` | CSS grid base |
| `.shui-grid--2/3/4` | Two-, three- or four-column grid |
| `.shui-topbar` | Sticky translucent header |
| `.shui-topbar__inner` | Header content wrapper |
| `.shui-nav` | Horizontal navigation links |
| `.shui-hero` | Gradient-wash hero section |
| `.shui-hero__grid` | Two-column hero layout |
| `.shui-preview` | Floating product-preview surface |

## Typography

`.shui-display`, `.shui-title-xl`, `.shui-title-lg`, `.shui-title-md`, `.shui-title-sm`, `.shui-lead`, `.shui-body`, `.shui-small`, `.shui-caption`, `.shui-kicker`, `.shui-eyebrow`, `.shui-gradient-text`.

## Components

| Component | Variants / related classes |
|---|---|
| Button | `.shui-btn`, `--primary`, `--secondary`, `--quiet`, `--soft`, `--sm`, `--lg`, `--block` |
| Badge | `.shui-badge`, `--primary`, `--success`, `--warning`, `--danger`, `--info` |
| Pill | `.shui-pill` |
| Card | `.shui-card`, `--flat`, `--soft`, `--hover`, `__head`, `__body` |
| Panel | `.shui-panel` |
| Stat | `.shui-stat`, `__label`, `__value`, `__note` |
| Icon tile | `.shui-icon-tile`, `--teal`, `--amber`, `--large` |
| Form | `.shui-field`, `.shui-label`, `.shui-input`, `.shui-select`, `.shui-textarea`, `__hint`, `__error` |
| Progress | `.shui-progress`, `.shui-progress__bar`, `--teal` |
| Alert | `.shui-alert`, `--success`, `--warning`, `--danger` |
| Avatar | `.shui-avatar`, `--teal` |
| Meter | `.shui-meter-row` |
| Empty state | `.shui-empty`, `__icon`, `__copy` |
| Utilities | `.shui-divider`, `.shui-link`, `.shui-surface-glass`, `.shui-dots` |

## Motion

- `.shui-animate-rise`: fade and rise on entry.
- `.shui-animate-float`: gentle floating motion.
- `.shui-animate-pulse`: subtle pulse for decorative emphasis.
- `.shui-hover-lift`: lift on hover.

Motion is disabled/reduced automatically for users who request reduced motion in their operating system/browser.
