# Dead Loop: Upgrade Trial (Installable Offline Game)

An original, offline-first top-down survival shooter with **no ads**, **no sign-in**, and **999,999 starting trial coins** to unlock and test all 9 weapons and 8 upgrades.

## Files
- `index.html` — Complete game (procedural asphalt terrain, dynamic flashlight/muzzle lighting, cover physics, persistent shell casings/decals, 9 weapon models, layered Web Audio, touch & keyboard/mouse controls)
- `manifest.json` — PWA app manifest (fullscreen launch, app icon, theme)
- `sw.js` — Service worker that caches all files for 100% offline play after installation
- `icon-192.png` / `icon-512.png` — Home screen app icons

## How to Install on Your Phone (Recommended: PWA)

Browsers require **HTTPS** (or `localhost`) to show the native **"Install App"** button. Once installed, it runs fullscreen from your home screen **100% offline**.

### Option 1: Free 1-minute HTTPS hosting (easiest for Android & iPhone)
1. Upload this folder (`index.html`, `manifest.json`, `sw.js`, `icon-192.png`, `icon-512.png`) to **Netlify Drop** (`https://app.netlify.com/drop`), **Cloudflare Pages**, or **GitHub Pages**.
2. Open the generated `https://...` URL on your phone:
   - **Android (Chrome):** Tap **INSTALL APP** on the game title screen (or Chrome menu `⋮` → **Install app** / **Add to Home screen**).
   - **iPhone (Safari):** Tap **Share** → **Add to Home Screen**.
3. Open **Dead Loop** from your home screen — it works completely offline afterward!

### Option 2: Play directly offline (no install)
- Copy `index.html` onto your phone and open it in Chrome/Firefox/Edge.

### Option 3: Convert to a standalone `.apk` file (Android)
This PC doesn't currently have Node.js or the Android SDK installed, so a native `.apk` wasn't compiled directly here. If you'd like a signed `.apk` file later:
- After uploading to HTTPS (Option 1), enter the URL in **PWABuilder** (`https://www.pwabuilder.com/`) to download a packaged Android `.apk` / `.aab`, **or**
- Install Node.js + Android Studio and wrap this folder using **Capacitor** (`@capacitor/android`).

## Controls
- **Desktop:** `WASD`/Arrows move, Mouse aim + hold click shoot, `R` reload, `Space`/`Shift` dash, `1`–`9` switch weapon, `Tab` Armory
- **Phone:** Left joystick move, **FIRE** button (auto-aims nearest threat), **DASH** button, **Auto-Aim** toggle in HUD
