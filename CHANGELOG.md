# Changelog

## 1.2.1

- Works with the December 2026 game update (Steam build 27109489). Earlier game builds are no longer supported.

## 1.2.0

- Fixed the other booster keys changing the battle speed while Turbo Mode was off.
- Turbo Mode now takes effect reliably at the start of every battle.
- Much lower CPU use: in the background, in battles with Supercharge on, and for cutscene detection.
- New `AllowUnknownExecutable` option in the INI to keep using the mod after a game update. A built-in safety check keeps the mod idle if the game's code changed.
- Clearer log messages, including what to do after a game update.

## 1.1.2

- F4 now cycles Off, Auto-Battle, Auto-Battle and Complete.
- Complete mode advances battle results automatically, with an Auto+ icon and 100ms confirm interval.
- Uses the normal result-screen handler and pauses for menus, cutscenes and loss of focus.
- Existing Auto-Battle preferences are preserved.
- Auto-Complete suggestion: StarsongCD.

## 1.0.1

- Fixed booster icons staying hidden after battles: a retained battle-sequencer widget is no longer treated as a pause menu.
- Actual pause menus, battle results and cutscenes still hide the icons.
- Added the F1–F5 demo.
- Recommend setting the game's own battle speed to 1x when using Turbo Mode.


## 1.0.0

Initial public release under the MIT License.

- Turbo Mode (1x/2x/4x), Supercharge, Encounter Rate, Auto-Battle and full HUD toggle.
- Native in-game badges support exclusive fullscreen and fixed inactive slots.
- Icons hide on title/pause menus, battle results and detected cutscenes.
- Consistent x2/x4 artwork and reduced battle overhead.
- Files use resonance_boosters; legacy settings can be migrated.
