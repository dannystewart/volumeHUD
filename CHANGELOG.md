# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog], and this project adheres to [Semantic Versioning].

## [Unreleased]

## [4.1.0] (2026-12-14)

### Added

- Restores the relative HUD positioning option from before version 4.0.
- Adds the volumeHUD version number to the main window's titlebar.

### Fixed

- Fixes an issue where granting permissions in System Settings while the app was running did not enable media key interception until the app was relaunched.

## [4.0.1] (2026-11-04)

### Changed

- Slightly reduces the size of the speaker icon for the Modern Glass appearance.

### Fixed

- Fixes the Settings window so it always opens in the center of the screen.

## [4.0.0] (2026-11-01)

### New Modern HUD Option

**Version 4.0 adds a new Modern HUD option with Liquid Glass.**

My goal with volumeHUD has always been to restore the classic UI, not invent a new one. What reinforced that decision is that even Xcode's status notifications maintained the same UI as the original volume HUD more than a year after macOS changed it.

However, Apple recently refreshed that design, giving me a glimpse into an alternate universe where they hadn't lost their minds and moved it to the corner of the screen. Now I had an official Apple template to work from.

The new HUD is precisely matched to Xcode's, which is very similar in size and layout, just rendered using modern glass elements. It uses slightly softer colors, rounder corners, and a new entry/exit animation with scale, blur, and fade.

The Classic HUD design is still available in Settings (accessed by opening the app a second time).

### Other Improvements

- A new icon, done properly this time with modern styling and separate elements for the speaker and bars.
- The main window is now a traditional macOS Settings window with a more native style and layout.

### Removed

- The relative HUD position has been removed. Apple always used absolute positioning, and if I'd realized that sooner the app never would have had relative positioning to begin with. The UI update is a good time to finally remove it.

## [3.3.4] (2026-10-02)

### Removed

- Drops the heuristic that silently absorbed volume changes when macOS mapped them to a different physical volume level. Previously, hardware quantization was tolerated up to a small plateau, but that heuristic was masking real failures and it made volume tracking harder to reason about. Requests are now applied directly without second-guessing quantization boundaries. This should finally conclude the recent saga of hardware quantization fixes.

### Fixed

- Fixes a resource leak where event taps weren't fully torn down when monitoring stopped.
- Prevents starting duplicate event taps. Both the brightness and volume monitors now bail out of `startEventTap` if a tap is already installed.

## [3.3.3] (2026-08-23)

### Fixed

- Improves volume control reliability for USB audio devices with uneven hardware volume steps.

## [3.3.2] (2026-07-24)

### Added

- Adds hardware-quantized volume control state tracking to correctly handle audio devices where multiple requested volume steps map to the same physical output level, preventing interception from being disabled prematurely.

### Changed

- Simplifies login item registration by switching to `SMAppService`, removing the need for a separate helper application.

## [3.3.1] (2026-03-23)

### Fixed

- Fixes spurious HUD activations by using keypress heuristics to distinguish when a change is user-initiated. This was already in place for brightness but is now used for volume too, which should stop changes made by the system or third-party applications from triggering the HUD.

## [3.3.0] (2026-03-11)

### Fixed

- Fixes mute behavior to match native macOS handling, automatically enabling system-level mute when volume reaches zero and unmuting when it goes above.
- Fixes display selection on multi-monitor setups to use the primary display (menu bar display) instead of being hardcoded to always use the built-in display when "HUD Follows Mouse" is not enabled.

## [3.2.0] (2026-02-25)

### Added

- Adds audible feedback sound when changing volume with Shift key modifier. It matches system behavior and respects the system preference for "Play feedback when volume is changed." If that preference is disabled, holding Shift plays the audible feedback, and if it's enabled, holding Shift silences it.

### Fixed

