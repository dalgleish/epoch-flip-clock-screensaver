# Epoch Flip Clock
Unix [epoch](https://en.wikipedia.org/wiki/Unix_time) flip clock macOS screensaver

![Epoch Flip Clock Screenshot](https://raw.githubusercontent.com/chrstphrknwtn/epoch-flip-clock/master/epochFlipClock.png)

## Install
Download [`Epock Flip Clock.saver`](https://github.com/chrstphrknwtn/epoch-flip-clock-screensaver/releases/download/0.0.5/Epoch.Flip.Clock.0.0.5.saver.zip)

## Build from source
Requires Xcode 27 and macOS 27 (Apple silicon).

```sh
xcodebuild -project "Epoch Flip Clock.xcodeproj" -configuration Release SYMROOT="$PWD/build" build
cp -R "build/Release/Epoch Flip Clock.saver" ~/Library/Screen\ Savers/
killall legacyScreenSaver 2>/dev/null
```

The build is ad-hoc signed, so it runs on the Mac that built it.

## Related
- [Grid Clock Screensaver](https://github.com/chrstphrknwtn/grid-clock-screensaver)
- [Word Clock Screensaver](https://github.com/chrstphrknwtn/word-clock-screensaver)
