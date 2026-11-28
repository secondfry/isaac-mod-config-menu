# Runtime and compatibility

## Menu state and focus

### Fields

- `ControlsEnabled` — Menu control state. It is `false` while the menu is open.
- `CurrentCategory` — Cached category table.
- `CurrentOption` — Cached row table.
- `CurrentSubcategory` — Cached tab table.
- `IgnoreActiveEnemies` — Set `[entityType][variant] = true` to ignore an enemy variant. `[-1]` matches every
  variant of the type. Defaults include Potato Dummy.
- `IsVisible` — Boolean indicating that the menu is open. Check it before displaying overlapping UI or
  handling your own hotkey.

The menu refreshes `CurrentCategory`, `CurrentOption`, and `CurrentSubcategory` during navigation.
A missing entry reads as `nil`. Use `IsVisible` to check whether the menu is open.

### Methods

- `CloseConfigMenu()` — Closes, resets navigation, restores HUD and player controls, and saves. A closed menu
  stays closed.
- `GetCurrentFocus()` — Returns a new table with numeric `category` and `subcategory` indexes and an `option`
  index only when focus is in the rows. These are `MenuData` indexes.
- `GetIsPaused()` — Checks the game's paused state, Dead Sea Scrolls, and the `AwaitingTextInput` and
  `CustomConsoleOpen` globals.
- `OpenConfigMenu()` — Opens in a safe room and applies the configured HUD visibility. An unsafe room plays
  the error sound.
- `RoomIsSafe()` — Returns true for a cleared room without projectiles, bombs, or active non-friendly enemies
  outside the ignore list.
- `ToggleConfigMenu()` — Opens or closes using the functions above.
- `UpdateCurrentVars()` — Refreshes `CurrentCategory`, `CurrentSubcategory`, and `CurrentOption` from
  navigation.

EID checks `IsVisible` and `Config["Mod Config Menu"].HideHudInMenu` when rendering its overlay.
Andromeda and Mastema call `CloseConfigMenu()` when an achievement display takes over. See
[menu state][menu] and [navigation][nav].

YAMCM registers `modconfigmenu`, `modconfig`, `mcm`, and `mc` as case-insensitive console command
aliases for toggling the menu when the game dispatches `MC_EXECUTE_CMD`.

[menu]: ../scripts/menu.lua
[nav]: ../scripts/navigation.lua

## Configuration and saves

### Fields

- `Config` is the live configuration table. Typed settings use `Config[category][attribute]`.
- `ConfigDefault` holds defaults keyed the same way. Registering a typed setting writes its default.

`Config["Mod Config Menu"]` contains `HideHudInMenu` (true), `OpenMenuController` (right-stick
click), `OpenMenuKeyboard` (L), `ResetToDefault` (R), `ShowControls` (true), and
`SortAlphabetically` (true). The top-level `Config.LastBackPressed` and `Config.LastSelectPressed`
start at Escape and Enter.

`Config.General` mirrors `Announcer`, `ChargeBars`, and `HudOffset`, and sets `BigBooks` and
`Overlays` to true on load. Legacy top-level `BigBooks`, `ChargeBars`, `HudOffset`, and `Overlays`
redirect to `General` on both config tables and log a deprecation notice. See [config][config]
and the [built-in settings][built-in].

### Methods

- `GetSave()` returns the JSON encoding of the live `Config`.
- `LoadSave(jsonOrTable)` merges saved keys over defaults and fills remaining gaps from the old
  `Config`. It refreshes `General` from the game, replaces `Config`, and returns the replacement.
  Invalid JSON or a non-table input returns `nil`.

The menu loads at startup and on game start, including Continue. It saves on menu close, a new
run, a new floor while a game is running, and game exit. Save data belongs to the menu's mod in
the active save slot. Mods using raw rows manage their own persistence through `OnChange`.

[config]: ../scripts/config.lua
[built-in]: ../scripts/builtin.lua

## Input and names

### Fields

- `ControllerToString[button]` — Button label such as `A`, `DPAD LEFT`, or `RIGHT STICK`.
- `KeyboardToString[key]` — Label derived from the `Keyboard` enum, without `KEY_` and with spaces in place of
  underscores.