- Fixes hidden window blocking clicks for Show Desktop in Mission Control / Exposé by setting explicit zero-size frame constraint. Thanks to [@usagimaru](https://github.com/usagimaru) for the fix and [@jg22](https://github.com/jg22) for his patience before it was finally found.

## [3.1.1] (2026-01-04)

### Changed

- Adds build number to the About window, accessible by clicking the version number text to alternate between version and build.

### Fixed

- Adds another fix for HUD window interaction with Mission Control and Show Desktop by removing `.stationary` window behavior.

## [3.1.0] (2026-01-04)

### Added

- **Light mode support:** The HUD now uses Apple's standard primary colors and no longer defaults to dark mode. Dark mode should look identical, but the HUD should look less out of place on light mode now.

## [3.0.3] (2025-12-05)

### Changed

- Changed the volume icon when at 0% to match the icon when muted (speaker with slash). Previously this was the speaker with no waves, meant to make a distinction between "turned down" and "muted," but since these are functionally the same, I think it's better to be clear.

## [3.0.2] (2025-11-26)

### Fixed

- Reduces HUD fade from 0.2s to 0.11s to more closely match the old pre-`NSAnimationContext` animation. Yes, I'm OCD enough to do a whole new point release for this. No, I'm not sorry.

## [3.0.1] (2025-11-26)

### Fixed

In the noble tradition of all software development, I discovered a bug five minutes after releasing 3.0.0. Adding `.transient` to the window collection behaviors broke the fade out animation when the HUD disappeared. This switches to `NSAnimationContext` to restore compatibility.

P.S. volumeHUD hides the system HUD now. Pretend this is still 3.0.0.

## [3.0.0] (2025-11-26)

### Added

- **volumeHUD now hides the system HUD!**
- The app checks to make sure volume or brightness has actually changed after a key press is detected; if not, it stops intercepting those keys until it detects a device change or the app is restarted, to ensure you're not prevented from changing the volume or brightness if it doesn't work on your system.

### Fixed

- Adds `.transient` to the window collection behavior to avoid blocking interaction with Exposé features like Show Desktop.
- Makes the startup check more robust to prevent "volumeHUD has started" notification from occurring on startup/login.

## [2.3.1] (2025-11-01)

### Removed

- Removes Option+Shift fine-grained control for brightness. I didn't consider the fact that macOS doesn't even natively support this for brightness adjustments, and attempting to implement it caused significant issues with ambient light detection and other false positives. Option+Shift for volume control remains unchanged and fully functional.

## [2.3.0] (2025-11-01)

### Added

- Adds relative HUD position setting, so people can choose between percentage-based distance from the bottom (the app's original behavior) and absolute pixel positioning (Apple's default behavior).

### Changed

- Replaces the About view layout with a new two-column design to make room for settings without feeling cramped.
- Reverts the change to absolute positioning by default and now uses relative positioning again (the pre-2.2.0 behavior). Apple-style absolute positioning is now optional via Settings.

### Fixed

- Fixes an issue with Option+Shift for brightness control where the keypress state persisted after keys were released. This caused brightness to detect changes in 1/64th increments which significantly increased false positives from ambient light changes and other external factors.

## [2.2.0] (2025-10-29)

### Added

- Adds fine-grained brightness and volume control by holding Option+Shift to adjust with 64-step precision, matching prior macOS behavior. (Thanks to  SamusAranX and claire9318054 for requesting this!)
- Adds a new app icon using Icon Composer, replacing the legacy asset catalog approach.

### Changed

- Adjusts HUD placement to ignore the Dock and menu bar for consistency, and repositions it to 140px from the bottom to match the prior macOS appearance. (Big thanks to SamusAranX for pointing out the inconsistencies here!)

### Fixed

- Fixes slight inconsistency in window dimensions between HUDController and HUDView. (No visual change.)
- Fixes HUD window level to prevent blocking system features like Exposé and Show Desktop while maintaining proper display hierarchy. (Thanks to usagimaru for reporting this!)

## [2.1.0] (2025-10-17)

### Added

- Adds a user preference for which screen the volume HUD should appear on.

### Changed

- Reverts the default HUD position back to the primary display (the pre-2.0.2 behavior), but now with an option so you can choose which you prefer.

## [2.0.2] (2025-10-05)

### Added

- The volume HUD now shows on the screen with the mouse cursor instead of always using the main display. The brightness HUD always shows on the built-in screen since that's what it controls.

## [2.0.1] (2025-10-05)

### Added

- Adds dual-tap monitoring system for improved brightness key detection reliability using both session-level and HID-level event monitoring.
- Adds automatic restart of event monitoring when display configuration changes are detected.

### Changed

- Improves display targeting by focusing on the *built-in* display rather than *main* display for consistent brightness control.
- Improves HUD positioning for multi-display setups by prioritizing the built-in display and respecting the menu bar and Dock areas.
- Increases display configuration change debounce from 100ms to 500ms for better handling of rapid changes during lid operations.

### Fixed

- Fixes potentially duplicated HUD displays by adding 50ms deduplication window when multiple event taps fire simultaneously.
- Fixes monitoring reliability by adding automatic recovery when event tap becomes disabled and removing early exit conditions that prevented recovery.

## [2.0.0] (2025-10-04)

### Added

- **Brightness:** The app now supports brightness! The brightness HUD is off by default (the app is volumeHUD, after all) but can be enabled from the new About window. It should only appear for user-initiated changes, not automatic triggers like ambient light or battery power.
- **Open at Login:** You can now set it to open at login from directly from the app.
- **Interface:** A new About window now provides controls for the brightness HUD and opening at login, as well as a proper quit button. Clicking the startup notification will now open the About window (as will relaunching the app).
- **Update Check:** Adds a simple automatic update check using the GitHub API, showing a small link on the About screen when an update is available. I hesitated to add network access, but it's just one anonymous call to GitHub, failing silently if it can't connect. No nag, no automatic download.

### Changed

- **Notifications:** Now notifies on startup rather than quit, but only when run manually (not as a login item). I've found it helpful to be sure you've launched an app that's otherwise transparent. Notifications remain completely optional.

### Fixed

- Now runs as a proper background agent, which should prevent it from temporarily appearing in the Dock or stealing window focus on launch.
- Detects when another instance of the app is already running from another location, preventing accidentally opening multiple copies at once.
- Fixes detection of Accessibility permissions. The app has always been designed to work without permissions but it turns out I was doing too good a job, as it always assumed it didn't have them and never asked. It should now request them properly on first launch. (See known issues below.)

### Removed

- Removes quit-on-relaunch behavior and the quit notification.
- Removes App Sandbox restrictions due to brightness functionality. I tried to avoid it, but brightness detection was too unreliable without private frameworks.

### Notes and Known Issues

- Brightness detection *may* be slightly less reliable than volume, especially for ambient light detection and switching to battery, but it should be accounting for all that. It's been working well for me with no issues, but should be considered experimental (another reason it's off by default).
- Brightness detection only supports built-in displays. Supporting external displays seems like a nightmare with DDC/CI variability, private APIs, event handling, supporting random USB/Thunderbolt docks, and other things that aren't fun. If you'd like to help, PRs are welcome!
- If you had the app installed previously and want to be able to use key presses to track volume and brightness when at min/max, you will likely have to grant it Accessibility permissions manually (or remove it from the list so it can ask properly).

