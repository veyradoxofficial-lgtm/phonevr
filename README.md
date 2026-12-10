# NovaVR (was VisionVR / PhoneVR)

Turn your phone into Meta-style VR glasses — no headset, no controllers.
Direct hand tracking only: a white beam shoots from your index finger, pinch
to tap, hold to grab, fist for the menu. Floating windows (YouTube, Spotify,
Browser, Notes, Clock, 3D Lab), a real 3D penguin buddy, Air Drawing with
your hand, and a Cardboard stereo VR view.

- **App ID:** `com.veyradox.phonevr` (unchanged since v1.0, so updates install
  over older versions)
- **Version:** 1.3 (versionCode 4)
- **Home:** the app opens straight to a 3-section home — **AR Mode** (left),
  **VR Preview** (middle — opens the stereo VR view and rotates the phone to
  landscape), **Dashboard** (right).
- **Buddy:** a real 3D penguin GLB (`www/penguin.glb`, CC0 — Mint Cartoon
  Penguin), rendered live with three.js GLTFLoader. No image, no code shapes.
- **Hand tracking:** MediaPipe Tasks Vision, vendored locally
  (`www/vendor/` — bundle as `.js`, both `.wasm` files, `hand_landmarker.task`).
  Works offline. Dashboard has a **Test tracking** button and the tracking
  pill shows the exact stage + last error.
- **Internet:** YouTube/Spotify/browser windows load over HTTPS; the
  Dashboard shows a live online/offline indicator. Core app works offline.
- **Build:** GitHub Actions (`.github/workflows/build-apk.yml`) builds the
  signed release APK. Binary icons/splash + `gradle-wrapper.jar` are packed
  in `tools/binary-assets.tar.gz.b64` (restored by the workflow).
- **Logo:** vector-style "N + nova star" mark — master SVG in
  `tools/novavr-logo.svg`, rendered to all mipmap/splash densities.

## What changed in 1.3

- New name NovaVR + new professional logo (no AI slop)
- Home screen with 3 sections (AR Mode / VR Preview / Dashboard)
- Real 3D penguin buddy (GLB) replaces the penguin image
- Tracking hardened: local bundle loaded as `.js` (dodges the Android local
  server's strict MIME failure on `.mjs`), visible camera status, Test
  tracking button, stronger diagnostics
- Internet fix: WebView settings enforced in MainActivity (third-party
  cookies, DOM storage, mixed-content, media playback), YouTube embed moved
  to youtube.com, embed timeout 6s → 15s, live online/offline indicator
- Room-scale VR feel: rotate any window to any angle (two-hand twist +
  rotate handle / top-bar button), VR mirror no longer reloads iframes
- Air writing: smooth (quadratic) strokes, Draw button in the dock, pen
  coloured beam dot
