# New Kitala: Before Daybreak

An original offline Zambian-inspired 3D action mystery by Josua Kalenga Bwalya. Built from the Iron Dawn 2.0 prototype. Seven campaign chapters tell the story of Mwila, a young repairer, and a fictional city facing a night-long outage. Quick Fight is a separate offline mode.

**Development preview, not a finished commercial game.** Source is packaged in versioned ZIP archives. A native-engine visual prototype is being investigated separately; the playable WebGL preview remains available.

## Latest playable preview

[Download revision 5 APK](https://github.com/joshuakabwalya-beep/new-kitala-before-daybreak/releases/download/astra62-r5-0c68c183/New-Kitala-dev.apk) · [Full release and screenshot](https://github.com/joshuakabwalya-beep/new-kitala-before-daybreak/releases/tag/astra62-r5-0c68c183) · [Build and test evidence](https://github.com/joshuakabwalya-beep/new-kitala-before-daybreak/actions/runs/51990221698)

![Actual revision 5 WebGL Quality-mode screenshot](https://github.com/joshuakabwalya-beep/new-kitala-before-daybreak/releases/download/astra62-r5-0c68c183/campaign-quality.png)

- Preview 5 uses a separate app ID (com.newkitala.game.preview5); existing Iron Dawn and New Kitala installations and saves are preserved. Checkpoints do not transfer automatically.
- Android 7/API 24 minimum declared; physical device installation and performance are not yet verified. The debug APK's signature and checksum passed. No GTA graphics parity claim.
- Revision 3 and 4 debug certificates differ. Do not uninstall or delete older saves to try a new development build.

## Source checkpoints

| Revision | What changed | Verified evidence |
| --- | --- | --- |
| [5](New-Kitala-Astra62-Revision5.zip) | Modeled shop interiors, corrugated roofs, round foliage, corrected sky and soil, darker roads; separate Android preview ID | 32 local checks; [WebGL and APK build](https://github.com/joshuakabwalya-beep/new-kitala-before-daybreak/actions/runs/51990221698) |
| [4](New-Kitala-Astra62-Revision4.zip) | Photographic asphalt and plaster with Quality-mode shading and animated pedestrians | 29 local checks; [WebGL and APK build](https://github.com/joshuakabwalya-beep/new-kitala-before-daybreak/actions/runs/51989572225) |
| [3](New-Kitala-Astra62-Revision3.zip) | Refined street layout, storefronts, market props and peaceful weapon visibility | 27 local checks; [WebGL and APK build](https://github.com/joshuakabwalya-beep/new-kitala-before-daybreak/actions/runs/51985135822) |
| [Original development checkpoint](New-Kitala-Development-Checkpoint.zip) | Initial campaign and movement; first APK attempt failed due to missing SDK tools | [Initial release](https://github.com/joshuakabwalya-beep/new-kitala-before-daybreak/releases/tag/dev-ee834356) |

## Run from source

Extract the desired ZIP archive. Serve its web directory over local HTTP and open index.html in a WebGL browser. WASD moves, mouse/touch drag looks, and E or Interact activates the marked objective. Phone layout uses landscape touch controls. Campaign checkpoints, Quality/Performance settings and sound/music controls are local.

## Android build

Tools: JDK 17, Gradle 8.9, Android SDK platform 35, build-tools 35.0.0 and Android Gradle plugin 8.7.3. From android/, run gradle :app:assembleDebug. Do not commit signing keys. Each debug preview may use a different signing certificate; release evidence includes the certificate and package metadata.

## Developer tests

From the extracted source:

- node tests/campaign.test.cjs — progression, choices and checkpoints.
- node tests/engine-headless.cjs — actual inline engine entry with stubbed renderer, controls, chapter transitions, geometry and peaceful scene visibility.
- node tests/smoke.cjs — actual Chromium WebGL smoke route, including texture decoding and Quality-mode capture. Requires Playwright Chromium. No network game dependencies.

## Credits

Three.js (MIT, web/license.txt); Barlow font (OFL, web/BarlowLicense.txt); original procedural geometry, music and game effects. Photographic materials are CC0 from [Poly Haven Asphalt 06](https://polyhaven.com/a/asphalt_06) and [Concrete Wall 003](https://polyhaven.com/a/concrete_wall_003); exact source verification and modifications are documented in MATERIALS.md within revisions 4–5. No copied map imagery, commercial game assets, or real-world institutional targets. All story characters and organisations are fictional.
