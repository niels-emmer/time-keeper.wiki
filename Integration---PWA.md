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

| File | Size | Purpose |
|------|------|---------|
| `public/icon-192.png` | 192×192 | Standard PWA icon |
| `public/icon-512.png` | 512×512 | High-res + maskable (Android adaptive icons) |
| `public/favicon.ico` | 32×32 | Browser tab |

The `purpose: 'any maskable'` on the 512 px icon allows Android to apply adaptive icon masks (rounded square, circle, etc.) for any launcher.

## Theme color

`theme_color: '#0f172a'` matches the app's dark navigation bar, preventing a visual gap in the Android status bar when running in standalone mode.
