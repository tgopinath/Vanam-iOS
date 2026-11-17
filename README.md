# Vanam for iPhone

A native SwiftUI shell (WKWebView, iOS 17+) around the live web app at https://vanam-app.vercel.app, generated from the
[Kolam iOS shell template](https://github.com/tgopinath/kolam-design-system/tree/main/ios/shell-template).
Inside this app the page switches to Apple's Human Interface Guidelines look (Kolam iOS kit: large titles,
Liquid Glass tab bar, back + centred title, sheets, haptics); in Safari or any other browser it keeps its Kolam look.
Web app source: https://github.com/tgopinath/animal-pals

<img src="screenshots/discover.jpg" width="200" alt="Discover"> <img src="screenshots/tree-of-life.jpg" width="200" alt="Tree of life"> <img src="screenshots/games.jpg" width="200" alt="Games"> <img src="screenshots/saved.jpg" width="200" alt="Saved"> <img src="screenshots/animal.jpg" width="200" alt="Animal"> 

## Run it

```sh
xcodebuild -project *.xcodeproj -scheme $(basename *.xcodeproj .xcodeproj) \
  -destination 'platform=iOS Simulator,name=iPhone 17 Pro' -derivedDataPath build CODE_SIGNING_ALLOWED=NO build
```

Then install `build/Build/Products/Debug-iphonesimulator/*.app` with `xcrun simctl install booted …`.
Debug builds accept `-KolamStartURL "<url>"` on `simctl launch` to open another route.
Installing on other people's iPhones needs TestFlight or the App Store (Apple Developer Program).

The bundle id stays `com.gopinath.ZoorassicPark` (the app was called Zoorassic Park before), so this build replaces the older ZoorassicPark-iOS shell on a device instead of installing a second app.
