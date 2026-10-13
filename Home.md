# Bloodborne launcher

The independent launcher for [bloodborne-native](https://github.com/bloodborne-native).
macOS game integration works today; Windows and Linux integration are planned.
Its source is maintained in [bloodborne-launcher](https://github.com/bloodborne-native/bloodborne-launcher)
and bundled in the [bloodborne-mac](https://github.com/bloodborne-native/bloodborne-mac) app.

## Player guides

- [Profiles and saves](Profiles-and-saves): first setup, selecting profiles, backups and deletion.
- [Settings](Settings): where launcher and game settings belong.
- [Launcher lifecycle](Launcher-lifecycle): optional hiding during gameplay, tray actions and logs.

## Development

- [Save manager design and roadmap](Save-manager).
- [Credits and licenses](Credits-and-licenses).
- [Build instructions and conventions](https://github.com/bloodborne-native/bloodborne-launcher#readme).
- [macOS app installation](https://github.com/bloodborne-native/bloodborne-mac/wiki/Installation).
- [Runtime stability](https://github.com/bloodborne-native/bloodborne-runtime/wiki/Stability).

Save-manager stages completed: **1/4 (25%)** `█████░░░░░░░░░░░░░░░`
This counts completed stages, not estimated development time. Character previews and save editing remain planned. Local trophy tracking is implemented
on development main after 0.6.0; the release still shows the trophy development badge.
Documentation describes development main.

The launcher in 0.6.0 checks stable app releases on GitHub. See [New-version
notifications](Updates) for automatic checks, the release banner and manual checks.

[App 0.6.0](https://github.com/bloodborne-native/bloodborne-mac/releases/tag/v0.6.0) is published with the new launcher, profiles/saves, changelog notices
and accepted runtime fixes. Release CI passed; its Apple Silicon DMG is available.