### Methods

- `ForceActionPressed(index, action, [value], [frames])` — Overrides the held-action hook.
- `ForceActionTriggered(index, action, [value], [frames])` — Overrides the triggered-action hook.
- `KeyboardPressed(key, [index])` — Returns whether a key is held.
- `KeyboardTriggered(key, [index])` — Returns whether a key press was triggered.
- `MultipleActionPressed(list, [index])` — First held action in list order or `nil`.
- `MultipleActionTriggered(list, [index])` — First triggered action in list order or `nil`.
- `MultipleButtonPressed(list, [index])` — First held raw button code in list order or `nil`.
- `MultipleButtonTriggered(list, [index])` — First triggered raw button code in list order or `nil`.
- `MultipleKeyboardPressed(list, [index])` — First held keyboard code in list order or `nil`.
- `MultipleKeyboardTriggered(list, [index])` — First triggered keyboard code in list order or `nil`.

The `ForceActionPressed` and `ForceActionTriggered` overrides apply to players with that controller
index. `value` defaults to `true`, and `frames` defaults to one game frame.

`InputHelper` is an alias for the same API table. Input checks use a supplied index directly.
With no index they scan `-2` and `0`–`4`. YAMCM uses `-2` for the Repentance+ keyboard and
`0`–`4` for gamepads. Its keyboard checks also reject an apparent key when `key % 32` is reported
as a button for the same check on that index. Binding capture scans keyboard codes 32–400 and
controller codes 0–31 after menu commands are handled. Guard the stored `-1` sentinel before
polling. See [input][input] and [names][keys].

YAMCM provides the global `Controller` when absent. Its fallback groups are D-pad left, right, up,
and down (`DPAD_LEFT` through `DPAD_DOWN`, 0–3), `BUTTON_A` through `BUTTON_Y` in A/B/X/Y order
(4–7), `BUMPER_LEFT`, `TRIGGER_LEFT`, `STICK_LEFT` (8–10), `BUMPER_RIGHT`, `TRIGGER_RIGHT`,
`STICK_RIGHT` (11–13), `BUTTON_BACK` (14), and `BUTTON_START` (15).

[input]: ../scripts/input.lua
[keys]: ../scripts/keys.lua

## Screen, rendering, and utilities

- `ConvertDisplayToTextTable(display, ...)` — Accepts a value, array, or function returning either. Passes
  `...` to the outer function, calls function entries with no arguments, stringifies, and splits on
  `$newline`. Returns an array of strings.
- `CopyTable(value)` — Recursively copies table values. Other values are returned as given. Table keys are
  retained. Use acyclic tables.
- `DrawFont(font, text, x, y, [color], [boxWidth], [center])` — Draws stringified text with
  `font:DrawStringUTF8`. Color defaults to the menu's orange-yellow `KColor`, box width to `0`.
- `FillTable(destination, source)` — Recursively copies missing values from source to destination and returns
  destination.
- `GetMenuAnm2Sprite(animation, [frame], [color])` — Returns a fresh menu `Sprite` at the given animation and
  frame (default `0`). A supplied color sets `Sprite.Color`.
- `GetOffset()` — Returns `Options.HUDOffset` scaled to 0–10, rounded and clamped.
- `GetScreenBottomLeft([offset])` — Returns the inset bottom-left corner as a `Vector`.
- `GetScreenBottomRight([offset])` — Returns the inset bottom-right corner as a `Vector`.
- `GetScreenCenter()` — Returns the screen center as a `Vector`.
- `GetScreenSize()` — Returns screen dimensions as a `Vector`.
- `GetScreenTopLeft([offset])` — Returns the inset top-left corner as a `Vector`.
- `GetScreenTopRight([offset])` — Returns the inset top-right corner as a `Vector`.
- `Round(number, [places])` — Rounds to the specified decimal places (default `0`), with ties rounded toward
  positive infinity.
- `RoundVector(vector)` — Returns a new `Vector` with rounded whole-number coordinates.
- `SetOffset(n)` — Rounds and clamps `n` to 0–10, then updates `Config.General.HudOffset` and
  `Options.HUDOffset`.

