# ClaudTrack — PAD Claudication Monitor
### Progressive Web App (PWA)

A mobile-first web app for patients with peripheral arterial disease (PAD) to track claudication distance, walking ability, and recovery progress over time.

---

## Features

- **6-Minute Walk Test** — timed 6MWT with real-time step counting (uses device accelerometer on mobile), pain onset/stop recording, and automatic result logging
- **Manual walk logging** — record pain-free distance, maximum walking distance, total distance, with intervention tags (pre-op, post-op, post-stent, post-bypass, diet change, supplement, etc.)
- **Progress charts** — visual timeline of pain-free and maximum walking distances over time
- **Intervention tracking** — tag walks with clinical context for pre/post comparison
- **Milestones** — gamified achievement badges (first walk, 100m pain-free, 200m, 400m, etc.)
- **Patient profile** — store name, age, diagnosis, surgeon, intervention date and type
- **CSV export** — download all data for clinic review or research
- **Offline support** — works without internet after first load (service worker caching)
- **Installable** — add to home screen on iOS and Android

---

## How to use RIGHT NOW (no server needed)

1. Download all files and keep them in the same folder:
   - `index.html`
   - `manifest.json`
   - `sw.js`
   - `icons/` folder

2. Open `index.html` in a mobile browser (Safari on iPhone, Chrome on Android)

3. On **iPhone**: tap the Share button → "Add to Home Screen" → it installs like an app
4. On **Android**: Chrome shows "Add to Home Screen" banner automatically

**Note:** For the PWA install prompt and service worker to work, the files should ideally be served over HTTPS. Free options:
- Upload to **GitHub Pages** (free, HTTPS automatic)
- Deploy to **Netlify** (drag & drop the folder, free tier)
- Deploy to **Vercel** (free tier)

---

## Hosting on GitHub Pages (5 minutes, free)

1. Create a free GitHub account at github.com
2. Create a new repository (e.g. `claudtrack`)
3. Upload all files
4. Go to Settings → Pages → Source: main branch
5. Your app will be live at `https://yourusername.github.io/claudtrack`
6. Share this URL with patients — they can install it from their phone browser

---

## App Store submission path

This PWA can be wrapped for App Store submission using:

- **iOS**: Use [PWABuilder](https://www.pwabuilder.com) to wrap as an iOS app → submit via Xcode (requires Mac + Apple Developer account $99/yr)
- **Android**: PWABuilder also generates a TWA (Trusted Web Activity) for Google Play → submit via Play Console ($25 one-time fee)
- **Alternatively**: Use [Capacitor](https://capacitorjs.com) to wrap into a native shell with full App Store compliance

### Health Canada / regulatory note
Apps that provide diagnostic conclusions may be classified as a medical device under Health Canada's guidance. This app is designed as a personal tracking tool only and does not provide diagnostic conclusions, which keeps it in a lower-risk category. Consult a regulatory consultant if planning broader clinical deployment.

---

## Technical notes

- All data stored locally on device (localStorage) — no server, no accounts, no data leaves the device
- Step counting uses the device accelerometer (DeviceMotion API) on mobile — falls back to simulation on desktop
- Chart.js loaded from CDN (jsdelivr) — works offline after first load via service worker
- Fonts loaded from Google Fonts — cached after first load

---

## Medical disclaimer

This application is intended for personal activity monitoring only. It is not a diagnostic tool and does not provide medical advice. All clinical decisions should be made in consultation with a qualified healthcare provider.

---

*Built for Canadian vascular surgery practice. Based on VascTrac validation methodology (Ata et al., npj Digital Medicine, 2018).*
