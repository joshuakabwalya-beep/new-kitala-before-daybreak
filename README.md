# New Kitala: Before Daybreak

An original offline Zambian-inspired 3D action mystery by Josua Kalenga Bwalya. Built from the Iron Dawn 2.0 prototype. Seven campaign chapters tell the story of Mwila, a young repairer, and a fictional city facing a night-long outage. Quick Fight is a separate offline mode.

**Development preview, not a finished commercial game.** The source is packaged in versioned ZIP archives while testing continues.

## Current revision

- [Astra 6.2 revision 3 source](New-Kitala-Astra62-Revision3.zip): realistic street layout, richer storefronts, market props, vegetation, and lighting. Peaceful chapters strictly hide combat models. Evidence and witness choices. 27 local checks passed, including 19 actual-entry checks with renderer/DOM stubs. [Graphical and APK test run](https://github.com/joshuakabwalya-beep/new-kitala-before-daybreak/actions/runs/51985135822).
- [Original development checkpoint](New-Kitala-Development-Checkpoint.zip): first actual WebGL browser smoke passed for movement, touch interaction, first chapter, resume, pause and Quick Fight. [Opening screenshot](https://github.com/joshuakabwalya-beep/new-kitala-before-daybreak/releases/tag/dev-ee834356). The first APK attempt failed because Android SDK tools were missing.
- [Development releases](https://github.com/joshuakabwalya-beep/new-kitala-before-daybreak/releases): screenshots and debug APK when built and signature-verified. A physical Android phone has not been tested. No claim of GTA V/VI graphics parity.

## Run from source

Extract the current ZIP archive. Serve its web directory over local HTTP and open index.html in a WebGL browser. WASD moves, mouse/touch drag looks, and E or Interact activates the marked objective. Phone layout uses landscape touch controls. Campaign checkpoints, Quality/Performance settings and sound/music controls are local.

## Android build

Tools: JDK 17, Gradle 8.9, Android SDK platform 35, build-tools 35.0.0 and pinned Android Gradle plugin 8.7.3. From android/, run gradle :app:assembleDebug. Intended minimum Android 7/API 24; WebGL support required. The published development APK, if available, is debug-signed and uses a distinct app ID. Do not commit signing keys. Physical performance/installation is not certified.

## Developer tests

From the extracted source run:

- node tests/campaign.test.cjs — progression, choices and checkpoints.
- node tests/engine-headless.cjs — actual inline engine entry with stubbed renderer, controls, chapter transitions and peaceful scene visibility.
- node tests/smoke.cjs — actual Chromium WebGL smoke route. Requires Playwright Chromium; no network game dependencies.

## Credits

Three.js (MIT, web/license.txt); Barlow font (OFL, web/BarlowLicense.txt); original procedural geometry, music and game effects. Earlier photo and audio banks are not included due to unclear redistribution rights. Fictional New Kitala uses broad Kitwe/Lusaka architectural and landscape cues; no copied map imagery, commercial game assets, or real-world institutional targets. All story characters and organisations are fictional.
