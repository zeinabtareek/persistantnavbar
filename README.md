# Sticky Tabs · Persistent Bottom Navigation in Flutter

**Open a details screen from Home without losing the bottom navigation.** This demo shows how to keep the tab bar in the app shell while a tab pushes its own pages.

![Illustration: the same tab bar appears on the Home tab and its nested details screen](./assets/persistent-nav-flow.svg)

*Illustration of the navigation pattern, not an app screenshot.*

## What to try

1. Enter the app and open **Home**.
2. Tap **Click 1** to open the nested details screen. It isn't a bottom-bar destination; it is pushed from inside Home's navigator.
3. Use **Back** to return to Home or tap a different bottom tab. Tapping the active tab again is configured to pop its nested screens.

## How it works

The [tab shell](./lib/screens/bottom_nav_bar/screens/bottom_nav_bar_screen.dart) owns the bar and four destinations: Messages, Home, Contact Us, and More. The [Home screen](./lib/screens/home_screen/home_screen.dart) pushes a child page with its own tab context, so it doesn't replace the shell. The demo keeps tab state; it is also configured to hide the bar while the keyboard is up.

## Run the demo

This is a legacy Flutter demo using [`persistent_bottom_nav_bar` 5.0.2](https://pub.dev/packages/persistent_bottom_nav_bar/versions/5.0.2), not a new navigation library. The checked-in SDK range is Dart **2.18.6 to below 3.0**. Use a compatible Flutter version.

```bash
flutter pub get
flutter run
```

The navigation flow was reviewed from source; runtime compatibility with current Flutter was not verified.
