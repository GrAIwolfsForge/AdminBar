# Changelog

All notable changes to **AdminBar** are documented in this file.

## [0.7.1] - 2026-12-30
### Changed
- Improved contrast and readability across theme changes, especially in Light Mode (including monochrome `Segoe UI Symbol` rendering for the Restart icon and updated theme icon brushes).

## [0.7.0]
### Added
- Added AI Assistant integration supporting URLs or executable paths, including target validation after updates.

## [0.6.5]
### Added
- Added detection for non-upgradable app updates and JSON snapshot storage under `%AppData%\GrAIwolf's Forge\AdminBar\` (14-day retention).

## [0.6.3]
### Fixed
- Bug fixes around button locking and minor visual refinements.

## [0.6.2]
### Changed
- Shutdown and Restart buttons switch text color after 50% hold progress.

## [0.6.1]
### Added
- Added theme selection (System/Windows default, Light, Dark, OLED) with live preview.
### Changed
- Updated configuration storage path to `%AppData%\GrAIwolf's Forge\AdminBar\`.

## [0.6.0]
### Changed
- Populated Settings tabs (`General`, `Functions`, `About`), added a live opacity slider, and implemented Cancel behavior.

## [0.5.0]
### Added
- Created the Settings window with `APP UPGRADE` refresh interval selection (checkbox and hours), styled to match the main window.

## [0.4.1]
### Added
- Added tooltips styled for Dark Mode.

## [0.4.0]
### Changed
- Decoupled button labels from hardcoded strings to lay the groundwork for localization files, with English as the primary language.

## [0.3.2]
### Added
- Added `RAM FLUSH` with matching assignments and clearer code comments.
### Removed
- Removed `WIN UPDATE` as obsolete.

## [0.3.1]
### Added
- Added a 2-hour timer for `App Upgrade` checks and a 10-second delay after the initial check before switching to the action state.
### Changed
- Extended and hardened `Deep Clean`, added forced Windows Update cache clearing, and applied minor cosmetic tweaks.

## [0.3.0]
### Changed
- Switched layout to `WrapPanel` for responsive button arrangements (`1x9`, `3x3`, `2x5`).
### Added
- Added a close button.
### Fixed
- Fixed error handling and false positives when closing the console window.

## [0.2.0]
### Added
- Added button locking during active operations, press feedback, icons, font size `12`, and colored emojis.

## [0.1.0]
### Added
- Initial implementation of cleanup actions, app upgrades, Windows utilities, and hold-to-fill bars for Shutdown and Restart.
