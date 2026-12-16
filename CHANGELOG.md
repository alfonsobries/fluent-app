# Changelog

## [1.10.1](https://github.com/alfonsobries/fluent-app/compare/v1.10.0...v1.10.1) (2026-12-16)


### Bug Fixes

* enable Cmd+V and other editing shortcuts in Settings ([#42](https://github.com/alfonsobries/fluent-app/issues/42)) ([977c711](https://github.com/alfonsobries/fluent-app/commit/977c711e863b262b8e38a581b32ad7d03dc3ed20))

## [1.10.0](https://github.com/alfonsobries/fluent-app/compare/v1.9.0...v1.10.0) (2026-10-28)


### Features

* choose the model for each provider in Settings ([#41](https://github.com/alfonsobries/fluent-app/issues/41)) ([c69a2bc](https://github.com/alfonsobries/fluent-app/commit/c69a2bc617dcced020a2091731dee66dbb2d809a))


### Bug Fixes

* default Grok to xAI's recommended grok-4.7 ([#39](https://github.com/alfonsobries/fluent-app/issues/39)) ([6b6715f](https://github.com/alfonsobries/fluent-app/commit/6b6715f30cdd47a9eefa8d2086a2a80490119d44))

## [1.9.0](https://github.com/alfonsobries/fluent-app/compare/v1.8.1...v1.9.0) (2026-10-28)


### Features

* Omarchy bar plugin for AI text shortcuts ([#31](https://github.com/alfonsobries/fluent-app/issues/31)) ([b6c6c1c](https://github.com/alfonsobries/fluent-app/commit/b6c6c1c8d6d60e1caafcae941b6db1d73c19fc1a))
* ship a universal binary that runs on Intel Macs ([#38](https://github.com/alfonsobries/fluent-app/issues/38)) ([6def408](https://github.com/alfonsobries/fluent-app/commit/6def408585e420784949fd76516b6ed6aad7f893))


### Bug Fixes

* bound Omarchy clipboard, HTTP, and stdin before parse ([#33](https://github.com/alfonsobries/fluent-app/issues/33)) ([483c320](https://github.com/alfonsobries/fluent-app/commit/483c320b5b1b3e91ae022b949719a347b14f8395))
* replace retired Claude model causing 404 errors ([#34](https://github.com/alfonsobries/fluent-app/issues/34)) ([3c684ce](https://github.com/alfonsobries/fluent-app/commit/3c684cee6fed44aa402537941eeb447359b1a774))
* replace retired OpenAI, Gemini and Grok default models ([#37](https://github.com/alfonsobries/fluent-app/issues/37)) ([4824c06](https://github.com/alfonsobries/fluent-app/commit/4824c06c1d2184175a3603ea7fba345af0900b06))
* store provider API keys in the macOS Keychain ([#36](https://github.com/alfonsobries/fluent-app/issues/36)) ([4534147](https://github.com/alfonsobries/fluent-app/commit/4534147f490dcf105ae12c9fbca55c734391f77f))

## [1.8.1](https://github.com/alfonsobries/fluent-app/compare/v1.8.0...v1.8.1) (2026-07-09)


### Bug Fixes

* never register launch-at-login from non-bundle executables ([#28](https://github.com/alfonsobries/fluent-app/issues/28)) ([213399e](https://github.com/alfonsobries/fluent-app/commit/213399e2623043769136458097f5e9af3c408b1d))

## [1.8.0](https://github.com/alfonsobries/fluent-app/compare/v1.7.0...v1.8.0) (2026-07-08)


### Features

* **expo:** expand landing content and strengthen SEO ([3b9481a](https://github.com/alfonsobries/fluent-app/commit/3b9481a37dff465fa497c7066e50eaa7bdb99193))


### Bug Fixes

* phantom empty settings window at launch + settings cleanup ([#26](https://github.com/alfonsobries/fluent-app/issues/26)) ([a1f0826](https://github.com/alfonsobries/fluent-app/commit/a1f082655a3c433cd423c322f1a4fedd70b466db))

## [1.7.0](https://github.com/alfonsobries/fluent-app/compare/v1.6.2...v1.7.0) (2026-04-06)


### Features

* add automatic releases with release-please ([a1e5951](https://github.com/alfonsobries/fluent-app/commit/a1e5951ccc4ba7c85d87799f260a0066c1006702))
* add reset to defaults button for shortcut actions ([b366e4e](https://github.com/alfonsobries/fluent-app/commit/b366e4e5acf81896cc03e3da4703d5dddfd40e78))
* add reset to defaults button for shortcut actions ([bbe480b](https://github.com/alfonsobries/fluent-app/commit/bbe480b44bbf501c8806a9f76408e26a832d19eb))
* add Sparkle auto-update support ([5a7d087](https://github.com/alfonsobries/fluent-app/commit/5a7d087d064f04ce31444239505a00d717651b1c))
* add Sparkle auto-update support ([d0529fd](https://github.com/alfonsobries/fluent-app/commit/d0529fdda993722d07e6d000b346169ec38ea465))
* add website demo video ([16d9766](https://github.com/alfonsobries/fluent-app/commit/16d976600fe7a459be428e9406871dfc463bfebd))
* close settings window on launch, show version in header ([f05d122](https://github.com/alfonsobries/fluent-app/commit/f05d1220340529bfdec80ee99d0d9e3f06178f15))
* drop Intel support, simplify to Apple Silicon only ([6650b2c](https://github.com/alfonsobries/fluent-app/commit/6650b2cf670d3c84cf640a7e8d8c3dd2c39b2046))
* harden app for public release ([b55f350](https://github.com/alfonsobries/fluent-app/commit/b55f3500d0027676ea85cbe3afe81550f5cec4ba))
* polish demo site and hud spinner ([dcd8b67](https://github.com/alfonsobries/fluent-app/commit/dcd8b676cd45d105a8faa5aa70034c226e961d87))
* refresh branding and website release flow ([1d216ec](https://github.com/alfonsobries/fluent-app/commit/1d216ecec9ebae3ce3bfd5c197a9e497654e5718))
* simplify website messaging ([9aada90](https://github.com/alfonsobries/fluent-app/commit/9aada9011062ee6d5119e112d7ae518d1682deec))


### Bug Fixes

* add --repo flag and actions permission to release-please trigger ([aeb24d6](https://github.com/alfonsobries/fluent-app/commit/aeb24d608d68343e0e012e95617bbdfb3f4f4c6c))
* bring Sparkle update dialog to front in menu bar app ([3b69197](https://github.com/alfonsobries/fluent-app/commit/3b6919744101b54f4b1abb44019c85b6fb37b679))
* build both architectures on macos-14 ARM runner ([0cb346a](https://github.com/alfonsobries/fluent-app/commit/0cb346a8d5d0b84bbbcb1a9867a72e1b52415f4a))
* derive CFBundleVersion from version for Sparkle updates ([4be69b2](https://github.com/alfonsobries/fluent-app/commit/4be69b270c4ac6899bce4e20b6586ca876878acc))
* download Sparkle CLI tools directly in release workflow ([a9293ae](https://github.com/alfonsobries/fluent-app/commit/a9293aeeb4b0a8eed57af0fcbda62718dfe12516))
* make coverage script portable in ci ([03e6c33](https://github.com/alfonsobries/fluent-app/commit/03e6c338315b8e995a332f7c43a870efabfc4734))
* make release workflow dispatchable ([2744be6](https://github.com/alfonsobries/fluent-app/commit/2744be6a43ad2ed76ce6c397d47200926904e718))
* polish release ui and feedback flows ([e05c120](https://github.com/alfonsobries/fluent-app/commit/e05c120d56502f9198c7dbd56b3dbe8ea3a1bed3))
* resolve Sparkle framework loading crash ([13e8ae9](https://github.com/alfonsobries/fluent-app/commit/13e8ae91066c3f9141d9183c7382e4ee0a9f0037))
* settings window management and cleanup ([42cc478](https://github.com/alfonsobries/fluent-app/commit/42cc4786f953e1ea4f52cfdca7f6085f8c822e09))
* spinner rotation on its own center axis ([f158dbf](https://github.com/alfonsobries/fluent-app/commit/f158dbf68820f4eb658bff8fc5159199b6a77648))
* stabilize coverage checks in ci ([bbd1cb5](https://github.com/alfonsobries/fluent-app/commit/bbd1cb55128370c779af4f7dba9c3d4d747f9b73))
* streamline release flow so site links directly to DMGs ([a0fe057](https://github.com/alfonsobries/fluent-app/commit/a0fe05705776eba2ed8183af1c81fd53d7492994))
* use only Apple Silicon DMG for appcast generation ([03a5455](https://github.com/alfonsobries/fluent-app/commit/03a545521eaa12f5f1c3e487f59ac2d98979f97b))
* use printf instead of echo for Sparkle key file ([f95a98f](https://github.com/alfonsobries/fluent-app/commit/f95a98fbd6336a564eaf96f53e59b34e437417f3))
* use temp file for Sparkle private key in CI ([56a22ff](https://github.com/alfonsobries/fluent-app/commit/56a22ff1fc338269b5322e631cf214161dc35a64))

## [1.6.2](https://github.com/alfonsobries/fluent-app/compare/v1.6.1...v1.6.2) (2026-04-05)


### Bug Fixes

* bring Sparkle update dialog to front in menu bar app ([3b69197](https://github.com/alfonsobries/fluent-app/commit/3b6919744101b54f4b1abb44019c85b6fb37b679))

## [1.6.1](https://github.com/alfonsobries/fluent-app/compare/v1.6.0...v1.6.1) (2026-04-05)


### Bug Fixes

* derive CFBundleVersion from version for Sparkle updates ([4be69b2](https://github.com/alfonsobries/fluent-app/commit/4be69b270c4ac6899bce4e20b6586ca876878acc))

## [1.6.0](https://github.com/alfonsobries/fluent-app/compare/v1.5.1...v1.6.0) (2026-04-04)


### Features

* close settings window on launch, show version in header ([f05d122](https://github.com/alfonsobries/fluent-app/commit/f05d1220340529bfdec80ee99d0d9e3f06178f15))

## [1.5.1](https://github.com/alfonsobries/fluent-app/compare/v1.5.0...v1.5.1) (2026-04-04)


### Bug Fixes

* resolve Sparkle framework loading crash ([13e8ae9](https://github.com/alfonsobries/fluent-app/commit/13e8ae91066c3f9141d9183c7382e4ee0a9f0037))

## [1.5.0](https://github.com/alfonsobries/fluent-app/compare/v1.4.1...v1.5.0) (2026-04-04)


### Features

* drop Intel support, simplify to Apple Silicon only ([6650b2c](https://github.com/alfonsobries/fluent-app/commit/6650b2cf670d3c84cf640a7e8d8c3dd2c39b2046))


### Bug Fixes

* use only Apple Silicon DMG for appcast generation ([03a5455](https://github.com/alfonsobries/fluent-app/commit/03a545521eaa12f5f1c3e487f59ac2d98979f97b))
* use printf instead of echo for Sparkle key file ([f95a98f](https://github.com/alfonsobries/fluent-app/commit/f95a98fbd6336a564eaf96f53e59b34e437417f3))

## [1.4.1](https://github.com/alfonsobries/fluent-app/compare/v1.4.0...v1.4.1) (2026-04-04)


### Bug Fixes

* use temp file for Sparkle private key in CI ([56a22ff](https://github.com/alfonsobries/fluent-app/commit/56a22ff1fc338269b5322e631cf214161dc35a64))

## [1.4.0](https://github.com/alfonsobries/fluent-app/compare/v1.3.2...v1.4.0) (2026-04-04)


### Features

* add Sparkle auto-update support ([5a7d087](https://github.com/alfonsobries/fluent-app/commit/5a7d087d064f04ce31444239505a00d717651b1c))
* add Sparkle auto-update support ([d0529fd](https://github.com/alfonsobries/fluent-app/commit/d0529fdda993722d07e6d000b346169ec38ea465))

## [1.3.2](https://github.com/alfonsobries/fluent-app/compare/v1.3.1...v1.3.2) (2026-04-04)


### Bug Fixes

* add --repo flag and actions permission to release-please trigger ([aeb24d6](https://github.com/alfonsobries/fluent-app/commit/aeb24d608d68343e0e012e95617bbdfb3f4f4c6c))
* build both architectures on macos-14 ARM runner ([0cb346a](https://github.com/alfonsobries/fluent-app/commit/0cb346a8d5d0b84bbbcb1a9867a72e1b52415f4a))
* spinner rotation on its own center axis ([f158dbf](https://github.com/alfonsobries/fluent-app/commit/f158dbf68820f4eb658bff8fc5159199b6a77648))

## [1.3.1](https://github.com/alfonsobries/fluent-app/compare/v1.3.0...v1.3.1) (2026-04-04)


### Bug Fixes

* streamline release flow so site links directly to DMGs ([a0fe057](https://github.com/alfonsobries/fluent-app/commit/a0fe05705776eba2ed8183af1c81fd53d7492994))

## [1.3.0](https://github.com/alfonsobries/fluent-app/compare/v1.2.0...v1.3.0) (2026-04-04)


### Features

* add website demo video ([16d9766](https://github.com/alfonsobries/fluent-app/commit/16d976600fe7a459be428e9406871dfc463bfebd))
* harden app for public release ([b55f350](https://github.com/alfonsobries/fluent-app/commit/b55f3500d0027676ea85cbe3afe81550f5cec4ba))
* polish demo site and hud spinner ([dcd8b67](https://github.com/alfonsobries/fluent-app/commit/dcd8b676cd45d105a8faa5aa70034c226e961d87))
* refresh branding and website release flow ([1d216ec](https://github.com/alfonsobries/fluent-app/commit/1d216ecec9ebae3ce3bfd5c197a9e497654e5718))
* simplify website messaging ([9aada90](https://github.com/alfonsobries/fluent-app/commit/9aada9011062ee6d5119e112d7ae518d1682deec))


### Bug Fixes

* make coverage script portable in ci ([03e6c33](https://github.com/alfonsobries/fluent-app/commit/03e6c338315b8e995a332f7c43a870efabfc4734))
* make release workflow dispatchable ([2744be6](https://github.com/alfonsobries/fluent-app/commit/2744be6a43ad2ed76ce6c397d47200926904e718))
* polish release ui and feedback flows ([e05c120](https://github.com/alfonsobries/fluent-app/commit/e05c120d56502f9198c7dbd56b3dbe8ea3a1bed3))
* stabilize coverage checks in ci ([bbd1cb5](https://github.com/alfonsobries/fluent-app/commit/bbd1cb55128370c779af4f7dba9c3d4d747f9b73))

## [1.2.0](https://github.com/alfonsobries/fluent-app/compare/v1.1.0...v1.2.0) (2026-01-25)


### Features

* add reset to defaults button for shortcut actions ([b366e4e](https://github.com/alfonsobries/fluent-app/commit/b366e4e5acf81896cc03e3da4703d5dddfd40e78))
* add reset to defaults button for shortcut actions ([bbe480b](https://github.com/alfonsobries/fluent-app/commit/bbe480b44bbf501c8806a9f76408e26a832d19eb))

## [1.1.0](https://github.com/alfonsobries/fluent-app/compare/v1.0.0...v1.1.0) (2026-01-24)


### Features

* add automatic releases with release-please ([a1e5951](https://github.com/alfonsobries/fluent-app/commit/a1e5951ccc4ba7c85d87799f260a0066c1006702))

## [1.0.0](https://github.com/alfonsobries/fluent-app/releases/tag/v1.0.0) (2024-01-01)

### Features

* Initial release of Fluent App
* macOS menu bar application for AI-powered text processing
* Support for multiple AI providers (OpenAI, Anthropic, Google, xAI)
* Global hotkey support
* Accessibility integration
