# Integration — PWA

Time Keeper is a Progressive Web App — it installs to the macOS Dock and Android home screen with no app store required.

## Installing on Android (Chrome)

1. Open the app URL in Chrome
2. Tap ⋮ → **Add to Home screen** (or **Install app**)
3. Confirm — the icon appears on your home screen
4. Opening from the home screen launches in standalone mode (no browser chrome)

## Installing on macOS (Safari)

1. Open the app URL in Safari
2. **File → Add to Dock** (macOS Sonoma+) or **Share → Add to Home Screen**
3. Confirm — the app appears in your Dock

## Installing on macOS (Chrome)

1. Open the app URL in Chrome
2. Click the install icon (⊕) in the address bar, or ⋮ → **Save and share → Create Shortcut**
3. Check **Open as window**
4. The app opens in a standalone window without browser chrome

## Service worker update flow

The app uses `registerType: 'autoUpdate'`. After a new deployment:

1. The service worker detects the update on next open or background sync
2. Downloads and activates the new version automatically
3. The next navigation within the app shows the updated version

No manual cache clearing is needed by users.

**If the update isn't showing** — see [[Operations - Runbooks]] RB-004.

## Icons

All icons live under `packages/frontend/public/icons/`.

| File | Size | Purpose |
|------|------|---------|
| `icons/icon-192x192.png` | 192×192 | Standard PWA icon |
| `icons/icon-512x512.png` | 512×512 | High-res PWA icon |
| `icons/maskable-192x192.png` | 192×192 | Android adaptive icon (maskable) |
| `icons/maskable-512x512.png` | 512×512 | Android adaptive icon, high-res (maskable) |
| `icons/apple-touch-icon.png` | 180×180 | iOS home screen icon |
| `icons/favicon.ico` | 32×32 | Browser tab icon |

Maskable icons have sufficient padding for all common launcher mask shapes (rounded square, circle, etc.).

## Theme colour

The browser chrome colour adapts to the active colour scheme via two `<meta name="theme-color">` tags:

```html
<meta name="theme-color" content="#f3f6fb" media="(prefers-color-scheme: light)" />
<meta name="theme-color" content="#0B1220" media="(prefers-color-scheme: dark)" />
```

The PWA manifest `theme_color` is set to `#4f5aea` (the primary brand colour). This applies when the browser reads the installed manifest. See [[Architecture - Decisions]] D-014 for the full rationale.
