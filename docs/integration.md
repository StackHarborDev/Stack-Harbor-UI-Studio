# Integration notes

## General

1. Copy the `StackHarbor-UI-Studio` directory into the host repository, or keep it as a package in a monorepo.
2. Import `styles/index.css` once from the global style entry point.
3. Use the `shui-` prefixed classes in page markup.
4. Override design tokens in the host project's global CSS if the product needs a different accent colour or content width.
5. Keep application-specific layout, state, accessibility behaviour and business logic in the host application.

## Next.js App Router

Import the stylesheet from `src/app/layout.tsx` or the global CSS entry. If the package is installed through a workspace, use:

```tsx
import "@stackharbor/ui-foundation/styles";
```

## Angular

Add the stylesheet path to the `styles` array in `angular.json`, or import it from the global stylesheet. The library does not require Angular modules or components.

## Vite / React / Vue

Import the CSS once in the app entry file:

```ts
import "@stackharbor/ui-foundation/styles";
```

## Plain HTML

Link `styles/index.css` from the document head. No JavaScript runtime is required.
