  # Changelog

## 0.1.4

* iOS: fixed the Swift plugin's libpag calls to use the names Swift imports from the libpag 4.5.x headers (`PAGFile.load`,
  `PAGImage.fromCGImage`, `PAGSurface.fromCVPixelBuffer`, `PAGFont.registerFont`, `getLayersByName`,
  `getLayersByEditableIndex`, the `PAGScaleMode` constants); the previous names did not compile. The PAG pixel buffer is now
  also OpenGL ES compatible, which libpag's iOS renderer needs.
* iOS: the podspec version now matches the package version.
* CI: a GitHub Actions workflow builds the example app for iOS on macOS (device release without code signing, and simulator
  debug).
* README: Android and iOS are both listed as supported platforms; corrected the iOS PAG renderer (a GPU-backed
  `CVPixelBuffer`, not Metal).

## 0.1.3

* README: added a demo GIF of the example app (recorded on an Android phone) and a status note that iOS has not been compiled
  or run yet and is the next priority. Documentation only; no API or behaviour change.

## 0.1.2

* README: added a "Sample gifts and browser preview" section with links to sample SVGA files and a browser preview, and a short
  maintainer attribution. Documentation only; no API or behaviour change.

## 0.1.1

* Removed old brand name from docs, example app and native ids (Android package and iOS bundle id are now `com.giftplayer.*`).

## 0.1.0

First release of `gift_player_flutter`: play SVGA, GIF, WebP and PAG gifts on Android and iOS.

* SVGA 1.x / 2.x (parsed and drawn in Dart: shapes, mattes, clip paths, text and image replacement), GIF, animated and static WebP
  (platform codec), PAG (native libpag 4.5.85 rendered into a Flutter texture).
* `GiftPlayer`, `GiftQueue`, `AssetCache`, resolvers, `preload`, typed errors, events.
* Widgets: `GiftPlayerView`, `GiftPlayerSurface`, `GiftQueueController`.
* **Disk cache** for gifts fetched over HTTP(S): `GiftDiskCache` (default 100 MB, 7 days, LRU), on by default;
  `GiftPlayer.setDiskCache` / `getDiskCache`. A gift seen before is not downloaded again after the app restarts. Files are stored
  only after they loaded successfully; a stored copy that no longer parses is replaced by a fresh download.
* **One shared HTTP client** for all downloads, so consecutive gifts reuse the open connection. Aborting cancels only that request.
  20 s connect timeout and 30 s read timeout.
* **SVGA parsing off the UI thread from 4 KB**. GIF, WebP and PAG are recognised from their header and do not start an isolate.

Known limitation: the iOS plugin has not been compiled or run on a device yet (Android has: SVGA, GIF, WebP and PAG play on a real phone).