The four corner methods inset each corner by 2 pixels horizontally and 1.2 vertically per offset
step. Omit `offset` to use the current HUD offset or pass `0` for the screen edge.

`ScreenHelper` aliases the API table. EID uses `ScreenHelper.GetOffset()` in its HUD-offset
fallback. See [screen helpers][screen], [rendering][render], and [utilities][util].

[screen]: ../scripts/screen.lua
[render]: ../scripts/render.lua
[util]: ../scripts/util.lua

## FilepathHelper

`FilepathHelper` aliases the API table. Encyclopedia uses `FilepathHelper.Version` to detect an
existing provider and relies on each registered mod receiving a string `path`.

### Fields

- `KnownFilePathsByIndex` — Array of paths in discovery order.
- `KnownFilePathsByName` — Path-to-`true` lookup table.

### Methods

- `DoFile(path)` — Delegates to `include(path)` and returns its results. Also supplied as global `dofile` when
  absent.
- `GetCurrentModPath()` — Returns the loading mod's root with forward slashes, or `""` if it cannot derive it.
  Records each new non-empty path in the known path tables.
- `IsAnm2(...)` — Compatibility method that returns `false`.
- `IsDirectory(...)` — Compatibility method that returns `false`.
- `IsFile(...)` — Compatibility method that returns `false`.
- `OldRegisterMod(ref, name, apiVersion)` — `Isaac.RegisterMod` as captured before YAMCM installs its wrapper.
- `RegisterMod(ref, name, apiVersion)` — YAMCM's `Isaac.RegisterMod` wrapper. Calls the captured function,
  then assigns `ref.path` if `ref` is a table.
- `TestPath(...)` — Compatibility method that returns `false`.

[File path implementation][filepath].

[filepath]: ../scripts/filepath.lua

## Version and compatibility names

### Fields

- `CompatibilityMode` is `true`.
- `DLC` is `4` when `REPENTANCE_PLUS` is truthy and `3` otherwise.
- `Mod` refers to the registered YAMCM mod.
- `StandaloneMod` aliases `Mod`.
- `Version` is the numeric API compatibility value (`205`).
- `WarningOffset` (28) controls the bottom warning offset and the ordinary opening hint.
- `WarningOffsetDSS` (50) is the opening hint offset with Dead Sea Scrolls present.

### Methods

- `GetVersionString()` reports the mod release string (`"1.2"` in the current implementation).

Use one MCM provider at a time. If YAMCM's loader runs with a same-version or newer global table
already present, it returns that table. Lua can also serve an earlier provider from the shared
`require` cache. See the [entry point][entry].

### Deprecated globals and members

Deprecated globals forward reads with a one-time log notice.

| Global | Use |
| --- | --- |
| `ModConfigMenuController` | `Controller` |
| `ModConfigMenuControllerToString` | `InputHelper.ControllerToString` |
| `ModConfigMenuKeyboardToString` | `InputHelper.KeyboardToString` |
| `ModConfigMenuOptionType` | `ModConfigMenu.OptionType` |
| `ModConfigMenuPopupGfx` | `ModConfigMenu.PopupGfx` |

Deprecated members `Game`, `Level`, `Room`, `Seeds`, and `SFX` return the current engine objects
on read. `COLOR_DEFAULT` and `COLOR_HALF` return white `Color` objects at alpha 1 and 0.5, and
`KCOLOR_DEFAULT` and `KCOLOR_HALF` return the corresponding `KColor` objects. `VECTOR_ONE` and
`VECTOR_ZERO` return `(1, 1)` and `(0, 0)` vectors. Use the game API directly for these values.

An unknown top-level member reads as a callable stub, except for the three optional focus fields.
Calling the stub returns `nil` and reports the unsupported name once per session. A truthiness
check can therefore mistake a stub for a supported feature. Use `rawget(menu, "MemberName")` when
checking whether YAMCM actually defines a top-level function. Impure's `AddPopup` and
`OptionType.POPUP`, custom callbacks (including `MCM_POST_MODIFY_SETTING`), SaveHelper, and the
translation API are outside YAMCM's implementation. The raw `i18n` field is unset. See
[compatibility handling][compat].

[entry]: ../scripts/modconfig.lua
[compat]: ../scripts/compat.lua
