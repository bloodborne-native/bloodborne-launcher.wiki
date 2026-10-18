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
This counts completed stages, not estimated development time. Character previews and save editing remain planned. Local trophy tracking is included
since 0.7.0.
Documentation describes development main.

The launcher checks stable app releases on GitHub. See [New-version
notifications](Updates) for automatic checks, the release banner and manual checks.

[App 0.7.0](https://github.com/bloodborne-native/bloodborne-mac/releases/tag/v0.7.0) fixes the stretched
geometry (vertex explosions), missing walls, black sky and objects popping in after playing
for a while, and adds local trophy
tracking to the launcher. [App 0.6.0](https://github.com/bloodborne-native/bloodborne-mac/releases/tag/v0.6.0)
introduced the launcher, profiles/saves and changelog notices.
