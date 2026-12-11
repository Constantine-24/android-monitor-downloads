# Android Monitor

Turn an Android tablet into a second display for your Apple Silicon Mac. Connect over USB or use Wi-Fi after pairing.

[Download the signed and notarized DMG](https://github.com/Constantine-24/android-monitor-downloads/releases/download/v0.6.0/AndroidMonitor-0.6.0-macOS-arm64.dmg) · [Setup website](https://constantine-24.github.io/android-monitor-downloads/) · [Release notes and checksum](https://github.com/Constantine-24/android-monitor-downloads/releases/tag/v0.6.0)

![Illustration of the same desktop extending across a laptop and tablet](assets/extended-display.jpg)

## Install

1. Open the DMG, drag **Android Monitor** into **Applications**, and launch it. Grant Screen Recording when prompted.
2. Connect an unlocked Android tablet with USB debugging enabled. Approve the Mac on the tablet when prompted.
3. With the DMG mounted, run `"/Volumes/Android Monitor/Setup/setup-tablet.sh"` in Terminal to install the receiver. Run it again if the authorization prompt interrupted setup.

The DMG includes the matching Android receiver and ADB. Wi-Fi setup requires one authorized USB pairing. See the [setup website](https://constantine-24.github.io/android-monitor-downloads/) for details.

The 0.6.0 preview requires an Apple Silicon Mac with macOS 14 or later and an Android 11 or later tablet. Compatibility varies by macOS and tablet hardware. Physical testing confirmed USB authorization and display startup on a clean Mac without standalone ADB.
