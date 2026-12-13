# Epoch Flip Clock screensaver

macOS `.saver` bundle. `EpochFlipClock.m` (ObjC `ScreenSaverView`) hosts a `WKWebView` that loads `Webview/index.html`; the flip clock is plain HTML/CSS/JS. Target: macOS 27, arm64 only, ad-hoc signed.

## Build

`xcode-select` points to CommandLineTools on this Mac → prefix `DEVELOPER_DIR`, leave `xcode-select` alone. `-derivedDataPath` fails without `-scheme` (no shared scheme) → use `SYMROOT`/`OBJROOT`, output in scratch space:

```sh
S=<scratch dir>
DEVELOPER_DIR=/Applications/Xcode.app/Contents/Developer xcodebuild \
  -project "Epoch Flip Clock.xcodeproj" -configuration Release \
  SYMROOT=$S/sym OBJROOT=$S/obj build
```

Pass = `BUILD SUCCEEDED`, zero warnings. Check: `codesign -dv` → `Signature=adhoc`; `lipo -archs` → `arm64`. Unsigned arm64 bundle will not load → keep `CODE_SIGN_IDENTITY = "-"`.

## Install / test

- `cp` is aliased to `cp -i` → use `command cp -R "$S/sym/Release/Epoch Flip Clock.saver" ~/Library/Screen\ Savers/`.
- `killall legacyScreenSaver` after every reinstall: host process caches the loaded bundle, so skipping it tests the old build.
- `log` is shadowed in zsh → use `/usr/bin/log stream ...`.
- JS timers run in `com.apple.WebKit.WebContent`, not `legacyScreenSaver` → check that process for leaked CPU after the saver stops.
- `killall legacyScreenSaver` → `WallpaperAgent` respawns host, starts + invalidates an Epoch instance within ~15 ms, page never closes → one orphan `WebContent` at ~5% CPU (occlusion SPI off, so WebKit no longer suspends it). Another kill makes a new orphan. Ignore its PID in CPU check (note `WebContent` PIDs before starting saver); log out to clear. Normal saver stop closes page correctly.
- Password required on wake (user setting) → saver keeps running behind unlock prompt; stop happens only after unlock. Time CPU check from `-[ScreenSaverDaemon _screenSaverStop] | enter` in `loginwindow` log, not from mouse movement.
- Computer use needs Accessibility permission; on macOS 27 the list is System Settings > Privacy & Security > "Device Control and Data Access".

## Known workaround: WebKit occlusion

macOS 27 host reports saver window occluded → WebKit suspends `WebContent` ~3 s after load → grey screen. Fix: `EpochFlipClock.m` sets private SPI `windowOcclusionDetectionEnabled = NO` via KVC (resolves to `_setWindowOcclusionDetectionEnabled:`). SPI removed in future macOS → KVC throws `NSUndefinedKeyException` at init. Log signs: `isViewVisible(): ... window occluded 1`, `ProcessThrottler::sendPrepareToSuspendIPC`.

## Later: native port (no WebKit)

Replace `WKWebView` + `Webview/` with Core Animation in ObjC (~200 lines). Removes SPI, `WebContent` process, suspend risk.

- Spec source: `Webview/index.js`, `Webview/index.css`.
- 10 cards, centred, black bg. Card 7% × 11% of view width, gap 0.25%, corner radius 0.4%, flap bg `rgb(12,12,12)`.
- Digits: system font weight 200 (UltraLight), size 9% width, `#e1e1e1`, tabular figures.
- Per card 4 layers: static top/bottom halves + top/bottom flip; parent `m34` perspective.
- Flip: top flap 0→-90° `rotateX`, 300 ms ease-in, fades to black; then bottom flap 90→0°, 150 ms ease-out, from `rgb(30,30,30)` / white text.
- Every 1 s: changed digits flip after random 0–400 ms delay; last digit no delay.
- Drive from `animateOneFrame` with `animationTimeInterval = 1` (now `animateOneFrame` only calls `stopAnimation`; JS timer drives clock).
- Remove `Webview` folder + WebKit link from `project.pbxproj`; Options sheet + display selection unchanged.
- Verify: compare flip frames old vs new; run ≥60 s full screen.