## [1.2.6] (2025-09-28)

### Changed

- Replaces event-based listeners with direct polling for audio device changes. This should be much more reliable and significantly reduce the risk of thread-based crashes when changing output device.

## [1.2.5] (2025-09-28)

### Fixed

- Fixes a crash caused by a threading issue in volume monitoring by ensuring proper main queue dispatch for audio device changes.

## [1.2.4] (2025-09-26)

### Changed

- Upgrades Swift version from 5.0 to 6.0 for newer language features and enhanced concurrency.
- Improves user notification messages to be more friendly and informative with clearer success messaging.

### Fixed

- Improves display monitoring robustness with comprehensive change detection, fallback timer mechanism for positioning issues, and enhanced observer cleanup to prevent memory leaks.
- Fixes thread safety issues in HUD cleanup operations by ensuring UI-related cleanup occurs on the main thread.
- Fixes potential threading issues in display configuration change handlers by executing on the main actor.

## [1.2.3] (2025-09-23)

### Added

- Adds automatic HUD repositioning when display configuration changes in multi-monitor setups.
- Adds structured logging framework to improve debugging capabilities and log management.

### Fixed

- Fixes redundant UI updates by tracking state changes and only updating when volume or mute status actually changes.
- Fixes volume key event handling with proper key code parsing and improved event monitoring cleanup.

## [1.2.2] (2025-09-22)

### Changed

- Simplifies volume key detection by removing redundant HID monitoring fallback code that was nonfunctional in sandboxed apps anyway.

### Fixed

- Fixes the HUD incorrectly triggering from non-volume media keys by restricting key detection to only activate at 0% and 100% volume boundaries and relying solely on volume change detection otherwise.

## [1.2.1] (2025-09-22)

### Fixed

- Fixes an issue where the app would no longer update the volume HUD after changing audio output devices.

## [1.2.0] (2025-09-21)

### Added

- Adds volume key detection when audio is at minimum or maximum levels, enabling HUD display even when system blocks volume changes.

### Changed

- Changes startup notification to only appear on first run instead of every app launch.
- Improves startup notification by including quit instructions.
- Improves accessibility permission error messages to be more user-friendly and accurate.

