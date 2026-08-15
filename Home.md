# liquid-glass-nav

`liquid-glass-nav` is a small, dependency-free navigation kit that recreates
the current DiagAI mobile navigation style with layered CSS "Liquid Glass"
surfaces.

It includes:

- a mobile top bar
- a bottom tab bar with a sliding active indicator
- a raised center FAB
- a left-edge hamburger drawer
- vanilla HTML/CSS/JS examples
- React components with the same behavior

## Current Status

The current public version is `v1.1.0`.

This version was refreshed from the current production DiagAI navigation and
includes the lighter bottom-tab indicator, updated drawer sizing, top-bar glass
treatment, and refreshed screenshots.

Release notes:

https://github.com/dev-okazawa/liquid-glass-nav/releases/tag/v1.1.0

## Repository

Main repository:

https://github.com/dev-okazawa/liquid-glass-nav

Live source files:

- `style.css` - shared Liquid Glass styles
- `vanilla/index.html` - framework-free demo markup
- `vanilla/script.js` - framework-free drawer and tab behavior
- `react/LiquidGlassTopNav.tsx` - React top bar
- `react/LiquidGlassBottomNav.tsx` - React bottom tab bar
- `react/LiquidGlassHamburgerMenu.tsx` - React drawer

## React Components

### `LiquidGlassTopNav`

Mobile-first glass top bar. Pass your own brand, left action, and right actions
so it stays router-agnostic.

Typical use:

```tsx
<LiquidGlassTopNav
  brand={<a href="/" className="topnav-brand">DiagAI</a>}
  left={<button className="hamburger-trigger">...</button>}
  right={<a className="topnav-icon-link" href="/settings">...</a>}
/>
```

### `LiquidGlassBottomNav`

Bottom tab bar with a measured sliding indicator and pointer-driven press
bloom. The FAB is intentionally excluded from the sliding indicator.

Typical use:

```tsx
<LiquidGlassBottomNav
  tabs={[
    { key: 'history', href: '/history', label: 'History', icon: <HistoryIcon /> },
    { key: 'service', href: '/service', label: 'Service', icon: <WrenchIcon /> },
    { key: 'guides', href: '/guides', label: 'Guides', icon: <BookIcon /> },
    { key: 'community', href: '/community', label: 'Community', icon: <UsersIcon /> },
  ]}
  fab={{ href: '/diagnose', label: 'Diagnose', icon: <PlusIcon /> }}
  activeKey={activeKey}
  onNavigate={(key) => navigate(key)}
/>
```

### `LiquidGlassHamburgerMenu`

Left-edge drawer with backdrop, focus trapping, Escape close, and a reverse
closing animation before unmount.

Typical use:

```tsx
<LiquidGlassHamburgerMenu
  open={drawerOpen}
  onClose={() => setDrawerOpen(false)}
  links={[
    { href: '/pricing', label: 'Pricing' },
    { href: '/company', label: 'Company' },
  ]}
/>
```

## Vanilla Demo

The vanilla demo has no build step.

Run it locally:

```sh
python3 -m http.server 8000
```

Then open:

```text
http://localhost:8000/vanilla/
```

The demo is best viewed in a narrow mobile viewport or on a real phone.

## How The Glass Works

Each glass surface is built from stacked layers:

- `*-glass-effect` - backdrop blur, saturation, and contrast
- `*-glass-tint` - faint material color
- `*-glass-shine` - shadow and edge highlight

The bottom-tab indicator adds its own inner glass element so its press bloom can
scale separately from the measured `translateX` and `width` of the indicator
container.

## Browser Notes

- Avoid combining CSS `filter` and `backdrop-filter` on the same element. Safari
  can silently drop the backdrop blur.
- SVG refraction is applied through `backdrop-filter: url(...) blur(...)` and
  gated behind `@supports`.
- Pointer events drive the press bloom because CSS `:active` is unreliable on
  iOS Safari for this interaction.
- Tab links use `-webkit-touch-callout: none` to avoid the iOS long-press link
  preview interrupting the interaction.
- Drawer height is tuned separately for normal browser and installed PWA display
  modes.

## Roadmap

- Keep the demo aligned with production DiagAI navigation.
- Add small integration examples for React Router and Next.js if needed.
- Consider publishing as an npm package if reuse grows beyond copy-paste usage.

## License

MIT. See the repository `LICENSE` file.
