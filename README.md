# New Kitala: Before Daybreak
An original offline Zambian-inspired 3D action mystery, developed from Josua Kalenga Bwalya's Iron Dawn 2.0 prototype.

**Development build, not a verified Android release.** Seven campaign chapters are defined and connected in source. The campaign state has eight passing mission-logic checks and nine actual-entry engine checks with DOM/renderer stubs; graphical playthrough, Android installation, and real-device performance are not yet verified. Quick Fight uses the original offline arcade mode. No live services, no online multiplayer, no copied map images.

## Play from source
Serve the `web/` directory over local HTTP, then open `index.html` in a browser with WebGL. Desktop controls: WASD for movement, mouse/touch drag for look, E or Interact at the gold marker. On a phone: use touch controls in landscape. Settings include Performance, sound and music. Campaign saves locally after each objective. Use Restart Campaign to start over. Quick Fight is independent.

## Android build preparation
Install JDK 17 and Android SDK Platform 35; use Gradle 8.9 and Android Gradle plugin 8.7.3 (pinned). From `android/`, run `gradle :app:assembleDebug`. The output is a debug APK for development testing only. Android 7/API 24 is the intended minimum, but must be tested. A distributable release needs a separately held signing key, then verification on Android. Never commit the signing key. The new app ID is distinct from Iron Dawn 2.0.

The wrapper is source only and has not been compiled in this environment. Android build tools and a browser runtime are presently unavailable. Reference: https://developer.android.com/build/releases/agp-8-7-0-release-notes

## Tests
- `node tests/campaign.test.cjs`: deterministic chapter progression, choices, checkpoint validation.
- `node tests/engine-headless.cjs`: actual entry script with real Three.js geometry and stubbed DOM/WebGL. Exercises campaign transitions and Quick Fight, but does not render or test touch.
- `node tests/smoke.cjs`: graphical-entry smoke test; requires Playwright Chromium installed and working. It has not run successfully in the current environment. Test on a physical phone before asserting older-device performance.

## Credit and scope
Three.js: MIT, see `web/license.txt`. Barlow font: OFL, see `web/BarlowLicense.txt`. Original Iron Dawn source and new original game content belong to the project owner. New procedural meshes, terrain, musical patterns and game effects; original fictional locations and characters. Prior photo and sound banks were excluded because redistribution rights were not established. No Google Maps imagery or real site layout is embedded. Kitwe/Lusaka references are broad architectural and environmental cues, not a reproduction. No claim of GTA VI graphics parity. All institutional and company names in the story are fictional.