### Fixed

- Fixes quit notification text to use past tense ("volumeHUD quit" instead of "Quitting volumeHUD").

## [1.1.0] (2025-09-21)

### Added

- Adds toggle functionality where launching the app again terminates the running instance.
- Adds user notifications to inform users when the app starts and stops.

## [1.0.1] (2025-09-21)

### Changed

- Adjusted the icon change thresholds. Previously used an equal 25/50/75 split, which kept the silent icon for too long. Now it's only used for the first increment, with a balanced 33/66 split for the rest.

## [1.0] (2025-09-21)

Initial release.

<!-- Links -->
[Keep a Changelog]: https://keepachangelog.com/en/1.1.0/
[Semantic Versioning]: https://semver.org/spec/v2.0.0.html

<!-- Versions -->
[unreleased]: https://github.com/dannystewart/volumeHUD/compare/v4.1.0...HEAD
[4.1.0]: https://github.com/dannystewart/volumeHUD/compare/v4.0.1...v4.1.0
[4.0.1]: https://github.com/dannystewart/volumeHUD/compare/v4.0.0...v4.0.1
[4.0.0]: https://github.com/dannystewart/volumeHUD/compare/v3.3.4...v4.0.0
[3.3.4]: https://github.com/dannystewart/volumeHUD/compare/v3.3.3...v3.3.4
[3.3.3]: https://github.com/dannystewart/volumeHUD/compare/v3.3.2...v3.3.3
[3.3.2]: https://github.com/dannystewart/volumeHUD/compare/v3.3.1...v3.3.2
[3.3.1]: https://github.com/dannystewart/volumeHUD/compare/v3.3.0...v3.3.1
[3.3.0]: https://github.com/dannystewart/volumeHUD/compare/v3.2.0...v3.3.0
[3.2.0]: https://github.com/dannystewart/volumeHUD/compare/v3.1.1...v3.2.0
[3.1.1]: https://github.com/dannystewart/volumeHUD/compare/v3.1.0...v3.1.1
[3.1.0]: https://github.com/dannystewart/volumeHUD/compare/v3.0.3...v3.1.0
[3.0.3]: https://github.com/dannystewart/volumeHUD/compare/v3.0.2...v3.0.3
[3.0.2]: https://github.com/dannystewart/volumeHUD/compare/v3.0.1...v3.0.2
[3.0.1]: https://github.com/dannystewart/volumeHUD/compare/v3.0.0...v3.0.1
[3.0.0]: https://github.com/dannystewart/volumeHUD/compare/v2.3.1...v3.0.0
[2.3.1]: https://github.com/dannystewart/volumeHUD/compare/v2.3.0...v2.3.1
[2.3.0]: https://github.com/dannystewart/volumeHUD/compare/v2.2.0...v2.3.0
[2.2.0]: https://github.com/dannystewart/volumeHUD/compare/v2.1.0...v2.2.0
[2.1.0]: https://github.com/dannystewart/volumeHUD/compare/v2.0.2...v2.1.0
[2.0.2]: https://github.com/dannystewart/volumeHUD/compare/v2.0.1...v2.0.2
[2.0.1]: https://github.com/dannystewart/volumeHUD/compare/v2.0.0...v2.0.1
[2.0.0]: https://github.com/dannystewart/volumeHUD/compare/v1.2.6...v2.0.0
[1.2.6]: https://github.com/dannystewart/volumeHUD/compare/v1.2.5...v1.2.6
[1.2.5]: https://github.com/dannystewart/volumeHUD/compare/v1.2.4...v1.2.5
[1.2.4]: https://github.com/dannystewart/volumeHUD/compare/v1.2.3...v1.2.4
[1.2.3]: https://github.com/dannystewart/volumeHUD/compare/v1.2.2...v1.2.3
[1.2.2]: https://github.com/dannystewart/volumeHUD/compare/v1.2.1...v1.2.2
[1.2.1]: https://github.com/dannystewart/volumeHUD/compare/v1.2.0...v1.2.1
[1.2.0]: https://github.com/dannystewart/volumeHUD/compare/v1.1.0...v1.2.0
[1.1.0]: https://github.com/dannystewart/volumeHUD/compare/v1.0.1...v1.1.0
[1.0.1]: https://github.com/dannystewart/volumeHUD/releases/tag/v1.0...v1.0.1
[1.0]: https://github.com/dannystewart/volumeHUD/releases/tag/v1.0
