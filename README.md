# STARRY Name Card

**A free community project by [STARRY Solutions](https://starrymm.com/).**

Save a physical business card as front and optional back photos, with a name and position you enter yourself. Your cards stay on your device by default, so you can find them without an internet connection.

[Project website](https://cards.starrymm.com/) · [Mobile privacy policy](https://cards.starrymm.com/mobile-privacy.html)

![STARRY Name Card website with the Jan Jan sample card](docs/screenshots/name-card-intro.jpg)

## What the mobile app does

- **Capture:** Take the front photo and, if needed, the back. The app saves the area inside the card frame, not to your camera roll. It does not use OCR.
- **Find and edit:** Browse by initial, search by name or position, and edit card details or photos. Keeping an earlier version is optional; version history stays on the device.
- **Export:** Save your current card photos as a ZIP.
- **Back up if you choose:** Connect your own Google account to back up and restore current cards. The Android test build lets you open the backup folder in My Drive. Signing in alone does not upload cards, and STARRY does not host your card data.

![Website overview: capture both sides, add two details, and keep cards offline](docs/screenshots/name-card-features.jpg)

*Images show the current project website, not screenshots of the native app.*

## Availability and source

| Platform | Status |
| --- | --- |
| Android | Private QA testing. Not publicly available on Google Play. |
| iOS | No public App Store release yet. |
| Web | The [public website](https://cards.starrymm.com/) introduces the app. It does not scan cards or store them. |

The native mobile source has **not yet been pushed to this branch**. The current repository files contain the earlier browser prototype, which is not what runs at the public website. To build or inspect that prototype, use the [original instructions at this revision](https://github.com/ChanMyaeLwin/starry-name-cards/blob/26fb369ecf7c817904e0b74be3736633f1ec00bf/README.md).

## Contributing and license

See [Contributing](CONTRIBUTING.md), [Code of Conduct](CODE_OF_CONDUCT.md), and [Security](SECURITY.md). The public repository code is available under the [MIT License](LICENSE).
